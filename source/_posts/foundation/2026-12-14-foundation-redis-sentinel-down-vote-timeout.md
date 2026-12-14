---
title: "每日基础技术总结 · 2026-12-14 · Redis Sentinel主观下线与客观下线的投票超时计算"
date: 2026-12-14 09:42:02
categories: [技术分享]
tags: ["技术分享", "后端基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-14 · Redis Sentinel主观下线与客观下线的投票超时计算

## 📚 今日主题

> **Redis Sentinel主观下线与客观下线的投票超时计算**（后端基础）

### 1. 核心概念速览
核心概念速览
SDOWN（subjective down）是单个 Sentinel 基于本地 PING 心跳超时作出的局部判定：若在 down-after-milliseconds 内未收到被监控 Redis master 的有效回复，该 Sentinel 将实例标记为主观下线。它解决快速发现不可达的问题，但本质只是本进程视图，可能受网络抖动、进程停顿、单链路故障影响。
ODOWN（objective down）是多个 Sentinel 对同一 master 下线达成的共识判定：本地 SDOWN 的 Sentinel 向已知其他 Sentinel 发送 SENTINEL is-master-down-by-addr 收集投票，当同意下线的独立观察者数量达到 quorum 时，才标记客观下线。它解决单个 Sentinel 误判引发故障转移的风险。
在分布式系统与 AI Infra 中，这是 failure detector 的两层语义：本地超时探测器与阈值化交叉确认。掌握它是理解高可用、服务发现、训练集群容错、租约与 leader election 的基础，因为局部心跳超时不能直接等价于全局故障，必须明确法定人数、超时边界与网络分区下的活性保证。

### 2. 底层原理剖析
底层原理剖析
1. 本地超时计算：每个 Sentinel 维护 last_ok_time。设当前时间为 now，阈值为 D=down-after-milliseconds。本地谓词 P_i(t)=(t-last_ok_i>=D_i)。P_i 成立后置 SRI_S_DOWN 并记录 sdown_time；有效 PING 回复会重置 last_ok，阻止继续累计。实际粒度受 Sentinel 定时器、PING 周期与事件循环影响，并非绝对毫秒精确。
2. ODOWN 没有独立投票倒计时：它是事件驱动的分布式谓词。本地 SDOWN 后，Sentinel 周期性向 peer 发起 SENTINEL is-master-down-by-addr；peer 返回 down_state=0/1/2，分别表示未下线、SDOWN、ODOWN。请求方将自身 SDOWN 计为一票（共识语义上的独立观察者），并把返回 1 或 2 的 peer 计为同意票。总票数 V_i(t)=|{j∈known_j∪{i}: state_j(master)∈{SDOWN,ODOWN}}|。当 V_i(t)>=quorum 时置 SRI_O_DOWN。若 peer 长时间不可达，则不得票；投票阶段本身没有单独配置项，上层 failover-timeout 不等同于下线判定超时。
3. 最早时间与分位数：令 T_sdown_j=last_ok_j+D_j。若所有配置相同且网络正常，最早 ODOWN 约为第 quorum 个 T_sdown 加上一个投票往返周期；形式化为 min{t | count(j:t>=T_sdown_j)>=quorum}+vote_rtt。若 peer 已 ODOWN，会立即投同意票；若 peer 尚未 SDOWN，不能提前投下线票。因此全局检测延迟由第 quorum 小的本地超时事件和消息传播共同决定，而不是单一全局定时器。
4. 下线投票与 leader 选举分离：is-master-down-by-addr 同时承载下线状态查询与 leader 投票。下线共识只看 down_state；故障转移领导者选举看 current_epoch、runid 与多数派授权。ODOWN 只是允许进入 failover 的前提，不代表某个 Sentinel 已取得执行权。
与前端概念对比：浏览器 setTimeout 或 AbortController.timeout 到期只触发当前上下文本地回调，类似 SDOWN，不能证明服务端全局不可用。ODOWN 更像对多个独立探针执行 Promise.allSettled 后按 rejected 数量阈值判定失败，强调跨上下文聚合。TypeScript 的类型收窄可依据单个 guard 在本作用域结构化成立；Java 接口强调显式名义契约。SDOWN 是本地时间谓词成立，ODOWN 需要多个 Sentinel 显式报告同一状态并达到法定人数。

### 3. 基础代码与实战验证
```text
基础代码与实战验证
以下为不依赖框架的伪代码，验证本地超时与 quorum 票数的计算关系。

常量:
D = 5000 # down-after-milliseconds，单位 ms
Q = 2    # quorum，需要的同意票数
A = 1000 # Sentinel 发起下线投票询问的周期，约 1s

状态:
sentinels = [S1,S2,S3]
for s in sentinels:
    s.last_ok = 0       # 最近一次有效 PING 回复时间
    s.state = UP        # UP / SDOWN / ODOWN
    s.peers = 其他哨兵

函数 tick(now):
    # 第一步：每个哨兵独立计算本地 SDOWN
    for s in sentinels:
        if now - s.last_ok >= D and s.state == UP:
            s.state = SDOWN  # 仅本进程视图变更，不直接触发故障转移

    # 第二步：SDOWN 哨兵向 peer 收集投票
    for s in sentinels where s.state == SDOWN:
        for p in s.peers:
            send SENTINEL is-master-down-by-addr ip port epoch runid to p

    # 第三步：处理响应并累计票数
    for s in sentinels:
        votes = 1 if s.state in [SDOWN, ODOWN] else 0 # 本地下线视图构成一票
        for p in s.peers:
            r = receive from p
            if r.down_state in [1,2]:
                votes += 1 # 1=对端 SDOWN，2=对端 ODOWN，均可作为下线同意票
        if votes >= Q and s.state == SDOWN:
            s.state = ODOWN # 达到法定人数后才进入客观下线

验证步骤:
1. t=0 切断 master 网络，所有 s.last_ok 不再更新。t=5000 时，S1/S2/S3 各自满足 now-last_ok>=D，全部进入 SDOWN。
2. S1 发起 is-master-down-by-addr。若 S2 回复 down_state=1，S1 的 votes=2，达到 Q，S1 标记 ODOWN。
3. 若只有 S1 进入 SDOWN，S2/S3 因分区未超时或不可达，S1 votes<2，则保持 SDOWN，不触发 failover。
4. 若 D1=1000,D2=5000,D3=10000,Q=2，最早 ODOWN 受第二小的 T_sdown 限制，约 max(T_sdown_1,T_sdown_2)+vote_rtt，而不是最大 D 或固定全局超时。
```

### 4. 常见误区与进阶思考
常见误区与进阶思考
误区一：把 down-after-milliseconds 理解为集群确认故障的总时长。该值只控制单个 Sentinel 的 SDOWN；ODOWN 还依赖 quorum、peer 的本地 D、投票周期和网络 RTT。若各 Sentinel 配置不一致，全局最早下线时间由第 quorum 个本地超时事件决定，而非平均值或最大值。
误区二：把 quorum 等同于 Sentinel 多数派或存活数量。quorum 是下线共识阈值；故障转移 leader 选举还需要基于 epoch 的多数派授权。quorum 过低可能在局部网络分区下形成误 ODOWN；quorum 高于当前可达 Sentinel 数则可能长期停留在 SDOWN，无法推进 failover。
思考题：三台 Sentinel 监控同一 master，down-after-milliseconds 分别为 1s、5s、10s，quorum=2。master 在 t=0 完全不可达且三台 Sentinel 之间网络正常。请推导最早 ODOWN 时间，并说明若第三台 Sentinel 与前两台断开，S1 是否能在 t=1s 后单独将 master 标记为 ODOWN，为什么？
