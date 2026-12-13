---
title: "每日基础技术总结 · 2026-12-13 · TCP零窗口探测(ZWP)防止死锁的Keepalive机制"
date: 2026-12-13 12:34:06
categories: [技术分享]
tags: ["技术分享", "后端基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-13 · TCP零窗口探测(ZWP)防止死锁的Keepalive机制

## 📚 今日主题

> **TCP零窗口探测(ZWP)防止死锁的Keepalive机制**（后端基础）

### 1. 核心概念速览
### 核心概念速览

TCP 零窗口探测（Zero Window Probe, ZWP）是 TCP 发送方在收到接收方通告窗口 `window = 0` 后，为避免双方永久停等而启动 `persist timer` 并周期性发送极小探测段的流控恢复机制。其本质是用 1 字节探针换取接收方最新的窗口通告，从而判断接收缓冲区是否已经释放。

TCP Keepalive 是另一类防僵死机制：当连接长时间空闲时，内核发送保活探测段，用于发现对端主机、协议栈或中间路径是否已失效，并回收半开连接。严格而言，ZWP 不是标准 Keepalive；但二者都属于 TCP 状态机中基于定时器和微小报文的活性/进展探测。

它解决的问题：接收端应用不消费数据导致零窗口、窗口更新 ACK 丢失、对端静默崩溃或网络单向失效，进而造成连接占用资源、请求悬挂、后端线程池与连接池泄漏。

它在体系中的位置：操作系统内核网络栈、TCP 有限状态机、流量控制与连接生命周期管理。对后端工程师而言，它直接决定长连接服务、数据库代理、RPC 框架、网关与 AI 推理服务在高并发背压下的可靠性与尾延迟表现。

### 2. 底层原理剖析
### 底层原理剖析

一、零窗口探测机制

1. 接收端 TCP 接收缓冲区被应用层消费速度拖慢，剩余空间为 0。
2. 接收端在 ACK 中将 `Window = 0` 通告给发送端。
3. 发送端停止发送新数据，启动 `persist timer`。
4. 定时器到期后，发送端发出一个零窗口探测段，通常携带 1 字节数据，序号为当前 `SND.NXT`。
5. 接收端若仍无缓冲空间，返回 ACK 且 `Window = 0`；发送端重置 `persist timer`。
6. 接收端若应用已读取数据，返回 ACK 且 `Window > 0`；发送端恢复数据发送。

伪状态机：

on receive ACK with Window == 0:
    snd_wnd = 0
    start persist_timer

on persist_timer_expire:
    probe = Segment(seq=SND.NXT, len=1, window=local_receive_window)
    send probe
    reset persist_timer with RTO or backoff policy

on receive ACK for probe:
    if advertised_window > 0:
        snd_wnd = advertised_window
        resume sending
    else:
        continue persisting

二、TCP Keepalive 机制

1. 连接在 `tcp_keepalive_time` 内无任何数据交换。
2. 内核发送 Keepalive probe，通常不承载新业务数据，序号常取已确认序号附近，避免推进 `SND.NXT` 或被解释为有效载荷。
3. 若对端 TCP 栈仍存活，会返回 ACK。
4. 若连续 `tcp_keepalive_probes` 次未在 `tcp_keepalive_intvl` 内收到响应，内核判定连接失效，向上层返回错误并关闭连接。

三、ZWP 与 Keepalive 的本质差异

ZWP 的触发条件是接收窗口为 0，目标是恢复流量控制进展；它发生在连接仍有数据待发送或刚被阻塞时。Keepalive 的触发条件是连接空闲，目标是检测链路或对端协议栈是否死亡；它不解决应用层不消费导致的零窗口。

四、与前端已有概念的异同

- TypeScript interface 只是编译期形状约束，运行时会擦除，不参与真实状态迁移；Java interface 是运行时多态契约，可通过默认方法承载行为。TCP ZWP/Keepalive 既不是语言抽象，也不是编译期检查，而是内核态协议状态机按序号、确认号、窗口字段和定时器执行的跨机器协同。
- 前端熟悉的 WebSocket heartbeat 属于应用层活性检测，能反映业务线程是否仍在处理消息；TCP Keepalive 只能证明对端 TCP 栈仍响应，不能证明应用进程健康。
- HTTP keep-alive 是应用层连接复用策略，与 TCP 层 Keepalive 同名但不同层；HTTP 连接空闲超时通常由应用服务器或代理控制，而 TCP Keepalive 由内核 socket 选项控制。

### 3. 基础代码与实战验证
```text
### 基础代码与实战验证

下面代码不依赖框架，仅演示 Linux 下开启 TCP Keepalive 与构造接收端不读取导致零窗口的最小验证环境。真正的 ZWP 报文由内核发出，必须通过抓包观察。

import socket
import time

def set_tcp_keepalive(sock, idle_sec=10, intvl_sec=3, probes=3):
    # 打开内核层 TCP 保活开关，使空闲连接触发 keepalive probe
    sock.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)
    # 空闲 idle_sec 秒后发送第一个 keepalive probe
    sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPIDLE, idle_sec)
    # 每次 probe 之间的等待间隔
    sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPINTVL, intvl_sec)
    # 连续失败 probes 次后内核判定连接失效
    sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPCNT, probes)

def start_server_without_recv(port=8080):
    srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    # 允许快速重启测试端口，避免 TIME_WAIT 影响实验
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind(('127.0.0.1', port))
    srv.listen(1)
    conn, addr = srv.accept()
    # 关键：只 accept，不调用 recv，让内核接收缓冲逐渐填满并通告 window=0
    time.sleep(60)
    return conn

def start_client_send_until_blocked(port=8080):
    cli = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    set_tcp_keepalive(cli, idle_sec=10, intvl_sec=3, probes=3)
    cli.connect(('127.0.0.1', port))
    # 非阻塞 send 便于观察本地发送缓冲或远端窗口耗尽时的阻塞点
    cli.setblocking(False)
    payload = b'x' * 4096
    try:
        while True:
            # 当对端接收窗口耗尽且本地发送缓冲满时，会抛出 BlockingIOError
            cli.send(payload)
    except BlockingIOError:
        pass
    return cli

验证步骤：
1. 启动 server_without_recv，使服务端应用层不消费数据。
2. 启动 client_send_until_blocked，持续写入数据。
3. 使用 tcpdump -i lo tcp port 8080 -w zwp.pcap 抓取报文。
4. 观察服务端 ACK 中 Window 字段逐渐变为 0。
5. 观察客户端内核在 persist timer 到期后发送 len=1 的 zero window probe。
6. 若服务端随后调用 recv 释放缓冲，下一个 ACK 的 Window 大于 0，客户端恢复发送。
7. 若服务端进程被 kill -9，客户端可能先看到 ZWP 无响应；若连接转入空闲，Keepalive 才会用于探测对端协议栈或链路是否失效。
```

### 4. 常见误区与进阶思考
### 常见误区与进阶思考

误区一：把 ZWP 当成 TCP Keepalive，或认为开启 SO_KEEPALIVE 就能解决零窗口死锁。ZWP 由接收窗口为 0 触发，用于恢复流控；Keepalive 由连接空闲触发，用于检测协议栈或链路失效。若应用线程 hang 但仍持有 socket 且不读取数据，TCP 栈可能仍响应 Keepalive ACK，连接不会被回收，业务却持续阻塞。

误区二：把 ACK 当作应用层已消费数据。TCP ACK 只确认数据进入对端接收缓冲，不代表上层已经 read/recv 并完成处理。真正的流控依据是接收端通告窗口；窗口为 0 时，即使 ACK 正常返回，发送端也不能继续注入新数据。

思考题：假设服务端进程卡死在业务锁中，但内核 TCP 栈仍正常响应 ACK；客户端持续发送数据并遇到 window=0。此时 TCP Keepalive 能否解除死锁？为什么？若不能，应该在哪一层补齐超时与熔断机制？

检验点：答案应指出 Keepalive 不能解除零窗口死锁，因为它只验证对端协议栈存活，不验证应用消费能力；解除死锁需要 ZWP 获取窗口变化、应用层请求超时、服务端读超时、连接级熔断或主动关闭连接。
