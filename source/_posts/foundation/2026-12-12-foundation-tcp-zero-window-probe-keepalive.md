---
title: "每日基础技术总结 · 2026-12-12 · TCP零窗口探测(ZWP)防止死锁的Keepalive机制"
date: 2026-12-12 08:00:00
categories: [技术分享]
tags: ["技术分享", "后端基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-12 · TCP零窗口探测(ZWP)防止死锁的Keepalive机制

## 📚 今日主题

> **TCP零窗口探测(ZWP)防止死锁的Keepalive机制**（后端基础）

### 1. 核心概念速览
### 1. 核心概念速览
- 定义：TCP 零窗口探测（Zero Window Probe, ZWP）是发送方在接收到接收方通告窗口为 0 后，通过 persist timer 周期性发送极小探测段，以恢复可能丢失的窗口更新，防止双方因流控状态不一致而死锁的传输层机制。
- 本质：它不是应用层保活，而是 TCP 滑动窗口协议在接收端缓冲区耗尽时的自愈控制面；探测段消耗 1 个序列号，强制接收端返回带最新 Window Size 的 ACK。
- 解决的问题：接收方打开窗口后发送的 Window Update 丢失，发送方仍认为窗口为 0 不再发数据，接收方等待数据到达，连接进入永久静默。
- 机制边界：ZWP 处理窗口关闭与恢复导致的死锁；TCP Keepalive 处理长时间空闲链路对端不可达导致的半开连接，两者触发条件、定时器、报文语义均不同。
- 体系位置：位于 OSI 传输层、TCP 状态机、内核网络栈，是可靠字节流抽象的地基之一；后端长连接、RPC、数据库连接池、消息队列、AI 推理服务流式响应都依赖其正确性。
- 为什么必须掌握：前端常把 HTTP Keep-Alive、WebSocket heartbeat、fetch timeout 当作连接可靠性全部，但这些都工作在应用层或浏览器网络栈之上；若不理解 TCP 层窗口、重传、persist timer、keepalive，就无法定位 ECONNRESET、write block、stale connection、LB idle timeout、gRPC DEADLINE 等跨层故障。

### 2. 底层原理剖析
### 2. 底层原理剖析
- 正常流控：接收方在每次 ACK 中通告 RCV.WND；发送方实际可发送窗口受接收窗口与拥塞窗口共同约束；当通告窗口为 0，发送方不得发送新数据。
- 死锁形成：
  1) 接收方缓冲区满，通告 window=0。
  2) 应用读取数据，缓冲区腾空，接收方发送 window update。
  3) 该 update 因中间设备、校验失败、路由抖动或乱序被丢弃。
  4) 发送方状态仍为 window=0，不再发数据；接收方状态为已开窗，等待数据；若无外部干预，连接永久僵死。
- ZWP 状态机，发送方内核简化：
  if advertised_window == 0:
      suspend_new_data_transmission()
      start_persist_timer(initial_interval)
  on persist_timeout:
      send_probe(seq=snd_nxt, len=1)
      increase_persist_timer_backoff()
  on probe_ack:
      advertised_window = ack.window_size << window_scale
      if advertised_window > 0:
          resume_new_data_transmission()
      else:
          restart_persist_timer()
  on persist_max_retries or timeout:
      abort_connection()
- 报文关键点：探测段通常携带 1 字节 payload，而不是纯 ACK；纯 ACK 可能被对端视为重复确认而不触发窗口刷新，1 字节数据迫使接收方产生新的 ACK 并携带当前 Window Size。
- 与 TCP Keepalive 对比：
  触发源：ZWP 由远端通告 window=0 触发；Keepalive 由本地连接空闲计时器触发。
  目的：ZWP 恢复流控窗口；Keepalive 探测对端进程、主机、NAT、负载均衡是否仍可达。
  默认：ZWP 是 TCP 协议栈必备行为；SO_KEEPALIVE 默认关闭，Linux 默认 idle 7200s、interval 75s、probes 9。
  报文：ZWP 消耗一个新序列号；Keepalive probe 通常复用最后一个已确认序列号附近的不消耗新数据的探测语义，具体实现可带 1 字节或使用特殊序号，目标是获得 ACK 或 RST。
  失败后果：ZWP 多次失败可判定对端死掉并关闭连接；Keepalive 多次失败判定半开连接并释放本地资源。
