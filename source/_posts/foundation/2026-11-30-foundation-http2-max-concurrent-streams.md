---
title: "每日基础技术总结 · 2026-11-30 · HTTP/2 SETTINGS参数交换中对最大并发流（MAX_CONCURRENT_STREAMS）的限制影响"
date: 2026-11-30 07:02:49
categories: [技术分享]
tags: ["技术分享", "网络基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-11-30 · HTTP/2 SETTINGS参数交换中对最大并发流（MAX_CONCURRENT_STREAMS）的限制影响

## 📚 今日主题

> **HTTP/2 SETTINGS参数交换中对最大并发流（MAX_CONCURRENT_STREAMS）的限制影响**（网络基础）

### 1. 核心概念速览
HTTP/2 SETTINGS 中的 MAX_CONCURRENT_STREAMS 是端点向对端通告的流准入上限，本质是二进制分帧层对多路复用连接的并发流数量控制。它不是连接数限制，也不是应用层 Promise 并发池，而是协议状态机层面的许可：发送该 SETTINGS 的一方限制对端可发起、并保持处于 open / half-closed 状态的流数量。它解决单连接多路复用下的资源过载问题：服务端可防止一个连接创建过多请求流导致内存、调度与流控状态爆炸；客户端也可限制服务器推送流。前端视角中，超限请求会在网络栈内排队，DevTools 通常表现为单连接下的 stalled/queued，而非新建 TCP 连接。位于应用协议与传输复用之间，是理解浏览器请求调度、HTTP/2 连接合并、gRPC 并发、AI 流式响应背压的关键。

### 2. 底层原理剖析
HTTP/2 连接建立后，双方发送 SETTINGS 帧。初始无限制，收到 SETTINGS 后按通告值执行；SETTINGS 可动态更新。SETTINGS 是单向通告而非协商，对端必须遵守。参数具有方向性：
- 客户端收到服务端 SETTINGS_MAX_CONCURRENT_STREAMS = N：客户端最多允许同时存在 N 个由客户端发起且未关闭的流。
- 服务端收到客户端 SETTINGS_MAX_CONCURRENT_STREAMS = M：服务端最多允许同时存在 M 个由服务端发起的流（主要是 Push；不开启推送时影响较小）。

状态机流程：
1. idle -> open：发送 HEADERS 创建流。创建前，发起方检查 activeOutgoing < peerAdvertisedMax，否则只能在协议栈内排队。
2. open / half-closed(local) / half-closed(remote)：仍占用并发配额，因为请求或响应至少有一侧未完成，端点仍保留流状态、流控窗口与回调。
3. closed：释放配额，排队中的新流可被激活。
4. SETTINGS 更新：收到新的 MAX_CONCURRENT_STREAMS 立即改变后续准入；若新值变小，已存在的流不会被自动关闭，但发起方不得再让总数超过新值；接收方对超限的新流可返回 REFUSED_STREAM 或 PROTOCOL_ERROR。

伪代码：
class Endpoint {
  localMax // 本端配置，限制对端发起的流
  peerMax = Infinity // 对端 SETTINGS 通告，限制本端发起的流
  outgoingActive = 0
  incomingActive = 0
  queue = []

  onPeerSettings(settings) {
    peerMax = settings.MAX_CONCURRENT_STREAMS
    drainQueue()
  }

  sendRequest(request) {
    if (outgoingActive >= peerMax) { queue.push(request); return }
    outgoingActive++
    sendHeaders(newStreamId) // idle -> open
  }

  onIncomingHeaders(id) {
    if (incomingActive >= localMax) {
      sendRstStream(id, REFUSED_STREAM) // 准入失败，不是连接错误
      return
    }
    incomingActive++
  }

  onStreamClosed(id, direction) {
    if (direction === outgoing) outgoingActive--
    else incomingActive--
    drainQueue()
  }
}

与前端已有概念对比：HTTP/1.1 浏览器并发限制是每域名多个 TCP 连接，每个连接一次承载一个请求/响应；MAX_CONCURRENT_STREAMS 是单 TCP 连接内的逻辑流许可。它也类似前端 Promise 并发池，但由协议帧与状态机强制，发生在浏览器网络栈/服务器 HTTP/2 实现内部，应用层 fetch 无法绕过。

### 3. 基础代码与实战验证
```text
const http2 = require('http2');

// 服务端在 HTTP/2 连接建立时发送 SETTINGS，maxConcurrentStreams=2 表示限制客户端可发起的并发流数量。
const server = http2.createServer({ settings: { maxConcurrentStreams: 2 } });
let serverActive = 0;

server.on('stream', (stream, headers) => {
  const id = stream.id;
  serverActive++;
  console.log(`[server] accept stream=${id} active=${serverActive}`);
  setTimeout(() => {
    stream.respond({ ':status': 200 });
    stream.end(`ok-${id}`);
    serverActive--;
    console.log(`[server] close stream=${id} active=${serverActive}`);
  }, 300);
});

server.listen(0, () => {
  const port = server.address().port;
  const client = http2.connect(`http://localhost:${port}`);

  // 等客户端收到服务端 SETTINGS 后再发请求，确保准入限制已经在客户端协议栈生效。
  client.once('remoteSettings', (settings) => {
    console.log('[client] peer maxConcurrentStreams =', settings.maxConcurrentStreams);

    let finished = 0;
    const start = Date.now();
    for (let i = 0; i < 6; i++) {
      const req = client.request({ ':method': 'GET', ':path': `/${i}` });
      req.on('response', () => {
        console.log(`[client] stream=${req.id} response at ${Date.now() - start}ms`);
      });
      req.on('data', () => {}); // 消费 DATA 帧，推动流进入 closed
      req.on('end', () => {
        if (++finished === 6) {
          client.close();
          server.close();
        }
      });
      req.end();
    }
  });
});
```

### 4. 常见误区与进阶思考
误区一：把 MAX_CONCURRENT_STREAMS 理解为服务端自身能处理的响应总数或总流数。它是发送方限制对端创建的流：服务端发出的 SETTINGS 限制客户端请求流，客户端发出的 SETTINGS 限制服务器推送流。
误区二：认为 HTTP/2 多路复用就意味着前端可以无限制并发，或把该参数与流量控制混淆。MAX_CONCURRENT_STREAMS 是流数量准入，INITIAL_WINDOW_SIZE / connection window 是字节级流控；即使并发流未超限，仍可能因窗口耗尽而停滞。降低该值也不会立即关闭已存在流，只会影响新流创建，超限新流可能被 REFUSED_STREAM。
进阶思考：服务端将 MAX_CONCURRENT_STREAMS 从 100 动态降为 1，连接上已有 80 个 open/half-closed 流。请推演：为什么这些流仍可继续收发？新请求为何被排队或拒绝？如果此时客户端发送 HEADERS 创建新流，服务端返回 REFUSED_STREAM 与 PROTOCOL_ERROR 的边界是什么？这与应用层重试、HTTP/3 的流限制有何本质差异？
