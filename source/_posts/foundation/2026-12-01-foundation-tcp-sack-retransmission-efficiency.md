---
title: "每日基础技术总结 · 2026-12-01 · TCP Selective Acknowledgment(SACK)对重传效率的提升"
date: 2026-12-01 07:03:23
categories: [技术分享]
tags: ["技术分享", "后端基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-01 · TCP Selective Acknowledgment(SACK)对重传效率的提升

## 📚 今日主题

> **TCP Selective Acknowledgment(SACK)对重传效率的提升**（后端基础）

### 1. 核心概念速览
核心概念速览

SACK（Selective Acknowledgment，选择性确认）是TCP首部Options中的一种可选扩展，用于在累积ACK之外向发送端通告接收端已经正确接收的非连续字节区间。其本质是把确认粒度从“下一个连续期望字节”升级为“已收区间集合”，使发送端能够只重传真正缺失的片段，而不是从第一个未确认字节起重传所有在途数据。

它解决的问题是：在丢包、乱序、高带宽长肥管道、移动网络或跨数据中心链路中，传统累积ACK配合快速重传会造成大量冗余重传，占用拥塞窗口、增加尾延迟并触发不必要的RTO。机制是：接收端缓存乱序段并生成SACK blocks，发送端根据cumulative ACK与SACK blocks计算hole，即缺失区间，只对未确认且未重传的hole执行最小化重传。

在计算机与AI体系中，它位于传输层可靠性机制与拥塞控制之间，直接影响网络吞吐、P99延迟、分布式训练与推理通信稳定性，以及QUIC、HTTP/3、RPC框架、消息队列底层传输的设计取舍。专业工程师必须掌握它，因为后端性能调优、抓包排障、协议选型和自研传输层能力都依赖对ACK语义、重传边界和乱序处理的精确理解。

### 2. 底层原理剖析
底层原理剖析

1. 累积ACK的局限
TCP序号空间是字节流。接收端默认只返回cumulative ACK，表示小于该序号的数据已全部按序确认。若收到[0,1000)、[2000,3000)，缺少[1000,2000)，累积ACK仍为1000。发送端只知道1000以后存在缺失，但不知道2000-3000已到达，因此可能把[1000,3000)全部重传，造成冗余。

2. SACK的信息结构
SACK option携带若干block，每个block是[left_edge, right_edge)的字节范围，表示接收端已缓存的连续区间。受TCP option长度限制，通常最多3到4个block；超出部分会被裁剪，因此发送端必须容忍不完整视图。

3. 发送端重传决策
发送端维护三类状态：已确认区间、已发送未确认区间、已重传未确认区间。收到ACK后，用cumulative ACK推进已确认边界，用SACK blocks标记已收乱序区间，再计算hole：
hole = [snd_una, snd_nxt) 中既未被累积确认、也未被SACK覆盖、且尚未安排重传的区间。
只有hole才进入重传候选。快速重传时，若某个hole被足够多的重复ACK或SACK证据表明丢失，就只重传覆盖该hole的最小段；RTO超时时，也只重传仍未被SACK确认的缺失段，而不是整个flight。

4. 接收端生成规则
接收端将有效且落在接收窗口内的数据写入缓冲区，合并相邻区间；从rcv_nxt开始的最长连续前缀用于更新累积ACK；剩余非连续区间作为SACK blocks返回。重复段不会扩大SACK语义，DSACK才用于显式告知发送端某区间是重复接收，辅助判断重传是否多余。

5. 与前端已有概念的异同
- 与浏览器Network Timing相比：Timing只描述阶段耗时，SACK改变的是传输层重传的数据量与时间线，会直接压缩Content Download或增加有效吞吐。
- 与WebSocket应用层seq/ack相比：WebSocket消息边界由应用帧定义，可靠性常需应用层补序号；SACK把区间级确认下沉到内核TCP，在不破坏字节流抽象的前提下补足乱序元数据。
- 与Java接口和TS接口的差异类似：Java接口是运行时契约，TS接口是编译期结构约束；SACK也不是替换TCP原有契约，而是在既有累积ACK之上增加可选能力。旧端忽略option仍可连接，新端识别option后获得更细的重传输入，这体现协议演进的向后兼容与能力协商思想。

### 3. 基础代码与实战验证
```text
基础代码与实战验证

由于SACK由操作系统TCP栈实现，用户态普通socket代码无法直接构造完整协议交互，下面用精确伪代码验证其降低重传量的本质。

接收端伪代码：
buffer_ranges = merge_adjacent(received_valid_ranges)
rcv_nxt = end_of_longest_contiguous_prefix_from_expected(buffer_ranges)
sack_blocks = take_first_fit_option_space(buffer_ranges excluding prefix)
send_tcp_ack(cumulative_seq = rcv_nxt, options = sack_blocks)

发送端伪代码：
cumulative = ack.cumulative_seq
blocks = sort_by_left(ack.sack_blocks)
missing = []
cursor = cumulative
for block in blocks:
    if block.left > cursor:
        missing.append((cursor, block.left))
    cursor = max(cursor, block.right)
if cursor < snd_nxt:
    missing.append((cursor, snd_nxt))
for hole in missing:
    if not already_in_retransmission_queue(hole):
        retransmit_min_segments_covering(hole)

验证样例：
发送端写出字节流[0,1000)，分成四段：[0,250)、[250,500)、[500,750)、[750,1000)。
假设[250,500)丢失，其余三段到达且顺序为[0,250)、[500,750)、[750,1000)。
无SACK时：接收端只能返回cumulative ACK=250。发送端看到重复ACK或超时后，倾向于重传从250开始的所有未确认数据，即[250,1000)，冗余重传[500,1000)。
有SACK时：接收端返回cumulative ACK=250，并携带SACK blocks [500,750)、[750,1000)。发送端计算hole仅为[250,500)，于是只重传该段。
结论：SACK没有改变TCP可靠传输语义，而是通过更完整的ACK反馈缩小重传集合，减少拥塞窗口浪费、降低尾延迟，并提高快恢复阶段的收敛效率。
```

### 4. 常见误区与进阶思考
常见误区与进阶思考

误区一：认为启用SACK就必然减少重传并降低RTT。
SACK只提供接收端已收区间的反馈，实际重传仍受重复ACK阈值、RTO估算、延迟ACK、接收窗口、拥塞窗口、option空间限制和SACK块裁剪影响。若乱序严重导致SACK blocks无法覆盖全部已收区间，或发送端错误判定hole已丢失，仍可能产生冗余重传甚至不必要快恢复。

误区二：把SACK等同于应用层消息去重或自动识别重复段。
SACK block只表示某字节区间已被接收端缓存，不直接说明该区间是否来自原始段还是重传段。重复段检测主要依赖序列号、校验和以及DSACK等扩展。若把SACK当成消息级幂等机制，会在RPC、文件传输或流式协议设计中误判边界与重放语义。

进阶思考题：
假设发送端snd_una=1000，snd_nxt=9000，收到cumulative ACK=1000，SACK blocks为[2000,3000)、[5000,6000)，并且已知[3000,4000)曾超时重传但仍在途，[4000,5000)从未发送成功，[6000,9000)也已发送但未确认。请推导此时真正的最小重传集合应是什么，并说明为什么不能简单重传[1000,9000)或[3000,9000)。进一步思考：在QUIC中为什么不再使用TCP option承载SACK，而改为帧级别的ACK Range与更灵活的包编号空间？
