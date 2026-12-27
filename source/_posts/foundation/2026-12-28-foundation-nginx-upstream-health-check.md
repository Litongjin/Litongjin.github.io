---
title: "每日基础技术总结 · 2026-12-28 · Nginx Upstream 健康检查机制：主动探测失败后的节点剔除与恢复逻辑"
date: 2026-12-28 07:02:11
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-28 · Nginx Upstream 健康检查机制：主动探测失败后的节点剔除与恢复逻辑

## 📚 今日主题

> **Nginx Upstream 健康检查机制：主动探测失败后的节点剔除与恢复逻辑**（操作系统基础）

### 1. 核心概念速览
Upstream 健康检查是反向代理层维护后端 peer 可用性的状态机：以失败计数、时间窗口或独立探测结果为依据，将不可用 peer 从负载均衡选择集合中剔除，并在满足恢复条件后重新纳入。它解决的是 L7 代理在部分后端故障时仍持续转发导致的超时放大、重试风暴和雪崩。机制分两类：开源 Nginx 默认仅被动检查，依赖 max_fails/fail_timeout 与 proxy_next_upstream，在真实请求失败后累计 fails 并在 fail_timeout 窗口内跳过该 peer；Nginx Plus 或第三方模块提供主动检查，由定时器按 interval 发探测，连续失败达到 fails 置为 down，连续成功达到 passes 恢复。该机制位于用户态代理进程的数据面：与 epoll 事件循环、socket 超时、共享内存 zone、负载均衡算法共同工作；是后端服务发现、熔断、故障隔离的基础，生产入口必须理解其判定边界与恢复语义。

### 2. 底层原理剖析
1. 被动检查（开源默认）
每个 upstream peer 维护 fails、accessed、checked、max_fails、fail_timeout、down、weight 等字段。选择 peer 时 RR/加权 RR 遍历候选：若 peer.down 跳过；若 max_fails>0 且 fails>=max_fails 且 now-checked<=fail_timeout，则跳过。剔除不是把 down 永久置 1，而是选择条件在时间窗口内排除。请求失败后，若错误类型命中 proxy_next_upstream（如 error、timeout、http_502/503/504 等），free_peer 将 peer 标记 FAILED，fails++，accessed=checked=now，然后尝试下一 peer；未命中 proxy_next_upstream 的失败不增加 fails。窗口到期后 peer 重新可被选中，checked=now；若请求成功，fails 清零；若再次失败，fails 继续累加并刷新 checked，窗口重新计时。max_fails=0 关闭被动失败剔除。
2. 主动检查（Plus/第三方）
独立定时器按 interval 对每个 peer 发 TCP/HTTP/HTTPS/gRPC 探测，结果进入状态机：UP 状态下连续失败 fail_count>=fails -> DOWN；DOWN 状态下连续成功 pass_count>=passes -> UP；成功会清 fail_count，失败会清 pass_count。DOWN 期间 peer 不参与负载均衡选择；恢复后可用 slow_start 渐进提升有效权重，避免恢复瞬间流量打满。主动检查与业务请求解耦，能发现尚未被真实流量触发的故障；被动检查是兜底。
3. 与前端概念对比
前端 axios/fetch 的 retry 是单请求客户端逻辑，没有跨请求、跨连接的全局 peer 健康状态；浏览器 DNS 缓存和 TCP 连接池只复用连接，不判断应用层可用性；Service Worker 缓存失效是资源层缓存控制。Nginx upstream 健康检查是代理层共享状态机：状态跨请求生效，配置 zone 时可通过共享内存跨 worker 生效；无 zone 时 peer 状态在各 worker 进程内独立。它更接近客户端负载均衡器/熔断器的 half-open 试探，但开源被动模式没有严格 half-open 状态，只是 fail_timeout 窗口到期后允许被选中。
4. 恢复语义
被动恢复不是“到期即健康”，而是“到期后允许试探”；首个试探请求仍可能失败并刷新剔除窗口。主动恢复是“连续成功 passes 次才健康”。两者都强调连续性与时间窗口，避免抖动导致节点频繁上下线。

