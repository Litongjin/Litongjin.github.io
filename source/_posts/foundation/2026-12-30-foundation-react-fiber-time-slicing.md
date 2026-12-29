---
title: "每日基础技术总结 · 2026-12-30 · React Fiber 架构的核心思想：时间切片与可中断渲染提升用户体验"
date: 2026-12-30 07:01:30
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-30 · React Fiber 架构的核心思想：时间切片与可中断渲染提升用户体验

## 📚 今日主题

> **React Fiber 架构的核心思想：时间切片与可中断渲染提升用户体验**（操作系统基础）

### 1. 核心概念速览
**定义**：React Fiber 是 React 16 起使用的协调（reconciliation）引擎实现。它的本质是把组件树的渲染工作，从 JS 引擎的调用栈（call stack）迁移到用户态堆内存中的显式数据结构（Fiber 链表树），使渲染过程变成一个可在任意工作单元边界暂停、恢复、丢弃、重排的显式状态机。渲染不再由一个不可分割的递归函数一次完成，而由外部调度器驱动一个显式游标（workInProgress 指针）逐节点推进。

**解决的问题**：栈协调器（Stack Reconciler）用递归完成整棵树 diff，一次 render 是一个 run-to-completion 的宏任务，耗时随组件树规模线性增长。一旦超过一帧预算（16.7ms @60Hz），主线程就会被持续占用，输入事件与绘制被推迟，表现为键入延迟、动画掉帧。JS 单线程且无抢占机制（没有 OS 那样的时钟中断可强制切走），框架只能在自身代码的检查点主动让出，把长任务切成多个小任务分散到多个宏任务中执行，这就是时间切片（time slicing）。

**三大机制**：
1. 工作单元化：以 Fiber 节点为最小执行单元，child / sibling / return 三根指针把树变成可前后移动的迭代序列，遍历位置即执行状态，无需保存栈帧；
2. 可中断 workLoop + 协作式调度器（Scheduler：约 5ms 时间片 + shouldYield + MessageChannel 宏任务）；
3. 优先级模型（Lane 位掩码）与双缓冲（current / workInProgress 两棵树 + alternate 互指）：render 阶段可打断、可丢弃、可重做，commit 阶段同步原子、不可中断。

**体系位置**：这是『用户态协作式调度 + 增量计算』工程范式的典型实例，与 OS 的抢占式调度（时钟中断 + 上下文切换）、协程 / 生成器（在显式 yield 点保存续延）、数据库 MVCC 快照、图形学双缓冲同构。其内核命题是『把不可控的运行时机制替换为可控的数据结构 + 显式状态机』，可直接迁移到增量 diff、流式渲染、LLM 输出分片、大列表分片计算、Worker 中的可中断长任务等场景。掌握它，是前端工程师从『会写组件』走向『能设计执行模型与调度策略』的分界点。

### 2. 底层原理剖析
**一、为什么调用栈不可中断**
栈帧包含返回地址、局部变量、操作数栈，由引擎私有管理，用户态无法快照 / 恢复。递归 render 的全部中间状态（做到第几层、下次该返回哪里）都活在栈上，唯一的中断方式是函数返回，而一旦返回状态即丢失。因此『暂停后从原处继续』的必要条件是：把状态搬到堆 —— 显式保存『下一个要做的工作』，而不是『已经做到的调用层级』。

**二、Fiber 节点：把栈帧搬到堆**
核心字段：tag / type / key / stateNode（DOM 或类实例）、return（父）、child（首子）、sibling（兄弟）、index、pendingProps / memoizedProps、memoizedState、updateQueue、flags（旧 effectTag）、lanes / childLanes、alternate（另一棵树上的对应节点）。
child / sibling / return 三指针构成深度优先、可回归的遍历序列；workInProgress 指针充当 program counter 的替身；alternate 实现双缓冲：current 树对外可见，workInProgress 树在内存中构建，commit 时 root.current = finishedWork 原子切换，用户永远看不到半成品树。

**三、可中断 workLoop 的骨架**
function workLoopConcurrent() {
  while (workInProgress !== null && !shouldYield()) performUnitOfWork(workInProgress);
  if (workInProgress !== null) scheduleCallback(workLoopConcurrent); // 让出，下次从游标继续
}
function performUnitOfWork(unit) {
  const next = beginWork(unit);        // 递：diff 生成子 Fiber，返回 child
  if (next !== null) { workInProgress = next; return; }
  completeUnitOfWork(unit);            // 归：无子节点则开始回溯
}
function completeUnitOfWork(unit) {
  let n = unit;
  while (true) {
    completeWork(n);                   // 创建 / 更新 DOM 实例、向上冒泡 flags
    if (n.sibling !== null) { workInProgress = n.sibling; return; }
    if (n.return === null) { workInProgress = null; return; }  // 到达 root，render 结束
    n = n.return;                      // 回溯父节点，继续『归』
  }
}
整个 render 阶段没有一行代码依赖调用栈的隐式状态，因此可以在任意节点边界返回。

