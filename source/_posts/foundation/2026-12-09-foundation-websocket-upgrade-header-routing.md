---
title: "每日基础技术总结 · 2026-12-09 · WebSocket连接建立过程中的Upgrade Header校验与服务端路由分发"
date: 2026-12-09 10:19:14
categories: [技术分享]
tags: ["技术分享", "网络基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-09 · WebSocket连接建立过程中的Upgrade Header校验与服务端路由分发

## 📚 今日主题

> **WebSocket连接建立过程中的Upgrade Header校验与服务端路由分发**（网络基础）

### 1. 核心概念速览
## 1. 核心概念速览
WebSocket 连接建立不是新建一条传输层连接，而是在既有 TCP 连接上通过 HTTP/1.1 Upgrade 机制完成应用层协议切换。客户端以普通 HTTP GET 发起握手，服务端必须校验 Upgrade、Connection、Sec-WebSocket-Key、Sec-WebSocket-Version 等 Header，确认请求满足 RFC 6455 后返回 101 Switching Protocols 与 Sec-WebSocket-Accept；此后同一 TCP 字节流不再按 HTTP 报文解析，而按 WebSocket Frame 解析。
本质解决的问题：复用 HTTP 端口、代理与鉴权语义，同时获得全双工、低开销、服务端可主动推送的长连接通道。机制是一次 HTTP 握手授权加协议状态机切换。
在整个体系中的位置：位于应用层协议边界，介于 HTTP 语义与自定义二进制帧协议之间，是实时通信、协作编辑、AI 流式推理、长任务进度推送的基础设施。在 HTTP/2 与 HTTP/3 中，WebSocket 可通过扩展 CONNECT 建立，但 HTTP/1.1 Upgrade 仍是理解协议切换、Header 校验与网关分发的基线。专业工程师必须掌握它，因为它决定连接能否建立、鉴权在哪一层生效、网关与负载均衡如何分发、以及后续消息路由为何不能再依赖 HTTP URL。

### 2. 底层原理剖析
## 2. 底层原理剖析
握手请求关键字段：
- Request-Line：GET /path?query HTTP/1.1，决定初始路由入口。
- Upgrade：websocket，声明目标协议。
- Connection：Upgrade，告诉中间设备该连接要协议升级；在 HTTP/1.1 中 Connection 是逐跳 Header。
- Sec-WebSocket-Key：Base64 编码的 16 字节随机数，用于防止误把普通 HTTP 请求当 WS，并提供一次性校验因子。
- Sec-WebSocket-Version：13，协商 WebSocket 主版本。
- 可选字段：Sec-WebSocket-Protocol（客户端提议子协议列表，服务端只能回选其一或不回）、Sec-WebSocket-Extensions、Cookie、Authorization。

服务端校验顺序：
1. HTTP parser 解析请求行与 Header。
2. Router 先按 method、path、host、query 匹配到允许 upgrade 的 endpoint。
3. Upgrade validator 检查 Upgrade token 是否为 websocket，Connection token 是否包含 upgrade，version 是否支持，key 是否存在且解码后为 16 字节。
4. Auth middleware 可在握手前读取 Cookie、Header、Query 完成身份绑定；一旦返回 101，后续帧不再携带这些 HTTP 元数据。
5. 计算 accept：Base64(SHA1(key + fixed GUID))。GUID 为 258EAFA5-E914-47DA-95CA-C5AB0DC85B11。
6. 写入 101 response headers，刷新 HTTP writer，将 socket 从 HTTP request/response 状态机切换到 WebSocket frame reader/writer。

路由分发本质：
HTTP 路由是请求级映射：每个 request 带完整 URL 与 Headers，处理完即结束。WebSocket 路由是连接级绑定：只在握手 URL 与 Header 上做一次决策，之后所有消息都投递给该连接绑定的 handler、session 或 channel。

与前端概念对比：
fetch 的生命周期是 Request、Response、Body stream；WebSocket 的生命周期是 HTTP handshake、protocol switch、frame events。Express 或 Koa 的 next 洋葱模型适用于 HTTP 请求响应；WS 握手可被中间件拦截，但 101 之后控制权交给事件循环与帧解析器，不再存在同步 return response。

若用类型系统类比：TS interface 只在编译期约束对象形状，运行时会被擦除；Java interface 是真实的运行时类型契约。Upgrade Header 校验既不像 TS 类型，也不像 Java 接口，它是网络协议状态机的运行时准入谓词：Header 不满足即返回 HTTP 4xx，满足才允许字节流语义突变。

### 3. 基础代码与实战验证
```text
## 3. 基础代码与实战验证
const http = require('http');
const crypto = require('crypto');
const GUID = '258EAFA5-E914-47DA-95CA-C5AB0DC85B11';

function hasUpgradeToken(value) {
  if (typeof value !== 'string') return false;
  // Connection 是逐跳 Header，可能包含多个 token，如 keep-alive, upgrade
  return value.split(',').some(function token(item) {
    return item.trim().toLowerCase() === 'upgrade';
  });
}

function isValidUpgrade(req) {
  const upgrade = req.headers['upgrade'];
  const connection = req.headers['connection'];
  const key = req.headers['sec-websocket-key'];
  // Upgrade 值必须是 websocket，大小写不敏感；Key 解码后必须是 16 字节随机数
  return typeof upgrade === 'string'
    && upgrade.toLowerCase() === 'websocket'
    && hasUpgradeToken(connection)
    && req.headers['sec-websocket-version'] === '13'
    && typeof key === 'string'
    && Buffer.from(key, 'base64').length === 16;
}

function acceptKey(key) {
  // 固定 GUID 与随机 key 拼接后 SHA1，再 Base64；这是服务端证明理解握手的关键
  return crypto.createHash('sha1').update(key + GUID).digest('base64');
}

const server = http.createServer(function onRequest(req, res) {
  // 没有 Upgrade 的普通请求仍由 HTTP router 处理；这里演示拒绝非握手流量
  res.writeHead(400, { 'Content-Type': 'text/plain' });
  res.end('not a websocket handshake');
});

server.on('upgrade', function onUpgrade(req, socket, head) {
  // Node 在识别到协议升级后交出原始 TCP socket；head 是可能已预读的首帧字节
  if (!isValidUpgrade(req)) {
    socket.write('HTTP/1.1 400 Bad Request\r\nConnection: close\r\n\r\n');
    socket.destroy();
    return;
  }

  const url = new URL(req.url, 'http://' + req.headers.host);
  const route = url.pathname; // 连接级路由入口；101 后消息不再携带 pathname

  if (route === '/chat') {
    bindChatSession(socket, req);
  } else if (route === '/ai-stream') {
    bindAiStreamSession(socket, req);
  } else {
    socket.write('HTTP/1.1 404 Not Found\r\nConnection: close\r\n\r\n');
    socket.destroy();
    return;
  }

  const key = req.headers['sec-websocket-key'];
  const accept = acceptKey(key);
  const response = [
    'HTTP/1.1 101 Switching Protocols',
    'Upgrade: websocket',
    'Connection: Upgrade',
    'Sec-WebSocket-Accept: ' + accept,
    '',
    ''
  ].join('\r\n');
  socket.write(response);

  // 从这里开始，socket 的数据回调必须交给 WebSocket frame parser，而不是 HTTP parser
  startFrameLoop(socket, head, route);
});

function bindChatSession(socket, req) { /* 绑定 userId、room、权限上下文 */ }
function bindAiStreamSession(socket, req) { /* 绑定 task id、model、stream 背压策略 */ }
function startFrameLoop(socket, head, route) { /* 解析 FIN、opcode、mask、payload length，并投递给 route 对应 handler */ }

server.listen(8080);
```

### 4. 常见误区与进阶思考
## 4. 常见误区与进阶思考
误区一：把 WebSocket 当成持续发送 HTTP 请求。101 之后 HTTP 报文解析终止，后续是 WebSocket frame；网关若仍按 HTTP path 逐消息路由会失败。路由只发生在握手请求。

误区二：忽略 Connection 与 Upgrade 的逐跳语义及代理透传。反向代理未配置协议升级，或未保留 Sec-WebSocket-Key、Sec-WebSocket-Accept，会导致握手被当作普通 HTTP，或出现 400、502。另需明确：Sec-WebSocket-Key 不是鉴权凭据，只是协议一致性校验；鉴权必须依赖 Cookie、Header、子协议或 ticket，并在握手前完成。

进阶思考：如果服务端在返回 101 前已经预读了客户端首帧字节 head，路由分发应如何在 HTTP 握手状态与 WS 帧状态之间移交缓冲区？若网关在 TLS 终结后重新建立后端连接，如何保证 Upgrade Header 校验、子协议协商与连接级 session affinity 不被破坏？