- 前端已有概念对照：
  HTTP/1.1 Keep-Alive：复用 TCP 连接，属于应用层连接管理，不保证底层窗口不死锁。
  WebSocket heartbeat、gRPC ping：应用层活性探测，能发现链路或代理空闲超时，但不能替代 TCP ZWP 的窗口恢复。
  AbortController、fetch timeout：JS 运行时取消或超时，作用在请求生命周期，无法修复内核 TCP 状态机里的窗口丢失。
  Java interface 与 TS interface 的差异可作层次类比：Java interface 是 JVM 运行期契约，TS interface 是编译期类型擦除；同理 TCP Keepalive 是内核运行期连接状态机行为，应用层 heartbeat 只是用户态协议约定，二者不在同一抽象层。

### 3. 基础代码与实战验证
```text
### 3. 基础代码与实战验证
A. 发送方内核状态机伪代码：
if advertised_window == 0:
    snd_wnd = 0
    start_persist_timer()
on persist_timeout:
    send_probe(seq=snd_nxt, len=1)  # 零窗口探测，强制 ACK 带回最新 window
    backoff_persist_timer()
on probe_ack:
    advertised_window = ack.window_size << window_scale
    if advertised_window > 0:
        snd_wnd = min(advertised_window, cwnd)
        resume_send()
    else:
        restart_persist_timer()
on persist_probe_limit:
    close_connection()

B. TCP Keepalive 状态机伪代码：
if idle_time > keepalive_idle:
    send_keepalive_probe()
    if ack_received:
        reset_idle_timer()
    else:
        failed += 1
        if failed >= keepalive_cnt:
            close_connection()

C. Linux 双端验证步骤：
1. 接收端运行如下 Python，accept 后 sleep，不调用 recv，使内核接收缓冲填满后向发送端通告 window=0：
import socket, time
srv = socket.socket()
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind(('127.0.0.1', 9000))
srv.listen(1)
conn, _ = srv.accept()
time.sleep(30)  # 30 秒内不读取，制造零窗口
while True:
    data = conn.recv(4096)  # 一旦读取，接收窗口打开，ZWP 获得恢复
    if not data:
        break

2. 发送端运行如下 Python，持续写入直到 send 阻塞；协议栈在零窗口期间由 persist timer 发 1 字节探测：
import socket
cli = socket.socket()
cli.connect(('127.0.0.1', 9000))
payload = b'x' * 4096
for _ in range(10000):
    cli.send(payload)  # 窗口为 0 时阻塞在内核发送队列，不影响 ZWP 定时器继续探测

3. 抓包验证：
sudo tcpdump -i lo -nn 'tcp port 9000 and greater 0'
观察点：接收端 sleep 期间，发送端会出现长度很小的 TCP 探测包；随后接收端 recv 后，ACK 中 Window Size 从 0 变为非 0，发送端恢复大块数据传输。

D. 区分 Keepalive 配置：
import socket
sock = socket.socket()
sock.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)  # 开启 TCP Keepalive，只检测空闲死链
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPIDLE, 10)  # 空闲 10 秒后发 keepalive probe
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPINTVL, 3)  # probe 间隔 3 秒
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPCNT, 3)   # 连续 3 次无响应判定连接失效
# 注意：上述配置不会替代 ZWP；零窗口恢复仍由内核 persist timer 处理。
```

### 4. 常见误区与进阶思考
### 4. 常见误区与进阶思考
- 误区一：把 ZWP 当成 TCP Keepalive。ZWP 的输入是远端 Window Size=0，目标是恢复流控；Keepalive 的输入是本地空闲计时器，目标是探测半开连接。应用层 heartbeat 可以补充 Keepalive 无法覆盖的业务活性，但无法修复 TCP 窗口更新丢失。
- 误区二：认为零窗口时发送方完全静止。协议栈虽不能发送正常数据，但 persist timer 会周期性发出 1 字节探测段；若实现没有正确执行 ZWP，或对中间设备把小探测包丢弃且无重试上限，就会造成僵死连接或过早 RST。
- 思考题：如果负载均衡器在 TCP 连接空闲 60 秒后静默丢弃映射，而应用层 WebSocket ping 间隔为 90 秒，同时接收端曾通告零窗口且 Window Update 丢失，请推演这条连接在 0 到 120 秒内可能经历哪些状态迁移，以及为什么仅调大 SO_KEEPALIVE 或仅增加应用心跳都不能同时解决半开连接与零窗口死锁。