**四、时间切片的实现细节**
- shouldYieldToHost 用 performance.now() >= deadline 判定，deadline 在每个时间片开始时置为 now + frameYieldMs（5ms）。取 5ms 而非 16.7ms，是为了给浏览器留出处理输入、执行 rAF 回调与绘制管线的余量，并抵消连续两次调度的开销。
- 让出必须用宏任务：React 的 Scheduler 用 MessageChannel 的 port.postMessage 触发下一片，而非 setTimeout（嵌套调用有 4ms 钳制）、rIC（依赖浏览器空闲预测，回调可能长期不触发，触发频率与时间上限不可控）。
- 关键约束：微任务不能让出。规范要求微任务队列必须在当前宏任务结束前清空，而输入处理与『update the rendering』发生在宏任务之间。所以 await Promise.resolve() / queueMicrotask 只是把后续排到当前任务尾，等于没有让出 —— 这是切片必须基于宏任务的根本原因。

**五、优先级与打断**
Lane 是 31 位位掩码，每个 update 携带 lane；root.pendingLanes 记录待处理集合，getNextLanes 取最高优先级。每次 ensureRootIsScheduled 都会比较新旧优先级：若新任务更高，取消当前 workInProgress 的续跑，从 root 以新的 renderLanes 重新开始；已构建的低优先级 workInProgress 树被丢弃或部分复用（alternate 保证已完成的节点与 DOM 实例可复用）。可丢弃的前提是 render 阶段只做计算、不产生副作用；commit 阶段（beforeMutation / mutation / layout）产生真实副作用，必须同步一次跑完 —— 这就是『可中断』的边界。

**六、与已有概念的异同（同名异质辨析）**
- 递归 vs 显式遍历：Fiber 等价于把递归改写成『迭代 + 手工维护的调用栈』。Generator / async-await 同样是把栈帧搬到堆（生成器对象持有状态），但 yield 点由语言提供；React 的 yield 点是自己写在循环条件里的 shouldYield，对引擎而言只是一次普通函数返回。
- 抢占式 vs 协作式：OS 靠硬件时钟中断强制切换上下文，任务无法拒绝；React 只能在检查点让出，单次 beginWork（一个组件的 render）过长就无法被切开。时间片切的是节点之间的间隙，不是组件内部。
- React Element vs Fiber：Element 是 {type, props, key} 的不可变描述对象，零运行时状态 —— 类比 TS interface：编译期结构化类型，描述『是什么』。Fiber 是带运行态的可变执行上下文（副作用标记、优先级 lanes、双缓冲指针、DOM 引用）—— 类比 Java interface：运行期类型契约 + 分派表，描述『怎么执行、执行到哪、由谁调度』。二者同名不同质。
- 与 Vue 3 调度对比：Vue 用微任务队列做批处理（nextTick），目标是最小化重复渲染，不追求可中断；React 用宏任务让出，目标是让主线程在长渲染期间仍能响应用户输入。

