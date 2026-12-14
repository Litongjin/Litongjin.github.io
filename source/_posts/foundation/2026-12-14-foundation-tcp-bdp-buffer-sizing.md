---
title: "每日基础技术总结 · 2026-12-14 · TCP压力测试中的Bandwidth Delay Product (BDP) 计算公式与缓冲区配置"
date: 2026-12-14 09:42:02
categories: [技术分享]
tags: ["技术分享", "网络基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-14 · TCP压力测试中的Bandwidth Delay Product (BDP) 计算公式与缓冲区配置

## 📚 今日主题

> **TCP压力测试中的Bandwidth Delay Product (BDP) 计算公式与缓冲区配置**（网络基础）

### 1. 核心概念速览
Bandwidth Delay Product (BDP) 的严格定义是瓶颈链路带宽 C（bit/s）与往返时延 RTT（s）的乘积：BDP_bits = C × RTT，BDP_bytes = C × RTT / 8。它刻画的是为填满一条端到端链路的在途容量，必须同时处于“已发送未确认”状态的数据量。TCP 稳态吞吐上限近似为 min(cwnd, rwnd, 本地发送缓冲可用量) / RTT；当窗口 W < BDP 时，单流吞吐由窗口而非链路带宽限制。BDP 因此是压力测试中判断“压不满”究竟来自链路、拥塞窗口还是接收缓冲区的基准量。它在体系中的位置：向下对应网卡/链路串行化与排队，向上对应内核 socket 缓冲区（SO_SNDBUF/SO_RCVBUF、tcp_wmem/tcp_rmem）、TCP 流量控制 rwnd 与拥塞控制 cwnd，再往上影响 HTTP/2 flow-control window、代理缓冲区与压测工具 -w 参数。专业工程师必须掌握，否则容易把缓冲区不足误判为服务端性能差，或用多流总带宽掩盖单流窗口限制。

### 2. 底层原理剖析
1) 在途数据与链路空闲
瓶颈链路以 C 串行发送；发送端若要在 RTT 内持续以 C 发送，必须有 C×RTT 的数据已经离开应用、进入网络且尚未被确认。少于此值，链路出现空闲。
2) 吞吐公式
Throughput ≈ W/RTT，W = min(cwnd, rwnd, sndbuf_available)。要跑满 C，需 W ≥ BDP。
3) 接收窗口
rwnd 由接收缓冲区可用空间决定；SO_RCVBUF 限制内核接收缓冲，应用 read 慢会导致窗口收缩甚至 zero-window。Linux 的 tcp_rmem 自动调优受 rmem_max 约束；显式 setsockopt(SO_RCVBUF) 会关闭该 socket 的自动调优，且内核通常把设置值加倍记账。窗口缩放因子在三次握手时协商，因此接收端应在 listen 前设置监听 socket 的 SO_RCVBUF，accept 后再改可能来不及影响 WS。
4) 发送缓冲
SO_SNDBUF 至少 ≥ BDP，否则应用写入被本地缓冲卡住，无法维持 cwnd。
5) 窗口缩放
TCP 头 16-bit window 字段最大 65535 字节；WS 选项按 2^shift 放大，shift 最大 14，理论上限约 1 GiB。跨长肥网络必须启用 window scaling。
6) 拥塞控制差异
CUBIC 等丢包型为吸收丢包恢复，工程上常按 2×BDP 配置；BBR 的 cwnd_gain=2，接收窗口至少约 2×BDP 才不被 rwnd 卡住。过大缓冲区导致 bufferbloat：排队时延 ≈ buffer/C。
7) 压测方法
先测 C（多流 iperf3/链路规格），测 RTT（ping 或 tc netem），算 BDP；单流 iperf3 -w BDP；用 ss -ti 观察 cwnd、rwnd、rtt、retrans。短流受 initial cwnd（约 10 MSS）与慢启动限制，需长流或调 initcwnd。
与前端已有概念对比：HTTP/2 的 stream/connection flow-control window 与 TCP rwnd 都是信用窗口，但前者在应用/协议栈用户态、后者在内核 TCP；浏览器并发 6 条连接提升的是聚合吞吐，不改变单流 BDP 约束；DevTools 网络限速改变的是发送节奏，不等于扩大窗口。

### 3. 基础代码与实战验证
```text
import socket

def bdp_bytes(c_bps: float, rtt_s: float) -> int:
    # C 为瓶颈带宽(bit/s)，RTT 为往返时延(s)；/8 转为字节
    return int(c_bps * rtt_s / 8)

C = 10_000_000_000          # 10 Gbps
RTT = 0.020                 # 20 ms
BDP = bdp_bytes(C, RTT)
print('BDP bytes =', BDP)   # 25_000_000 bytes = 25 MB

# 接收端：必须在 listen 前设置 SO_RCVBUF；窗口缩放因子在握手时协商
srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.setsockopt(socket.SOL_SOCKET, socket.SO_RCVBUF, BDP)
srv.bind(('0.0.0.0', 9000))
srv.listen(1)
conn, _ = srv.accept()
# Linux 上 accepted socket 继承监听 socket 的 rcvbuf；getsockopt 通常返回约 2×BDP
print('SO_RCVBUF =', conn.getsockopt(socket.SOL_SOCKET, socket.SO_RCVBUF))

# 发送端：SO_SNDBUF 至少 BDP，否则本地发送缓冲会先于 cwnd/rwnd 成为瓶颈
cli = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
cli.setsockopt(socket.SOL_SOCKET, socket.SO_SNDBUF, BDP)
# cli.connect(('server', 9000))

# 实战验证（Linux）：
# sysctl -w net.core.rmem_max=50000000 net.core.wmem_max=50000000
# sysctl -w net.ipv4.tcp_rmem='4096 87380 50000000'
# sysctl -w net.ipv4.tcp_wmem='4096 65536 50000000'
# iperf3 -s
# iperf3 -c <server> -t 30 -P 1 -w 25000000
# ss -ti dst <server>   # 观察 cwnd/rwnd/rtt/retrans；若 cwnd≈BDP 而 rwnd<<BDP，查接收端缓冲/读取
```

### 4. 常见误区与进阶思考
误区1：把 BDP 当成“缓冲区越大越好”或只改一个参数。BDP 是维持满带宽的在途数据下限，不是上限；实际吞吐还受 cwnd、慢启动、应用读取速度、window scaling、接收端 rwnd 共同限制。只调大 SO_SNDBUF 而接收端 rwnd 很小，单流仍压不满；只调大 SO_RCVBUF 而应用不 read，窗口会被零窗口/小窗口卡死。
误区2：用多流总带宽倒推单流 BDP，或忽略缓冲区膨胀。iperf3 -P 8 跑满 10Gbps 不代表 -P 1 能跑满；每条流都有自己的 cwnd/rwnd 与 BDP 约束。缓冲区过大还会产生 bufferbloat：排队时延 ≈ buffer/C，RTT 被拉大，压测吞吐和时延同时失真。
思考题：100 Gbps、RTT=100 ms 的链路，BDP = 1.25 GB；而 TCP 窗口缩放最大 shift=14，16-bit 窗口理论上限约 1 GiB。单条 TCP 流在理想无丢包条件下能否跑满 100 Gbps？如果不能，瓶颈是带宽、窗口字段上限、cwnd 还是应用读取？要跑满应如何拆分与配置？
