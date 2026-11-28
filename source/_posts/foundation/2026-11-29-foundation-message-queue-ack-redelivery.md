---
title: "每日基础技术总结 · 2026-11-29 · 消息队列ACK机制丢失与未确认消息的重新投递逻辑"
date: 2026-11-29 07:01:22
categories: [技术分享]
tags: ["技术分享", "后端基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-11-29 · 消息队列ACK机制丢失与未确认消息的重新投递逻辑

## 📚 今日主题

> **消息队列ACK机制丢失与未确认消息的重新投递逻辑**（后端基础）

### 1. 核心概念速览
ACK 是消息代理与消费者之间的协议级确认控制帧，用于显式告知 broker：某条消息的消费结果已被消费方报告，消息可以从活跃投递状态迁移到终态。它的本质不是业务成功证明，而是分布式投递状态机的状态转移信号。broker 将消息投递出去后，消息进入未确认租约状态；收到 ACK 后删除消息或提交消费位点，收到 NACK、ACK 丢失或租约超时则重新投递。它解决的是跨进程异步处理中的状态不一致问题：broker 无法仅凭本地发送动作判断远端消费者是否完成业务副作用，只能依靠显式确认、租约超时、重投递和死信机制构造 at-least-once 语义。它位于分布式系统可靠性层，与 TCP ACK、数据库事务提交、租约机制同构；后端事件驱动架构、任务队列、AI 异步推理管线都必须依赖它保证任务不静默丢失。专业工程师必须掌握它，因为它直接决定幂等设计、顺序性、故障恢复、重复消费边界和系统一致性。

### 2. 底层原理剖析
投递状态机：READY -> UNACKED -> ACKED / REQUEUED / DLQ。
1. enqueue：broker 持久化消息，初始状态为 READY。
2. deliver：broker 选择 READY 消息，递增 deliveryCount，写入 lease 或 visibility timeout，将消息转入 UNACKED，再发送给消费者。此时消息未删除，只是所有权暂时租给消费者。
3. ACK：消费者在业务副作用可靠持久化后发送 ACK。broker 收到 ACK，并将删除消息或提交消费位点这一状态持久化后，消息才进入终态。ACK 只是状态迁移信号，不是业务成功本身。
4. ACK 丢失：消费者可能已发送 ACK，但网络丢弃；或 broker 收到 ACK 但未持久化就崩溃。恢复后该消息仍处于未确认或可重投状态，租约到期会触发重新投递。
5. 超时未确认：消费者崩溃、假死、处理超过可见性时间、网络分区，导致 broker 未收到 ACK 或 NACK。租约扫描器会将消息重新置为 READY，可能投递给同一个或另一个消费者。
6. NACK / Reject：消费者显式报告失败，broker 可按策略重入队、延迟重投或转入死信队列。
不同系统的实现形式不同：传统队列可能删除消息，Kafka 类日志系统可能提交 offset，云队列可能修改可见性超时，但本质都是持久化消费进度并控制消息可见性。
与前端已有模型对比：浏览器事件循环的任务队列没有跨进程 ACK，回调返回即任务完成；Promise resolve 也是同进程状态机迁移，不存在确认丢失。MQ ACK 更像 TCP ACK 加租约：确认必须经过网络，并被 broker 持久化，才会改变消息可见性。TS interface 是编译期结构契约，运行时无实体；MQ ACK 是运行时协议事实，直接决定消息是否会被再次投递。

### 3. 基础代码与实战验证
```text
const ready = [];
const unacked = new Map();
const processed = new Set();
const VISIBILITY_TIMEOUT_MS = 3000;

async function writeBusinessEffect(msg) {
  // 模拟持久化业务副作用；真实系统中通常在这里提交数据库事务或写入幂等表
}

function enqueue(msg) {
  ready.push({ ...msg, deliveryCount: 0 }); // broker 将消息持久化为 READY 状态
}

function deliver(consume) {
  const msg = ready.shift();
  if (!msg) return;
  msg.deliveryCount += 1; // broker 在转移所有权前记录一次投递尝试
  unacked.set(msg.id, { msg, lease: Date.now() + VISIBILITY_TIMEOUT_MS }); // UNACKED：消息可见性被租约暂时移除，但尚未终态
  consume(msg); // 本地回调返回不等于 ACK，ACK 必须是显式协议动作
}

function ack(id) {
  unacked.delete(id); // broker 收到并持久化 ACK 后，消息进入终态；若该调用丢失，租约会触发重投
}

function nack(id, requeue = true) {
  const entry = unacked.get(id);
  if (!entry) return;
  unacked.delete(id);
  if (requeue) ready.push(entry.msg); // 显式失败确认，可控制是否重新进入 READY 队列
}

setInterval(() => {
  const now = Date.now();
  for (const [id, entry] of unacked) {
    if (entry.lease <= now) {
      unacked.delete(id); // 租约到期说明 ACK / NACK 丢失、消费者崩溃或处理超时
      ready.push(entry.msg); // broker 重新获得消息所有权并重新投递；可能重复执行业务逻辑
    }
  }
}, 1000);

async function consume(msg) {
  if (processed.has(msg.id)) {
    ack(msg.id); // ACK 丢失或超时重投导致的重复消息，通过消息 ID 幂等去重
    return;
  }
  await writeBusinessEffect(msg); // 业务副作用必须先持久化，再发送 ACK
  processed.add(msg.id); // 最好将消息处理标记与业务写入放入同一事务，保证重投可识别
  ack(msg.id); // 即使这里丢失，重投仍会发生，但幂等设计可避免重复副作用
}
```

### 4. 常见误区与进阶思考
1. 把 ACK 等同于业务 exactly-once。ACK 只表示消费者告诉 broker 可以完成该条投递；它可能在网络中丢失，也可能在 broker 持久化前崩溃。若业务副作用已提交而 ACK 未到达，重投必然发生。正确边界是：先保证业务处理幂等，或把消息处理标记与业务写入放入同一本地事务，再发送 ACK。
2. 把超时重投简单理解为消费失败。租约超时可能来自处理慢、GC、网络分区、消费者假死或下游依赖阻塞；盲目立即重投会造成重复风暴、顺序破坏和毒消息阻塞。必须区分 NACK 与 lease timeout，设置最大投递次数、指数退避、延迟重投和死信队列。思考题：消费者已将订单写入数据库，但 ACK 因网络丢失，如何在不使用分布式事务的前提下避免重复扣款？核心答案方向是消息唯一 ID 加消费幂等表或唯一约束，并与订单写入同事务提交，使重投变成可识别的重复确认，而不是重复执行业务副作用。