### 3. 基础代码与实战验证
```text
// ---------- 1. 协作式调度器：用宏任务制造让出点 ----------
const channel = new MessageChannel();
let pendingCallback = null;
channel.port1.onmessage = () => { const cb = pendingCallback; pendingCallback = null; cb(); };
const scheduleCallback = (cb) => { pendingCallback = cb; channel.port2.postMessage(null); };

const FRAME_YIELD_MS = 5;
let deadline = 0;
const shouldYield = () => performance.now() >= deadline;

// ---------- 2. 用 child / sibling / return 三指针构造 Fiber 树 ----------
function fiber(name, children = []) {
  const node = { name, child: null, sibling: null, return: null };
  children.forEach((c, i) => {
    c.return = node;                                    // 父指针：回溯时唯一出路
    if (i === 0) node.child = c;                        // 首子指针：『递』的入口
    else children[i - 1].sibling = c;                   // 兄弟指针：同层平移
  });
  return node;
}

const root = fiber('App', [
  fiber('A', [fiber('A1'), fiber('A2'), fiber('A3')]),
  fiber('B', [fiber('B1'), fiber('B2')]),
  fiber('C', [fiber('C1')]),
]);

// ---------- 3. 工作单元：beginWork / completeWork ----------
const burn = (ms) => { const s = performance.now(); while (performance.now() - s < ms); };

function beginWork(unit) {
  burn(1.5);                                            // 模拟单组件 render 成本：它本身不可被切分
  console.log('begin   ', unit.name, performance.now().toFixed(2));
  return unit.child;                                    // 返回 child 表示『递』，返回 null 触发『归』
}
function completeWork(unit) {
  console.log('complete', unit.name, performance.now().toFixed(2));
}

// ---------- 4. workLoop：workInProgress 指针即全部执行状态 ----------
let workInProgress = root;
let yieldCount = 0;

function completeUnitOfWork(unit) {
  let n = unit;
  while (true) {
    completeWork(n);
    if (n.sibling !== null) { workInProgress = n.sibling; return; }  // 有兄弟：转向兄弟
    if (n.return === null) { workInProgress = null; return; }        // 回到 root：整棵树完成
    n = n.return;                                                    // 回溯父节点，继续『归』
  }
}
function performUnitOfWork(unit) {
  const next = beginWork(unit);
  if (next !== null) workInProgress = next;              // 递
  else completeUnitOfWork(unit);                         // 归
}
function workLoop() {
  deadline = performance.now() + FRAME_YIELD_MS;         // 每个宏任务重置时间片预算
  while (workInProgress !== null) {
    if (shouldYield()) {                                 // 检查点只存在于节点边界
      yieldCount++;
      console.log('--- yield @', performance.now().toFixed(2), '---');
      scheduleCallback(workLoop);                        // 让出：状态全在 workInProgress，无需保存栈帧
      return;
    }
    performUnitOfWork(workInProgress);
  }
  console.log('commit: 同步原子执行，不可中断；yielded', yieldCount, 'times');
}

// ---------- 5. 探针：观测让出后主线程是否真的空出来 ----------
const probe = setInterval(() => console.log('probe tick', performance.now().toFixed(2)), 1);
setTimeout(() => clearInterval(probe), 600);

workLoop();

// ---------- 验证结论（三次实验） ----------
// A. 把 shouldYield 改为 () => false 重跑：所有 begin / complete 时间戳连续，probe 与 timer 被推迟到最后 —— 复现 Stack Reconciler 的阻塞。
// B. 恢复 5ms：日志被 '--- yield ---' 切段，段间插入 probe tick —— 证明长任务被拆到多个宏任务后，浏览器获得了处理输入与绘制的窗口。
// C. 把 burn 从 1.5ms 改为 20ms：单个工作单元超过时间片，检查点无法及时触发，日志重新出现大段连续占用 —— 证明切片粒度受『单节点执行时长』限制，这是 Fiber 能力的硬边界。
```

### 4. 常见误区与进阶思考
**误区一：认为 Fiber 让 render 变成了并行或真正的抢占式渲染。**
JS 单线程，render 仍在主线程执行，总工作量不变（丢弃重做时反而更多）；时间切片只是把长任务挪到多个宏任务，在宏任务之间插入浏览器处理输入与绘制（update the rendering）的机会。且并非所有更新都走并发：离散事件（click / input）触发的车道是高优先级同步渲染，flushSync 直接同步渲染，只有 default / transition 等车道参与时间切片；legacy root（ReactDOM.render）整体不启用并发特性。把『可中断』误认为『可抢占』，会导致对卡顿来源的错误归因。

**误区二：在 render 阶段写副作用。**
由于 render 可中断、可丢弃、可重做（高优先级插队会废弃已完成的 workInProgress），render 内修改外部变量、发请求、写 ref、操作 DOM 等副作用可能执行 0 次或多次且顺序不确定。副作用必须收敛到 commit 阶段或 useEffect / useLayoutEffect。反向的误区同样常见：以为 commit 也被切片 —— commit 是同步原子执行，大量 DOM 操作仍然会阻塞主线程，Fiber 对此无能为力。

**附带纠偏：Fiber 不减少渲染总耗时，只改善可响应性。** 如果单个组件的 render 就要 50ms，时间切片切不开它；这正是需要 startTransition、useDeferredValue、虚拟列表、Worker 分流等上层手段兜底的原因。

**思考题**：为什么时间切片的让出点必须落在宏任务边界上，而不能用微任务（await Promise.resolve() / queueMicrotask / 微任务链）实现？请结合两条规范约束 —— ① 微任务队列必须在当前宏任务结束前清空；② 输入处理与『update the rendering』发生在宏任务之间的间隙 —— 论证『微任务让出等于没有让出』；并进一步分析：若把 Scheduler 换成 requestIdleCallback，会得到什么（天然的空闲时间语义）又失去什么（回调触发时机不确定、单次时间上限、页面隐藏时被节流、无法支撑多优先级车道的抢占与饥饿保护），从而说明 React 为什么必须自己实现一个基于 MessageChannel 的调度器。
