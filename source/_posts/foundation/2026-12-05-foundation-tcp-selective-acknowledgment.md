---
title: "每日基础技术总结 · 2026-12-05 · TCP选择性确认（SACK）选项如何优化乱序接收包的重复传输效率"
date: 2026-12-05 16:41:46
categories: [技术分享]
tags: ["技术分享", "网络基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-05 · TCP选择性确认（SACK）选项如何优化乱序接收包的重复传输效率

## 📚 今日主题

> **TCP选择性确认（SACK）选项如何优化乱序接收包的重复传输效率**（网络基础）

### 1. 核心概念速览
1. 核心概念速览

TCP SACK（Selective Acknowledgment，RFC 2018/2883）是 TCP 头部选项之一。连接建立阶段通过 SYN/SYN-ACK 中的 SACK Permitted 选项协商能力；数据传输阶段接收端在 ACK 报文中携带 SACK blocks，通告若干「已正确接收但不连续」的字节序号区间。其本质是把累积确认的「前缀确认」扩展为「前缀确认 + 离散块确认」，让发送端获得更精确的接收状态视图。

它解决的问题：当网络发生丢包或乱序时，传统累积 ACK 只能确认最大连续序号。发送端无法区分「后续数据已收到但中间有缺口」与「后续数据全部未收到」，因此可能重复传输已经到达的报文段，造成带宽浪费、重传放大、拥塞窗口误判和尾延迟上升。

机制：接收端缓存乱序段并生成 SACK blocks；发送端根据 SACK blocks 更新重传队列，仅重传缺口区间，并结合重复 ACK 计数、RACK/TLP 时间阈值判定丢失。

位置：SACK 位于传输层可靠交付机制内部，是快速重传、快速恢复、拥塞控制、连接迁移和链路质量观测的基础信号。对 CDN、RPC、数据库主从同步、WebSocket/HTTP2 over TCP、分布式训练参数服务器等场景，SACK 直接影响有效吞吐、P99 延迟和重传率。

专业工程师必须掌握它，因为只看应用层重试与超时无法解释网络抖动下的重复传输；SACK 是定位丢包、乱序、重复 ACK、虚假重传、RTO 触发等问题的关键观测面。

### 2. 底层原理剖析
2. 底层原理剖析

TCP 序号空间是字节流编号。累积 ACK 号 N 表示所有 seq < N 的字节已被按序确认；若 seq >= N 的数据已到达但中间存在缺口，累积 ACK 仍停留在 N。SACK option 在同一个 ACK 中追加若干区间 [left, right)，right 为末字节序号 + 1，表示这些离散区间已收。

接收端状态机：
- 若 segment.seq == expected_next：按序投递，expected_next += payload_len。
- 若 segment.seq > expected_next：进入乱序队列，更新 SACK block 列表。
- 若 segment.seq < expected_next 且覆盖未确认区间：重复段，按实现丢弃或合并，仍发送当前 ACK + SACK。
- 发送 ACK 时携带累积 ack 和至多若干个 SACK blocks；受 TCP 选项长度与 timestamp 等选项共存影响，通常最多 3 个 block，接收端优先上报靠近缺口或最新到达的区间。

发送端状态机：
- 收到 ACK + SACK 后，将 sent/unacked 队列中被 SACK block 覆盖的区间标记为 sacked。
- 在累积 ack 与最小 sacked left 之间寻找未被 SACK 覆盖的区间，这些区间是丢失候选。
- 若同一缺口被多个重复 ACK 指向，或 RACK 判定某段发送后超过阈值时间仍未被 SACK/ACK 覆盖，则标记 lost 并快速重传。
- 重传只针对 lost 区间，而不是从 ack 开始整段重发，从而避免重复传输已收到的乱序数据。

精确伪逻辑：
on_ack(ack, sack_blocks):
    mark_sacked(sent_unacked, sack_blocks)
    lost_candidates = find_uncovered_ranges_between(ack, min_left(sack_blocks))
    if dupack_threshold_exceeded(lost_candidates) or rack_timeout(lost_candidates):
        retransmit(lost_candidates)

与前端/工程概念对比：
- HTTP Range 断点续传：客户端记录已收字节 offset，向服务端请求缺失范围；SACK 相当于把这种「按缺失区间补齐」的能力下沉到 TCP 层，对应用透明。差异在于 Range 是应用层显式请求，SACK 是传输层隐式反馈，且受 TCP 选项空间限制。
- Promise.allSettled：累积 ACK 只报告已完成前缀；SACK 同时报告多个独立片段的完成状态，调用方只重试失败片段。差异在于 SACK 是内核协议状态机，不改变 JS 事件循环或应用层消息语义。
- 若类比接口机制：TS interface 只是编译期形状约束，不产生运行时行为；Java interface 参与运行时多态分派；SACK 则是连接建立时的运行时能力协商，SYN/SYN-ACK 选项中声明，双方支持才启用，否则退化为累积 ACK。

关键不变量：SACK 不替代累积 ACK，只补充信息；它不提供新的可靠性，只提高发送端对已收数据的可见性；乱序本身不等于丢包，SACK 的价值正是区分二者。

### 3. 基础代码与实战验证
```text
3. 基础代码与实战验证

以下 Python 代码仅使用标准数据结构，模拟发送端收到 ACK + SACK blocks 后如何避免重复传输。它不构造真实 TCP 报文，而是验证 SACK 的核心状态转换。

from typing import List, Tuple
Range = Tuple[int, int]  # [start, end)

def merge_sacked(sent: List[Range], ack: int, sacks: List[Range]) -> Tuple[List[Range], List[Range]]:
    # sent: 已发送但尚未被累积确认的区间列表，按 start 升序
    # ack: 累积确认号，ack 之前的连续字节已确认
    # sacks: 接收端上报的离散已收区间，例如 [(1000, 1500), (2000, 2500)]
    unsacked = []
    for start, end in sent:
        if end <= ack:
            continue  # 已被累积 ACK 覆盖，无需再跟踪
        clipped = (max(start, ack), end)  # 裁剪掉累积确认前缀
        covered = False
        for s_start, s_end in sacks:
            # 若该发送区间完全落在某个 SACK block 内，说明数据已到达，只是不连续
            if s_start <= clipped[0] and clipped[1] <= s_end:
                covered = True
                break
        if not covered:
            unsacked.append(clipped)  # 未被 SACK 覆盖，仍是潜在丢失/待确认区间
    gaps = detect_gaps(ack, sacks, unsacked)
    return unsacked, gaps

def detect_gaps(ack: int, sacks: List[Range], unsacked: List[Range]) -> List[Range]:
    # 缺口是位于累积 ack 之后、但未被任何 SACK block 覆盖且曾被发送的区间
    # 这里简化：取 unsacked 中位于最小 sacked left 之前的部分作为重传候选
    if not sacks:
        return []
    min_sack_left = min(s for s, _ in sacks)
    return [(s, e) for s, e in unsacked if s < min_sack_left]

# 示例：发送了 0-1000, 1000-2000, 2000-3000
sent = [(0, 1000), (1000, 2000), (2000, 3000)]
# 接收端收到 0-1000 和 2000-3000，但 1000-2000 丢失；累积 ack=1000，SACK=[(2000,3000)]
ack = 1000
sacks = [(2000, 3000)]
unsacked, retransmit = merge_sacked(sent, ack, sacks)
# retransmit 只会得到 (1000, 2000)，不会重复发送已收到的 (2000, 3000)
print(retransmit)

实战验证步骤：
- Linux 查看/切换 SACK：sysctl net.ipv4.tcp_sack；设置为 0 可观察重复传输与恢复时间变差，设置为 1 恢复标准行为。
- 抓包观察：tcpdump -nn -vv 'tcp[tcpflags] & tcp-ack != 0'，查看 ACK 报文中的 sack 选项、block 数量和左右边界。
- 制造乱序/丢包：tc qdisc add dev lo root netem loss 5% delay 20ms 10ms，对比开启/关闭 SACK 时的 TcpRetransSegs、TCPLostRetransmit、RTO 次数。
- 连接状态观测：ss -ti 查看 rtt、retrans、cwnd 和发送队列变化，确认发送端是否仅重传缺口。
```

### 4. 常见误区与进阶思考
4. 常见误区与进阶思考

误区一：SACK 能解决乱序本身。SACK 不重新排序数据，也不降低乱序概率；它只是让发送端知道哪些乱序字节已到达，从而避免把乱序误判为丢包。真正处理乱序投递仍是接收端 TCP 重组队列与应用层语义。

误区二：看到 SACK blocks 就一定会快速重传。SACK 只提供信息，重传决策还受重复 ACK 阈值、RACK 时间阈值、TLP、拥塞窗口、reno/newreno/SACK recovery 算法实现影响。某些内核在 SACK 环境下仍可能因 RTO 保守而延迟重传；也可能因虚假超时触发不必要的重传。

进阶思考题：如果接收端只上报 3 个 SACK block，而网络中存在大量碎片化乱序到达，发送端应如何选择这 3 个 block 才能最小化重传带宽和恢复时间？请从「靠近累积 ack 的缺口」「最新到达的高序号块」「避免掩盖更早丢失」三个维度推导接收端策略，并说明该策略在 RTT 波动和批量 ACK 压缩下会如何失效。
