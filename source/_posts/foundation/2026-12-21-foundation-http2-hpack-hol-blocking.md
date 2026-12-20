---
title: "每日基础技术总结 · 2026-12-21 · HTTP/2 多路复用 (Multiplexing) 中的头部压缩 (HPACK) 与队头阻塞问题"
date: 2026-12-21 07:02:18
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-21 · HTTP/2 多路复用 (Multiplexing) 中的头部压缩 (HPACK) 与队头阻塞问题

## 📚 今日主题

> **HTTP/2 多路复用 (Multiplexing) 中的头部压缩 (HPACK) 与队头阻塞问题**（操作系统基础）

### 1. 核心概念速览
HTTP/2 的本质是在 TCP 之上增加了一个二进制分帧层，把「请求-响应」从连接级语义降低为流（Stream）级语义。一条 TCP 连接承载多条双向 Stream，每条 Stream 有唯一的 31 位 Stream Identifier（客户端发起奇数、服务端发起偶数，单调递增且不可复用）；Message 被切分成带 stream id 的 Frame，接收端按 stream id 交错重组。协议层不再要求响应按请求顺序返回，因此消除了 HTTP/1.1 的应用层队头阻塞（pipelining 因响应保序而不可用的根因）。代价是：并发放进了同一条有序字节流，协议层无依赖不代表实现层无依赖。

HTTP/1.1 的性能瓶颈的另一半来自头部：每个请求都全量重传 Cookie / User-Agent / Accept-* 等文本字段，在 keep-alive 连接上属于纯粹的冗余字节。HPACK（RFC 7541）用三套机制压缩：① 静态表（RFC 7541 附录 A 预定义的 61 条 name/value，如 1=:authority、2=:method GET、4=:path /、7=:scheme https、8=:status 200、32=cookie、58=user-agent）；② 连接级动态表（FIFO，索引从 62 起，新条目插入队首并使所有已有动态条目索引 +1，超限从队尾驱逐，容量受 SETTINGS_HEADER_TABLE_SIZE 约束，默认 4096 字节）；③ 静态 Huffman 表编码字符串字面量，配合前缀整数编码（prefix integer，基 128 变长）。经压缩后，一个头字段常常退化为 1~3 字节的索引。

关键性质：HPACK 是**有状态、跨 Stream 共享、必须严格顺序同步**的差分压缩。编码器与解码器的表状态由「所有已发送 header block 的先后顺序」唯一确定，协议没有重同步机制。这一性质把 HTTP/2 的正确性强制绑定在 TCP 的有序可靠字节流上：任一 TCP 报文段丢失，内核接收缓冲区出现空洞，后续字节无法向上交付，于是**整条连接上所有 Stream 的帧**全部阻塞——这就是 HTTP/2 over TCP 的传输层队头阻塞，也是 QUIC/HTTP3 把 Stream 下沉到传输层、并把 HPACK 换成 QPACK 的直接动因。

掌握它的必要性：HTTP/2 是 gRPC 的传输基础（一个 RPC = 一个 Stream），其 SETTINGS 协商、per-stream + per-connection 两级流量控制（WINDOW_UPDATE，仅作用于 DATA 帧）、RST_STREAM/GOAWAY 生命周期，直接决定网关、Service Mesh sidecar、CDN 回源、连接池的实现细节与故障模式。不理解 HPACK 与三层 HOL，就无法解释「为什么弱网下开 H2 反而更慢」「为什么 gRPC 要配 keepalive 和 max_concurrent_streams」「为什么大 Cookie 会独占连接」。

### 2. 底层原理剖析
一、帧与状态机（协议底座）
帧头固定 9 字节：Length(24bit，不含帧头) | Type(8bit) | Flags(8bit) | R(1bit) | Stream Identifier(31bit)。Length 上限受 SETTINGS_MAX_FRAME_SIZE 约束（默认 16384）。帧类型：DATA=0x0、HEADERS=0x1、PRIORITY=0x2、RST_STREAM=0x3、SETTINGS=0x4、PUSH_PROMISE=0x5、PING=0x6、GOAWAY=0x7、WINDOW_UPDATE=0x8、CONTINUATION=0x9。
Stream 状态机：idle → open → half-closed(local|remote) → closed；RST_STREAM 可强制 closed，GOAWAY 之后不得再开新 Stream。HEADERS 与后续 CONTINUATION 必须连续发送，其间不允许插入其它帧——这意味着超大 header block（典型是巨型 Cookie）会独占整个连接。

二、多路复用的实现机制
发送侧：帧调度器在多个活跃 Stream 之间交错出帧，每个帧自带 stream id，因此并发与连接数解耦。接收侧：per-stream 重组缓冲（CONTINUATION 拼装 header block、DATA 帧按序追加）。流控是两级窗口（per-stream 与 per-connection），仅 DATA 帧消耗窗口，接收方以 WINDOW_UPDATE 归还；HEADERS/CONTINUATION 不消耗流控窗口——这是 CVE-2019-9516（HPACK bomb）与 header 膨胀攻击面的来源。

