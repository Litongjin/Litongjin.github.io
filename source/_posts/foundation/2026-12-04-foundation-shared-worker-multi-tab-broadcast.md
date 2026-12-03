---
title: "每日基础技术总结 · 2026-12-04 · Web Workers SharedWorker：多标签页间共享逻辑与广播消息通信"
date: 2026-12-04 07:02:33
categories: [技术分享]
tags: ["技术分享", "前端底层与计算机基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-04 · Web Workers SharedWorker：多标签页间共享逻辑与广播消息通信

## 📚 今日主题

> **Web Workers SharedWorker：多标签页间共享逻辑与广播消息通信**（前端底层与计算机基础）

### 1. 核心概念速览
SharedWorker 是 Web Worker 规范中允许同源多个 browsing context 共享同一个 worker 实例的后台执行环境。本质：浏览器为同一 origin 下所有调用 new SharedWorker(scriptURL, name) 的页面维护一个独立线程与独立全局对象，并为每个客户端建立一对 MessagePort；页面持有 worker.port，worker 在 onconnect 中拿到 event.ports[0]，双方通过 postMessage/onmessage 双向通信。它解决的问题：多个标签页、窗口或 iframe 需要共享一份计算状态、连接管理、请求去重、实时协同广播，而不想把权威状态放在某个页面主线程，也不想依赖 localStorage 事件做粗粒度轮询。机制：结构化克隆的消息队列 + 事件循环 task 投递 + 引用计数生命周期。位置：属于浏览器操作系统级 IPC 与并发原语，位于 JS 引擎线程模型、网络层和本地存储层之间；在 AI 工程场景中可用于多标签共享推理任务队列、WebSocket 单连接复用、向量索引缓存协调、长任务进度广播。专业工程师必须掌握它，因为它直接暴露同源边界、线程边界、序列化边界、事件循环调度和资源生命周期，是理解前端并发、状态一致性与服务化复用的底层样本。

### 2. 底层原理剖析
底层运行链路可拆解为六步：
1. 页面执行 new SharedWorker(url, name)。浏览器以 origin + name 作为实例复用键；若已有存活 SharedWorker，则复用，否则创建新的 worker global scope 并加载脚本。
2. 每次连接都会创建一个内部 MessageChannel。浏览器生成一对端口：页面端暴露为 worker.port，worker 端通过 connect 事件传入 event.ports[0]。这对端口是双向消息通道，不是共享对象引用。
3. 端口默认处于未启动状态。无论页面端还是 worker 端，都必须调用 port.start()，底层才会把该端口加入事件循环的消息派发队列；未 start 时 postMessage 可入队但 message 事件不派发，容易表现为丢消息。
4. postMessage(value) 触发结构化克隆算法。value 被序列化为内部消息体，目标线程的事件循环在合适时机取出并执行 message 回调。接收方得到的是值副本；Transferable 可转移 ArrayBuffer 等所有权，SharedArrayBuffer 才提供真共享内存，但需要 COOP/COEP 等额外条件。
5. SharedWorker 自身是单线程事件循环。所有页面的端口消息最终进入同一个 worker 线程串行处理，因此纯内存状态更新天然避免数据竞争；但同一端口保序，跨端口只保证被同一事件循环消费，不自动提供业务级全局因果序，需要 seq/version/requestId 补齐。
6. 生命周期由端口引用决定。页面卸载、显式 port.close() 或端口错误会减少连接数；当没有活跃端口且无其他保活因素时，浏览器可终止 SharedWorker。不同实现对终止时机有差异，工程上必须把 SharedWorker 视为可重启的远程服务，而不是永久进程。

与相邻机制对比：
- 普通 Worker：生命周期绑定创建它的 document 或 worker，只服务一个浏览上下文；SharedWorker 服务同源多个浏览上下文。
- BroadcastChannel：无中心订阅广播，所有同源监听对象收到消息，适合简单 pub/sub；SharedWorker 是有状态星型拓扑，适合连接注册、权限校验、合并请求、限流与中心状态机。
- localStorage storage 事件：只在其他 document 触发，粒度粗、无双向端口、无连接语义；SharedWorker 是显式 IPC 通道。
- Java 接口与 TypeScript 接口：Java 接口约束同一 JVM 堆内对象行为，可传递引用；TypeScript 接口在编译期擦除，只存在结构类型。SharedWorker 的 port 契约在形式上类似接口，包含 postMessage、onmessage、start、close，但运行时是跨线程宿主代理，不共享对象图，只传递可序列化消息。

### 3. 基础代码与实战验证
```text
// shared-worker.js
const clients = new Set();

self.onconnect = (event) => {
  // event.ports[0] 是浏览器为本次连接创建的 MessagePort 的 worker 端；页面端对应 worker.port
  const port = event.ports[0];
  clients.add(port);

  port.onmessage = (msgEvent) => {
    const payload = msgEvent.data; // 这里是结构化克隆后的副本，不是页面主线程对象引用
    if (payload.type === 'broadcast') {
      // 向除发送者外的所有已连接端口投递消息；每个 postMessage 会进入对应页面事件循环
      for (const client of clients) {
        if (client !== port) {
          client.postMessage(payload.message);
        }
      }
    }
  };

  port.onclose = () => {
    // 页面关闭或显式 close 后释放引用，避免向死端口广播
    clients.delete(port);
  };

  port.start(); // 必须启动端口；未 start 时底层消息队列不会派发 message 事件
};

// page.js（可在两个同源标签页运行）
const worker = new SharedWorker('/shared-worker.js', 'demo-room'); // name 参与实例复用判定：origin + name 相同则复用同一 worker
worker.port.start(); // 页面端同样需要启动端口

worker.port.onmessage = (event) => {
  console.log('received:', event.data);
};

worker.port.postMessage({
  type: 'broadcast',
  message: {
    from: location.href,
    ts: Date.now()
  }
});

// 验证：打开两个同源标签页，任一页面 postMessage 后，另一个页面 onmessage 收到；当前示例中心不回送发送者，因此自己不会收到自己的广播。
```

### 4. 常见误区与进阶思考
常见误区：
1. 把 SharedWorker 当作共享内存。默认 postMessage 走结构化克隆，页面与 worker 拿到的是值副本；函数、DOM 节点、窗口对象等不可克隆对象会抛 DataCloneError。Transferable 只能转移特定资源所有权，SharedArrayBuffer 才提供真共享内存，但需要跨源隔离等前置条件。SharedWorker 共享的是计算实例与端口拓扑，不是 JS 对象堆。
2. 忽略 MessagePort 的启动、关闭与引用清理。port.start() 未调用会导致消息不派发；页面卸载或 port.close() 后仍向端口 postMessage 会静默失败或抛错；clients Set 不清理会形成死连接，造成广播无效、错误处理和内存泄漏。工程上要把端口视为可失效连接，并在 onclose、onerror 或心跳超时后移除。

进阶思考题：
如果多个标签页通过同一个 SharedWorker 写入一份共享状态，是否还需要锁？请从事件循环、消息队列、异步 I/O 三个层面回答。判定要点：SharedWorker 单线程串行消费端口消息，纯内存状态更新无需互斥锁；但一旦状态落盘到 IndexedDB、发起 fetch、调用另一个 Worker 或等待定时器回调，就跨越了同步事件循环边界，必须用序号、版本号、请求 ID、乐观并发控制或显式队列保证因果一致性。