### 3. 基础代码与实战验证
```text
# 1) Nginx 开源配置：仅被动健康检查，剔除由 max_fails/fail_timeout 与 proxy_next_upstream 共同决定
upstream backend {
    server 127.0.0.1:9001 max_fails=2 fail_timeout=10s;
    server 127.0.0.1:9002 max_fails=2 fail_timeout=10s;
}
server {
    location / {
        proxy_pass http://backend;
        proxy_next_upstream error timeout http_502 http_503 http_504;  # 只有这些错误会触发 next upstream 并累计 fails
    }
}

# 2) 用 Python 验证被动剔除与恢复的状态机
import time
class Peer:
    def __init__(self, name):
        self.name = name
        self.fails = 0
        self.checked = 0.0
        self.max_fails = 2
        self.fail_timeout = 10.0
        self.down = False
        self.pass_count = 0
        self.fail_count = 0

def select(peers, now):
    for p in peers:
        if p.down:
            continue
        if p.max_fails > 0 and p.fails >= p.max_fails and now - p.checked <= p.fail_timeout:
            continue  # 仍在 fail_timeout 窗口内：跳过该 peer
        p.checked = now  # 被选中，刷新检查时间
        return p
    return None

def result(p, ok, now):
    if ok:
        p.fails = 0  # 成功响应：失败计数清零，节点恢复
    else:
        p.fails += 1
        p.checked = now  # 失败：刷新窗口起点，fails 达到 max_fails 后窗口内被跳过

p1 = Peer('node1'); p2 = Peer('node2'); peers = [p1, p2]
# t=0/1 连续失败；t=2..11 落在 10s 剔除窗口；t=12 窗口过期，重新可选
for t, ok in [(0, False), (1, False), (2, None), (11, None), (12, True)]:
    p = select(peers, t)
    if p is None:
        print(t, 'no peer')
    elif ok is None:
        print(t, 'select', p.name, 'fails', p1.fails, 'checked', p1.checked)
    else:
        result(p, ok, t)
        print(t, 'result', p.name, 'fails', p1.fails, 'checked', p1.checked)

# 3) 主动检查核心状态机（Plus/第三方模块）：连续失败 fails 次 -> down；连续成功 passes 次 -> up
def active_check(p, ok, fails=2, passes=2):
    if ok:
        p.pass_count += 1
        p.fail_count = 0
        if p.down and p.pass_count >= passes:
            p.down = False
            p.pass_count = 0
    else:
        p.fail_count += 1
        p.pass_count = 0
        if not p.down and p.fail_count >= fails:
            p.down = True
            p.fail_count = 0
```

### 4. 常见误区与进阶思考
误区一：把 max_fails/fail_timeout 当成主动探测。开源 Nginx 默认没有 health_check 指令，只有被动失败剔除；且失败是否计数取决于 proxy_next_upstream，默认并不把 500/502/503/504 全部计入，配置缺失会导致健康检查看似失效。
误区二：认为 fail_timeout 到期后节点立即健康、所有 worker 同步恢复。被动模式下窗口到期只是允许重新被选中，成功后才清零 fails；若首个试探请求失败，窗口立即刷新并继续剔除。无 upstream zone 时 peer 状态在各 worker 进程内独立，多个 worker 可能对同一后端给出不同判断；配置 zone 才通过共享内存共享状态。主动模式恢复也要求连续成功 passes 次，而非一次成功。
思考题：在无 upstream zone 的多 worker 场景下，配置 max_fails=2、fail_timeout=10s，后端每 2s 返回一次可被 proxy_next_upstream 捕获的失败，是否必然在 10s 内被所有 worker 剔除？如果改为配置 zone 并启用主动检查，故障隔离的确定性和恢复时间分别由哪些状态与时间参数决定？