发送序列示意（Stream 1、3 交错）：
  HEADERS(sid=1,END_HEADERS) | HEADERS(sid=3,END_HEADERS) | DATA(sid=1) | DATA(sid=3) | DATA(sid=1,END_STREAM) | DATA(sid=3,END_STREAM)
若任一 TCP 段在中间丢失，上述所有帧在语义上互不相关，但在实现上必须一起等缺口补齐。

三、HPACK 的五种表示（首字节决定类型）
1) Indexed Header Field：1xxxxxxx，7 位前缀索引，直接命中静态表(1..61)或动态表(62+)。
2) Literal with Incremental Indexing：01xxxxxx，6 位前缀索引（0 表示 name 也是字面量），编码完成后写入动态表。
3) Literal without Indexing：0000xxxx；4) Literal Never Indexed：0001xxxx（敏感头，中间件不得索引）。
5) Dynamic Table Size Update：001xxxxx，改变动态表容量上限，必须出现在 header block 起始处。
字符串字面量：H(1bit) | Length(7 位前缀整数) | 字节序列；H=1 表示字节为 Huffman 编码。

四、动态表：顺序依赖的根源
动态表是插入队首的 FIFO，索引 62 指向最新条目。插入使所有已存在条目索引 +1；驱逐只发生在队尾，不改变其余条目索引。
伪代码：
  add(name,value): entries.insert(0,(name,value)); size += len(name)+len(value)+32; evict()

  evict(): while size > max_size: (n,v)=entries.pop(); size -= len(n)+len(v)+32
  lookup(idx): idx<=61 ? STATIC[idx-1] : entries[idx-62]
固定开销 32 字节/项（RFC 7541 §4.1），因此小 header 的索引收益并不总是正——这是 SETTINGS_HEADER_TABLE_SIZE=0 可以合法禁用的原因。

五、三层队头阻塞的精确区分
· L7 应用层 HOL：HTTP/1.1 同一连接请求串行，管道化受响应保序约束不可用。HTTP/2 用 stream id 消除。
· L4 传输层 HOL：TCP 单一有序字节流，段丢失即全局停滞，HTTP/2 的多路复用把所有 Stream 的等待耦合在一起（相对 H1 六连接，反而放大了单点故障影响面）。
· 压缩层 HOL：HPACK 跨 Stream 共享状态且无重同步，任一 header block 丢失/错序将导致后续全部 HEADERS 解码失败，只能 GOAWAY 重建连接。

六、与前端已有概念的差异对照
· 与 keep-alive + 域名分片对比：H1.1 是「用连接数换并发」（浏览器 6 连接/域名是绕过 L7 HOL 的工程妥协）；H2 是「用帧标签换并发」，并发度与连接数解耦，但把并发重新塞回一条字节流。
· 与 JS 事件循环对比：多 Stream 交错类似单线程上多个 pending 任务共享一个执行栈，都是「逻辑并发、物理串行」。差异在于：事件循环的调度在用户态由引擎独占，H2 的帧调度是协议层协商结果，且受对端 MAX_CONCURRENT_STREAMS 与流控窗口约束。
· 与前端 memoization 对比：动态表是会话级、写时同步的共享字典；memoize 的结果幂等、可随时丢弃，而 HPACK 表错位即连接级故障，二者容错语义完全不同。

