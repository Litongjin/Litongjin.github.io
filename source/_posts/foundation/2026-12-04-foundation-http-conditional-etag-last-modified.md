---
title: "每日基础技术总结 · 2026-12-04 · HTTP ETag与Last-Modified联合使用的条件请求（If-None-Match/If-Modified-Since）逻辑"
date: 2026-12-04 07:02:33
categories: [技术分享]
tags: ["技术分享", "网络基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-04 · HTTP ETag与Last-Modified联合使用的条件请求（If-None-Match/If-Modified-Since）逻辑

## 📚 今日主题

> **HTTP ETag与Last-Modified联合使用的条件请求（If-None-Match/If-Modified-Since）逻辑**（网络基础）

### 1. 核心概念速览
HTTP 条件请求是缓存验证机制：客户端在复用已缓存表示前，通过 If-None-Match 携带先前响应的 ETag 列表，或通过 If-Modified-Since 携带先前响应的 Last-Modified 时间；服务端将请求验证器与当前资源的 ETag/Last-Modified 比较。若判定当前表示未变化，返回 304 Not Modified，无消息体，仅刷新缓存头部；若已变化或无法判定，返回 200 及新表示与新验证器。ETag 是资源表示的版本标识，强 ETag 要求字节级一致，弱 ETag W/ 仅保证语义等价；Last-Modified 是秒级 HTTP-date 元数据。联合使用时，If-None-Match 优先级高于 If-Modified-Since：只要请求携带 If-None-Match，服务端就以 ETag 匹配结果决定 304/200，并忽略 If-Modified-Since；只有没有 If-None-Match 时才用时间比较。它解决的核心问题是：在不重新传输 body 的前提下确认缓存新鲜度，降低带宽、延迟与源站压力，同时维持缓存一致性。它位于应用层 HTTP 缓存、CDN revalidation、浏览器与 Service Worker 缓存、API 资源版本控制的核心路径；在 AI 服务中也对应模型权重、推理结果、静态资源的版本校验与边缘缓存失效问题。专业工程师必须掌握，因为它决定缓存正确性、并发更新安全性、跨代理与 CDN 的一致行为，是后端高可用与前端性能优化的底层协议基础。

### 2. 底层原理剖析
底层机制可抽象为状态机与比较函数。服务端为每个可缓存表示维护两个验证器：currentETag 与 currentLastModified。客户端缓存保存上次响应的验证器。下一次同 URI 请求进入 revalidation 时，浏览器或代理自动生成条件头。

判定顺序：
1. 若请求存在 If-None-Match：解析 entity-tag 列表；对 currentETag 执行弱比较（去掉 W/ 前缀后 opaque 字符串相同即匹配）。匹配成功返回 304；匹配失败返回 200。此时即使 If-Modified-Since 表明未修改，也不得据此返回 304，因为 ETag 优先级更高。
2. 若请求不存在 If-None-Match 但存在 If-Modified-Since：将 currentLastModified 与 If-Modified-Since 比较。若 currentLastModified <= If-Modified-Since，返回 304；若 currentLastModified > If-Modified-Since，返回 200。
3. 若两者均不存在：直接返回 200。

304 的本质是「缓存头部续期指令」：客户端保留原 body，用 304 的 Cache-Control、Expires、ETag、Last-Modified 等头部替换缓存条目的元数据。200 则替换 body 与全部相关头部。

与前端已有体系对比：
- 前端构建产物的 contenthash 属于 URL 版本化：文件内容变化导致文件名变化，浏览器可长期强缓存；HTTP ETag 属于同一 URL 下的表示版本协商，适合动态资源、HTML、API JSON、未改名静态资源。
- Last-Modified 类似文件系统 mtime，但受 HTTP-date 秒级精度、服务器时钟、容器重建、复制文件、反向代理重写影响，可靠性低于 ETag。
- ETag 类似内容摘要或版本号，但协议上只是 opaque entity-tag，不规定生成算法；强 ETag 必须能证明表示字节等价，弱 ETag W/ 只能证明语义等价，不能用于需要字节一致的场景，例如 Range 合并、子资源完整性校验。
- 浏览器自动 revalidation 类似前端 Service Worker 中 caches.match 后 fetch 验证；区别是 HTTP 条件请求由协议头部承载，跨浏览器、CDN、代理统一生效，不依赖 JS 运行时。
- 与类型系统类比：TS interface 是编译期结构约束，Java interface 是名义类型约束；ETag/Last-Modified 则是运行期资源状态约束，不参与静态类型检查，而是在网络 I/O 边界上决定「是否复用已有字节」。

### 3. 基础代码与实战验证
```text
Node.js 原生验证示例：
const http = require('http');
let version = 1;
let lastChanged = Date.now();

function makeETag() {
  return JSON.stringify('v' + version); // 生成强 ETag，运行时值为带双引号的字符串
}

function currentLastModified() {
  return new Date(lastChanged).toUTCString(); // HTTP-date，秒级精度
}

function normalizeETag(tag) {
  tag = tag.trim();
  if (tag.indexOf('W/') === 0) { return tag.slice(2); } // If-None-Match 使用弱比较，忽略 W/ 前缀
  return tag;
}

const server = http.createServer(function (req, res) {
  const inm = req.headers['if-none-match'];
  const ims = req.headers['if-modified-since'];
  const etag = makeETag();
  const lm = currentLastModified();

  res.setHeader('ETag', etag);
  res.setHeader('Last-Modified', lm);
  res.setHeader('Cache-Control', 'public, max-age=0, must-revalidate');

  if (inm) {
    const clientTags = inm.split(',');
    let matched = false;
    for (let i = 0; i < clientTags.length; i++) {
      if (normalizeETag(clientTags[i]) === normalizeETag(etag)) {
        matched = true;
        break;
      }
    }
    if (matched) {
      res.writeHead(304);
      res.end();
      return; // If-None-Match 命中：表示未变，返回 304，不发送 body
    }
    // If-None-Match 存在但不匹配：按优先级忽略 If-Modified-Since，继续返回 200
  } else if (ims) {
    if (Date.parse(lm) <= Date.parse(ims)) {
      res.writeHead(304);
      res.end();
      return; // 仅在无 ETag 条件头时使用 Last-Modified 判定
    }
  }

  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('payload v' + version);
});

server.listen(3000);

实战验证步骤：
1. 首次请求：curl -i http://localhost:3000，得到 200、ETag、Last-Modified。
2. 使用返回的 ETag 发起条件请求：curl -i -H 'If-None-Match: "v1"' http://localhost:3000，得到 304，无 body。
3. 使用返回的 Last-Modified 且不带 If-None-Match：curl -i -H 'If-Modified-Since: <上次 Last-Modified>' http://localhost:3000，得到 304。
4. 同时携带错误 ETag 与旧的 If-Modified-Since：curl -i -H 'If-None-Match: "v0"' -H 'If-Modified-Since: <旧时间>' http://localhost:3000，得到 200，证明 If-None-Match 优先。
5. 修改 version 或 lastChanged 后重复第 2 步，ETag 不再匹配，得到 200 与新验证器。
```

### 4. 常见误区与进阶思考
常见误区：
1. 把 304 当成返回了新的空 body 或缓存失效。304 的语义是本地缓存条目仍然有效，只需更新响应头部；如果客户端已经丢弃 body，例如内存缓存被清理、磁盘缓存被逐出，则不能仅凭 304 恢复内容，必须重新发起非条件请求获取 200。
2. 把 Last-Modified 当作可靠版本依据，或认为 If-None-Match 与 If-Modified-Since 是任一满足即 304。实际上秒级时间会漏掉同一秒内的修改，时钟偏移、容器重建、CDN 回源重写都会污染时间；协议上 If-None-Match 优先，存在且不匹配时应返回 200，而不是继续用时间判定为 304。

进阶思考题：
假设同一资源由 N 个无共享状态的实例提供服务，实例 A 用本地文件 inode 加 mtime 生成 ETag，实例 B 用内容 SHA-1 生成 ETag，前面有无状态负载均衡。客户端第一次命中 A 获得 ETag-A，第二次命中 B 发送 If-None-Match: ETag-A。请推演可能出现的缓存抖动、错误 304 或 200、Range 与 gzip 变体不一致问题；若要保证正确性，验证器应如何设计，例如全局版本、内容摘要、变体维度、强弱选择；以及 Last-Modified 在该架构中是否还应作为主要条件请求依据？
