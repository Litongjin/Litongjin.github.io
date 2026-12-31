---
title: "每日基础技术总结 · 2027-01-01 · Consul DNS 接口的工作原理：SRV 记录解析与服务实例的健康状态联动"
date: 2027-01-01 07:02:46
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2027-01-01 · Consul DNS 接口的工作原理：SRV 记录解析与服务实例的健康状态联动

## 📚 今日主题

> **Consul DNS 接口的工作原理：SRV 记录解析与服务实例的健康状态联动**（操作系统基础）

### 1. 核心概念速览
**定义与本质**：Consul DNS 接口是运行在 Consul agent 用户态进程中的 DNS 服务，默认监听 UDP/TCP `8600`。它将 `web.service.consul`、`web.service.dc1.consul` 等查询转换为对 Consul Catalog/Health 数据的读取，而不是从静态 DNS zone 文件取记录。

SRV 查询返回 `priority weight port target`：`port` 是服务实例端口，`target` 是目标域名，SRV 本身不直接携带 IP；响应通常还在 Additional 段提供对应的 A/AAAA 记录。相比只返回地址的 A/AAAA 查询，SRV 同时提供服务端口和多实例选择信息，但客户端必须理解并使用这些字段。

**健康状态联动的本质**：实例是否进入 DNS 答案，是每次查询时依据当前健康视图进行过滤的结果。服务检查通常由注册实例所在 agent 执行，状态同步到 Consul server 的 Catalog/Health 视图；DNS 模块不主动探测服务，也不会在健康变化时向客户端推送记录。实例健康由服务级检查与节点级检查共同约束，因此节点检查失败可以使该节点上的服务实例全部不可发现。A/AAAA 与 SRV 查询使用同一套健康过滤逻辑。

**体系位置与价值**：它位于 DNS 协议、分布式服务目录和健康检查系统的交界处，不是操作系统内核机制，也不自动替代系统 resolver。它解决了动态实例的地址与端口发现问题，适用于弹性后端、任务 worker、推理实例等场景。工程师必须掌握其查询时过滤、缓存与一致性边界，才能区分“服务未注册”“实例被健康过滤”“解析结果被缓存”和“客户端仍在使用旧连接”等故障。

### 2. 底层原理剖析
**一次 SRV 查询的执行链路**

1. 客户端向 agent 的 `8600` 端口发起 DNS 查询。应用可直接指定该服务器，也可由 dnsmasq、systemd-resolved 等将 `.consul` 域条件转发到 agent；安装 Consul 不会自动修改 `/etc/resolv.conf`。
2. agent 从 QNAME 中解析服务名、标签、数据中心等信息，从 QTYPE 确定需要 A、AAAA 还是 SRV 记录，然后读取 Catalog/Health 数据。是否允许 stale read 等策略会影响所读取视图的新鲜度。
3. 按服务身份和健康策略筛选实例：`critical` 实例被排除；`warning` 是否返回受 DNS/查询策略影响，例如 `only_passing=true` 时只保留 `passing`。因此不能无条件概括为“所有配置下都只返回 passing”。
4. 对每个候选实例构造 SRV 记录，将其实际服务端口写入 `port`，生成 `target`，并尽量附加目标对应的 A/AAAA 记录。实例优先级、权重和最终连接选择不属于健康过滤本身。
5. 客户端或中间 resolver 按 DNS TTL 缓存答案，选择目标并自行建立连接。Consul DNS 不代理业务流量，不参与后续包转发，也不会执行 per-request load balancing。

可抽象为：

`DNS Query → 解析 Consul 名称 → 读取 Catalog/Health → 过滤实例 → 构造 SRV + Additional A/AAAA → 客户端缓存/选择/连接`

健康变化只会改变后续查询所能看到的候选集。检查状态同步、stale read、resolver 缓存、应用内缓存都会形成可见延迟；服务记录默认 TTL 通常为零也只能约束标准 DNS 缓存，不能撤销已建立的 TCP 连接、HTTP/2 连接或负载均衡器中的连接池。

