---
title: "每日基础技术总结 · 2026-12-16 · HTTP/2优先级树（Dependency Tree）中排他性依赖（Exclusive Dep）的资源调度逻辑"
date: 2026-12-16 07:02:32
categories: [技术分享]
tags: ["技术分享", "网络基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-16 · HTTP/2优先级树（Dependency Tree）中排他性依赖（Exclusive Dep）的资源调度逻辑

## 📚 今日主题

> **HTTP/2优先级树（Dependency Tree）中排他性依赖（Exclusive Dep）的资源调度逻辑**（网络基础）

### 1. 核心概念速览
### 核心概念速览
HTTP/2 优先级树是客户端通过 HEADERS 的 priority 字段或 PRIORITY 帧表达的、以 stream 0 为根的依赖树。每个节点携带父依赖、weight（8-bit 字段表示 1-256，默认 16）和 exclusive 标志。排他性依赖不是权重提升，而是对父节点直接子集的拓扑重排：若声明 stream S 以 P 为父且 E=1，则 S 成为 P 的唯一直接子节点；P 原有直接子节点全部改挂到 S 之下，成为 S 的子节点。调度本质是分层门控：同一父节点下的兄弟按 weight 比例分享可用资源；一个 stream 的后代仅当该 stream 及其祖先链均 closed 或 unable to make progress 时才可被分配资源。因此 exclusive 的实际效果是：S 抢占原 P 直接子节点在 P 这一层的兄弟资格，原直接子节点降为 S 的后代，受 S 的完成/阻塞状态门控。它解决单连接多路复用下客户端表达相对优先级的问题；位于应用层 HTTP/2 多路复用层，与 TCP 拥塞控制、应用层队列、CDN 边缘调度交互，但不是传输层机制，也不是严格 QoS。专业工程师必须掌握，因为浏览器、网关、服务端 h2 栈对 priority 的解释与实现差异会直接影响资源加载顺序、首屏和长连接吞吐，排障时需区分协议提示、服务端调度与 TCP 拥塞。

### 2. 底层原理剖析
### 底层原理剖析
1. 表示：依赖树节点是 stream，根为 0；边 P -> C 表示 C 依赖 P。C 的 weight 只在与同父兄弟竞争时生效；P 是 C 的祖先门控。PRIORITY 帧携带 E 位、31-bit stream dependency 和 8-bit weight。
2. Exclusive 变换：PRIORITY(S, P, W, E=1) 的语义是先把 S 从旧父节点摘除（若存在），再快照 P 当前直接子节点 old，把 old 整体挂到 S 下，最后令 children[P] = {S}。S 的 weight 设为 W，old 中各节点保留原 weight；数据帧不移动，只改调度元数据。若 S 是 P 的祖先，协议要求先做环处理；自依赖 S==P 是 PROTOCOL_ERROR。
3. 调度：可用伪代码概括为 eligible(s) = 对所有祖先 a，a 属于 {closed, blocked}；share(s) = weight(s) / sum(weight(t) for t in siblings(s) if eligible(t))。父流 active 时其后代不可调度；父流 closed 或 blocked 时后代才进入候选集。exclusive 后，原 P 的旧兄弟不再是 S 的兄弟，而是 S 的后代，因此先受 S 门控，再在 S 关闭/阻塞后按各自 weight 分配。
4. 与前端已有概念对比：HTTP/1.1 用每域名多连接和 FIFO/连接池并行，存在队头阻塞，没有可表达父子门控的树；HTTP/2 在单 TCP 连接上多路复用，依赖树是客户端发给服务端的调度提示。浏览器 fetchpriority/priority 是单请求提示，浏览器可映射为 h2 priority；exclusive 是对父节点子树的批量重排，影响所有原兄弟。它类似 DOM insertBefore 的子树重挂，但只影响优先级元数据，不改变帧所属 stream。与 React Fiber 的 lane 位掩码不同：Fiber 用位运算表达优先级，HTTP/2 用显式父子门控加兄弟权重。
5. 生命周期：流关闭从树移除时，其子节点会改挂到其父节点，并按 RFC 规则按比例分配/重算权重；因此 exclusive 造成的拓扑不是永久结构。

### 3. 基础代码与实战验证
```text
### 基础代码与实战验证
# 仅验证 exclusive 的拓扑变换与祖先门控，不实现 HTTP/2 帧编解码
children = {
    0: {3, 5},
    3: {7},
    5: set(),
    7: set(),
}

def parent_of(s):
    for p, cs in children.items():
        if s in cs:
            return p
    return None

def exclusive_dep(parent, stream):
    # 1. 若 stream 已在树中，先摘除旧边；避免自己成为自己的子节点/重复边
    for p in list(children.keys()):
        children[p].discard(stream)
    # 2. 快照 parent 当前直接子节点；这些旧兄弟将被降为 stream 的后代
    old = set(children.get(parent, set()))
    # 3. 旧兄弟整体改挂到 stream 下；stream 原有子树保留
    children.setdefault(stream, set()).update(old)
    # 4. stream 成为 parent 的唯一直接子节点；exclusive 只改拓扑，不在此改 weight
    children[parent] = {stream}

def eligible(s, closed_or_blocked):
    # 5. 祖先链门控：任一祖先可运行，则 s 不可调度；只有祖先 closed/blocked 才向上放行
    p = parent_of(s)
    while p != 0:
        if p not in closed_or_blocked:
            return False
        p = parent_of(p)
    return True

exclusive_dep(0, 9)
print('root children:', children[0])          # {9}
print('children[9]:', children[9])            # {3, 5}
print('children[3]:', children[3])            # {7}
print('eligible(3, set()):', eligible(3, set()))        # False：9 未关闭/阻塞
print('eligible(3, {9}):', eligible(3, {9}))            # True：9 已关闭/阻塞，3 可参与兄弟权重分配
```

### 4. 常见误区与进阶思考
### 常见误区与进阶思考
误区一：把 exclusive 当成把 weight 设为 256 或绝对抢占。exclusive 只做拓扑重排：S 成为 P 的唯一直接子节点，原 P 的直接子节点改挂到 S 下；weight 不变。是否获得资源还取决于祖先链门控、兄弟权重、流控阻塞与服务端实现。若 S 长期 active，原兄弟作为后代会被门控，可能饿死，但这不是带宽配额保证。
误区二：把 HTTP/2 优先级树当成端到端严格 QoS。RFC 7540 的优先级语义是建议性的，服务端 MAY 忽略或近似；中间网关、浏览器、服务端 h2 栈实现差异大。RFC 9113（HTTP/2 bis）已弃用该优先级树，转向 RFC 9218 的 urgency/incremental 方案，排他性依赖更多是历史协议语义。
思考题：客户端在已有 root 子节点 3、5 正在传输大文件时，发送 PRIORITY(stream=11, dep=0, exclusive=1, weight=1)。顶层树如何变化？在祖先门控语义下，11 是否一定获得 100% 带宽？若 11 是长下载，3/5 在什么条件下才恢复调度？如果 11 只持续 10ms，3/5 在 11 关闭后的 weight 是否保持不变？