### 3. 基础代码与实战验证
```text
# ---------- 段 1：HPACK 前缀整数编码（RFC 7541 §5.1），纯标准库可直接运行 ----------
def encode_int(value, prefix_bits, mask):
    limit = (1 << prefix_bits) - 1
    if value < limit:
        return bytes([mask | value])          # 值可塞进前缀，单字节即成
    out = bytearray([mask | limit])           # 全 1 前缀表示『后面还有续字节』
    value -= limit
    while value >= 128:
        out.append((value & 0x7F) | 0x80)      # 低 7 位 + 续位标志，基 128 变长
        value >>= 7                            # 低位组在前（小端分组）
    out.append(value)
    return bytes(out)

def decode_int(buf, prefix_bits):
    limit = (1 << prefix_bits) - 1
    v = buf[0] & limit                         # 先取前缀值
    if v < limit:
        return v, 1
    i, shift = 1, 0
    while True:
        b = buf[i]
        v += (b & 0x7F) << shift               # 逐组左移拼接，恢复原值
        i += 1
        if not (b & 0x80):
            return v, i
        shift += 7

# ---------- 段 2：静态表 + 动态表，验证『索引命中』与『插入使旧索引 +1』 ----------
STATIC = [(b':authority', b''), (b':method', b'GET'), (b':method', b'POST'), (b':path', b'/'),
          (b':path', b'/index.html'), (b':scheme', b'http'), (b':scheme', b'https'),
          (b':status', b'200'), (b':status', b'204'), (b':status', b'206'), (b':status', b'304'),
          (b'cookie', b''), (b'user-agent', b'')]  # 真实表共 61 条，此处截取演示

class DynamicTable:
    def __init__(self, max_size=4096):
        self.entries, self.size, self.max_size = [], 0, max_size
    def add(self, name, value):
        self.entries.insert(0, (name, value))          # 新条目插队首 -> 绝对索引恒定从 62 起
        self.size += len(name) + len(value) + 32       # 32 字节固定开销，防小字段刷表
        while self.size > self.max_size:
            n, v = self.entries.pop()                  # 只从队尾驱逐，不改变其余条目索引
            self.size -= len(n) + len(v) + 32
    def lookup(self, idx):
        return self.entries[idx - 62]

# 编码 :method: GET -> 静态表索引 2 -> 0x80|2 = 0x82，15 字节变 1 字节
assert encode_int(2, 7, 0x80) == b'\x82'
assert decode_int(b'\x82', 7) == (2, 1)
assert decode_int(encode_int(1337, 5, 0x00), 5) == (1337, 3)   # 跨 3 字节变长回归

dt = DynamicTable(4096)
dt.add(b'x-trace', b'abc'); dt.add(b'cookie', b'session=deadbeef')
assert dt.lookup(62) == (b'cookie', b'session=deadbeef')       # 62 = 最新
assert dt.lookup(63) == (b'x-trace', b'abc')                   # 旧条目被顶到 63
# 结论：解码器必须按 header block 到达顺序重放 add，才能得到同一张表 -> 顺序依赖是硬约束

# ---------- 段 3：Node 内置 http2，观察一条 TCP 连接上的多 Stream 交错 ----------
# const http2 = require('node:http2');
# const srv = http2.createServer();
# srv.on('stream', (s, h) => { console.log('sid', s.id, h[':path']);  // 同连接不同 sid
#   s.on('data', d => console.log('DATA', s.id, d.length));           // DATA 帧交错到达
#   s.end('ok'); });
# srv.listen(8080);
# 客户端用 http2.connect('http://127.0.0.1:8080') 连续 request() 三次，
# 服务端日志会显示 sid 1/3/5 的 DATA 事件交叉出现，但底层只有一条 socket -> 证明逻辑并发、物理串行。
```

### 4. 常见误区与进阶思考
误区一：把「HTTP/2 消除了队头阻塞」当作结论记住。它只消除了 L7 的响应保序约束；L4 的 TCP HOL 不但没消除，反而被放大——因为并发的所有 Stream 共享同一条字节流与同一个拥塞窗口。在 1% 左右丢包的链路上，H1 的 6 条连接只有受影响的那条降速，而单条 H2 连接会让全部 Stream 一起等待重传，实测吞吐可能反而更低。再叠加 HPACK 的跨 Stream 状态依赖：丢失的段若承载 HEADERS，则后续所有 Stream 的 header block 都无法解码（协议无重同步能力），只能 GOAWAY 重建连接，代价包括 TLS 握手与动态表重建。结论：HTTP/2 的低延迟优势建立在低丢包率链路上；高丢包场景必须换 QUIC。

误区二：认为单连接 + 无限并发 Stream 是最优形态。三处硬约束：① MAX_CONCURRENT_STREAMS 由对端 SETTINGS 声明，超出的请求会被排队或 REFUSED_STREAM；② per-connection 流控窗口是全局瓶颈，慢 Stream 会拖累快 Stream；③ HPACK 动态表是连接级共享状态，服务端每连接至少维护 4KB 起，加上 Huffman 解码开销，海量连接时内存与 CPU 成本显著。工程上仍需少量并行连接（多域名/多源），但受 SNI 与证书约束，跨源复用会触发 421 Misdirected Request。另外不要混淆：HPACK 只压缩头部，body 压缩仍属 content-encoding（Brotli/gzip）；PUSH_PROMISE 已被主流浏览器移除，不应再纳入架构假设。

思考题：一条 HTTP/2 连接上同时有 50 个 Stream 在传输，此时链路上恰好丢失一个 TCP 段，该段承载的是 Stream #7 的一个 DATA 帧。请回答：(a) 从内核 socket 接收队列到应用层帧解析器，字节流交付何时恢复？(b) 在此期间其余 49 个 Stream 的帧能否被解析，为什么？(c) 若丢失段承载的是一个使用 Literal with Incremental Indexing 的 HEADERS 帧，故障半径是否更大？请据此说明 QPACK 为什么必须引入 Encoder Stream / Decoder Stream、Required Insert Count 与 Section Acknowledgment，而不是简单地沿用 HPACK。提示：从「字节流有序交付 vs 无序交付」与「有状态压缩是否具备可控的局部阻塞语义」两个维度作答。