**与前端已有体系的对比**：前端常通过构建期环境变量获得固定 `scheme://host:port`，`fetch` 的端口来自 URL，浏览器通常为 HTTP URL 解析 A/AAAA，而不会自动查询 Consul SRV 并采用其中的端口。Consul DNS 提供的是读取时的动态实例快照；要使用 SRV，需要后端服务发现客户端、自定义 resolver、网关或服务网格显式实现。`dig` 能返回 SRV，不代表 `curl`、浏览器或某个 HTTP SDK 会自动消费它。

### 3. 基础代码与实战验证
```text
# 前提：干净的本机 Consul agent，HTTP API 为 8500，DNS 为 8600；无需启动真实 Web 进程
# 注册实例，Address/Port 将成为发现结果，TTL 检查允许手工控制健康状态
curl -fsS -X PUT http://127.0.0.1:8500/v1/agent/service/register -H 'Content-Type: application/json' -d '{"ID":"web-1","Name":"web","Address":"127.0.0.1","Port":18080,"Check":{"CheckID":"web-ttl","TTL":"30s"}}'

# 将检查置为 passing；这里修改的是健康状态，不是修改 DNS 区域文件
curl -fsS -X PUT http://127.0.0.1:8500/v1/agent/check/pass/web-ttl

# 等待状态同步后查询：Answer 中应含端口 18080 的 SRV，Additional 通常含目标的地址记录
dig @127.0.0.1 -p 8600 web.service.consul SRV +noall +answer +additional

# 用同一 Catalog/Health 数据源交叉验证；passing=true 只保留严格健康实例
curl -fsS 'http://127.0.0.1:8500/v1/health/service/web?passing=true'

# 将检查置为 critical；agent 同步后，该实例不再满足 DNS 健康过滤条件
curl -fsS -X PUT http://127.0.0.1:8500/v1/agent/check/fail/web-ttl

# 再次执行下面的健康查询应得到空实例集合；重跑 dig 不应再得到 web-1 的可用 SRV 答案
curl -fsS 'http://127.0.0.1:8500/v1/health/service/web?passing=true'
dig @127.0.0.1 -p 8600 web.service.consul SRV +noall +answer +additional

# 注意：上述实验只验证“目录健康状态 → 后续 DNS 答案”的联动，不验证端口上是否有进程监听，也不会关闭已有连接。
```

### 4. 常见误区与进阶思考
1. **把健康联动误认为实时、强一致的摘流机制**：DNS 答案只是查询时快照。检查传播、stale read、缓存、客户端长期复用解析结果和连接池，都可能使流量继续到达旧实例；已有连接更不会因 SRV 答案变化而被 Consul 关闭。需要确定性的摘流、重试和连接级故障处理时，还必须由负载均衡器、服务网格或应用客户端配合。

2. **把 SRV 当作 A 记录使用**：只取 `target` 而忽略 `port`，或假设浏览器、普通 HTTP SDK 会自动完成 SRV 解析，都会导致连接错误。另一个相关误判是“DNS 查不到就说明服务已注销”：全部实例被健康过滤时同样可能得不到可用答案，应继续查询 Catalog/Health API，并检查节点级检查，而不是只看服务自身检查。

**进阶思考题**：假设 Health API 的 `passing=true` 查询已经为空，且 DNS TTL 配置为零，为什么某个调用方仍可能向失败实例发起新连接，同时另一条已有连接还能继续处理请求？请分别从 DNS agent 的读取一致性、系统 resolver/应用缓存、客户端 SRV 结果缓存、负载均衡器连接池和长连接复用逐层解释，并论证为什么仅靠 Consul DNS 无法实现强一致摘流；若要求先停止新流量再终止进程，还应增加哪些控制步骤。
