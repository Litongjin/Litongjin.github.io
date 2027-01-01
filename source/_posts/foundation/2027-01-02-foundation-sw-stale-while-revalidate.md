---
title: "每日基础技术总结 · 2027-01-02 · Service Worker 缓存策略中的 Cache Stale-While-Revalidate 实现细节"
date: 2027-01-02 07:01:20
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2027-01-02 · Service Worker 缓存策略中的 Cache Stale-While-Revalidate 实现细节

## 📚 今日主题

> **Service Worker 缓存策略中的 Cache Stale-While-Revalidate 实现细节**（操作系统基础）

### 1. 核心概念速览
Service Worker 中的 Stale-While-Revalidate（SWR）是一种应用层显式缓存策略：请求到达时先查询 CacheStorage；命中则立即返回已有 Response，同时并发执行网络请求并覆盖缓存；未命中则等待网络响应，再返回并尝试回写。其核心语义是“本次读取允许提交旧值，后台校验只影响后续读取”，不是强一致，也不是把新响应推送给已经完成的本次请求。

它用可过期的数据换取低首字节延迟、离线可用性和对源站抖动的隔离。放在计算机基础视角下，SWR 与 CPU 缓存、页缓存、分布式缓存面对的是同一组问题：缓存键、命中率、写回、失效、并发覆盖和一致性边界；区别是 SW 没有硬件或浏览器替你完成一致性，策略完全由代码负责。掌握它是理解后端缓存、CDN、React Query/SWR 数据层乃至 AI 推理结果缓存的共同基础，真正难点不在 API，而在 worker 生命周期、响应流、缓存分层和并发一致性。

### 2. 底层原理剖析
精确状态机：
1. fetch 事件仅接管符合策略的请求，通常先限制为同源 GET。
2. 同时建立两条路径：cache.match(request) 读取本地条目；fetch(request) 启动 revalidate。
3. 命中：respondWith 立即解析为 cachedResponse；revalidate 必须通过 event.waitUntil 纳入 fetch 事件生命周期。普通 pending Promise 不构成 SW 的保活保证，页面返回后 worker 仍可能被终止。
4. 未命中：没有可提交的旧值，只能等待网络路径；网络失败时不能再宣称具有离线能力。
5. 网络成功：筛选可缓存响应，调用 response.clone() 后 cache.put(request, clonedResponse)。Response.body 是单次消费流，原响应与缓存写入必须使用不同分支。
6. revalidate 完成只覆盖 CacheStorage 条目，不修改已经返回的 Response；后续 match 才可能观察到新值。

关键底层约束：
- CacheStorage 是按 origin 隔离、受存储配额和驱逐管理的 Request/Response 存储，不是带 TTL 的内存 LRU。默认匹配主要受 URL 与响应 Vary 影响；查询串、请求头、用户身份若未正确进入键空间，会直接造成串缓存。
- Cache API 不自动执行 max-age、no-store、ETag 等 HTTP 新鲜度语义。它可以保存服务器标记为 no-store 的响应，因此“允许缓存什么”必须由 SW 自己判断。
- revalidate 的 fetch 默认仍位于浏览器 HTTP 缓存之上，可能被 HTTP 新鲜缓存满足，并不等于访问源站。若要求强制协商验证或绕过 HTTP 缓存，需要显式控制 Request.cache，并区分 no-cache 与 reload。
- 多次 revalidate 可跨标签页并发，put 是覆盖写，完成顺序不等于数据版本顺序；旧请求后完成可能把新值覆盖成旧值。

与前端已有概念对比：React Query/SWR 库通常在文档内维护 JS 数据、组件订阅和更新通知；SW SWR 位于文档之下，跨页面生命周期拦截请求、持久化 Response，但没有自动 UI 订阅。与 HTTP 的 stale-while-revalidate 指令相比，后者由 HTTP 缓存实现，前者是 SW 手工实现相似状态机，不能假设二者自动协同。它也不是写回缓存：这里主要改变读路径，未命中时同步填充，命中时异步刷新。

### 3. 基础代码与实战验证
```text
sw.js（仅处理同源 GET，省略注册与安装阶段）：
const CACHE = 'swr-v1';

self.addEventListener('fetch', (event) => {
  const request = event.request;
  const url = new URL(request.url);
  if (request.method !== 'GET' || url.origin !== self.location.origin) return;

  // 同步启动 revalidate，避免先 await match 才创建后台任务。
  const revalidate = fetch(request).then(async (response) => {
    // 仅示例性缓存完整的同源成功响应；Set-Cookie、用户私有数据等还需业务过滤。
    if (response.status === 200 && response.type === 'basic') {
      try {
        const cache = await caches.open(CACHE);
        // body 只能消费一次；克隆体写入缓存，原响应保留给页面。
        await cache.put(request, response.clone());
      } catch {
        // 回写失败不应把可用的网络响应转换成失败。
      }
    }
    return response;
  });

  // 同步注册生命周期扩展；网络失败被收敛，命中分支仍能正常结束。
  event.waitUntil(revalidate.then(() => undefined, () => undefined));

  event.respondWith((async () => {
    const cache = await caches.open(CACHE);
    const cached = await cache.match(request);
    if (cached) {
      // revalidate 已并发执行；本次返回旧值，写入完成后后续请求才可能读到新值。
      return cached;
    }
    // miss 路径必须等待网络；revalidate 同时承担响应与回写。
    return revalidate;
  })());
});

验证方法：在 HTTPS 或 localhost 注册该 SW，让测试接口每次返回递增的 vN，并发送 Cache-Control: no-store 以排除 HTTP 缓存干扰。首次请求 miss，等待网络并得到 v1；第二次立即得到缓存 v1，后台写入 v2；确认写入完成后第三次得到 v2。第二次后切换 Offline，命中仍能返回，而未缓存 URL 仍失败。DevTools 的 Network 与 Application/Cache Storage 应分别用于观察网络时序和条目覆盖，不能只看页面内容。
```

### 4. 常见误区与进阶思考
误区一：把 async/await 当成 worker 保活机制。常见错误是命中后直接 return cached，把 fetch().then(cache.put) 留作“后台 Promise”，却不调用 waitUntil；这在连续本地测试中可能成功，在 worker 被回收时则随机丢失更新。同类错误是只 return response 而直接 cache.put(request, response)，导致响应流已被或将被消费，必须 clone。

误区二：把 revalidate 理解为“从源站取得最新版本并单调更新”。它默认还受 HTTP 缓存影响，CacheStorage 又不自动执行 HTTP 新鲜度规则；同时，多客户端并发 revalidate 只按 put 完成顺序覆盖，可能版本回退。SWR 保证的是快速提交一个可用副本，不保证该副本新鲜，也不保证全局写入顺序。

进阶思考题：两个标签页同时命中 v1，分别发起 revalidate；产生 v3 的请求先完成并写入，随后携带 v2 的旧请求才完成。若要求缓存版本单调且命中路径仍不得等待网络，应如何设计版本号、元数据与条件写入？Cache API 没有 compare-and-swap，仅靠 ETag、put 调用顺序或 waitUntil 能否解决，为什么？
