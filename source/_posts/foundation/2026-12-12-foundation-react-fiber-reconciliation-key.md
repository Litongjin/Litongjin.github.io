---
title: "每日基础技术总结 · 2026-12-12 · React Fiber 架构中的协调算法（Reconciliation）与 Key 属性对 Diff 性能的影响"
date: 2026-12-12 08:00:00
categories: [技术分享]
tags: ["技术分享", "架构与设计"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-12 · React Fiber 架构中的协调算法（Reconciliation）与 Key 属性对 Diff 性能的影响

## 📚 今日主题

> **React Fiber 架构中的协调算法（Reconciliation）与 Key 属性对 Diff 性能的影响**（架构与设计）

### 1. 核心概念速览
## 1. 核心概念速览

React Fiber 中的 Reconciliation 是增量协调算法：以上一轮提交的 Fiber 树为 current，以本轮组件函数或类执行产生的 Element 描述为 workInProgress 输入，通过可中断的 beginWork 与 completeWork 遍历，建立新旧节点映射，复用可匹配节点，删除失效节点，并为新增或移动节点打上 Placement、Update、Deletion 等 effect flag。Commit 阶段再依据 flag 批量操作真实 DOM 或执行生命周期与 Hook effect。

它的本质是把声明式 UI 转换为带身份、类型、依赖和副作用标记的状态机迁移，而不是简单的两棵树递归比较。Fiber 让渲染单元从整棵树下降为单个节点，从而支持时间切片、优先级抢占、并发渲染和错误恢复。

Key 属性只作用于同一父节点下的 children 协调。它提供兄弟节点的稳定身份，使 React 能按身份而非位置匹配旧 Fiber。稳定 Key 降低错误复用、状态错位和多余 DOM 操作；随机 Key 等价于强制销毁重建；缺失 Key 在动态列表中会把位置当身份，造成语义错误。

在计算机体系里，它属于增量计算与依赖追踪：类似编译器 IR 重写中的符号表、数据库增量物化视图的主键 upsert、AI 计算图中按 tensor identity 做算子复用与自动微分缓存。专业工程师必须掌握它，因为列表性能、输入焦点丢失、动画状态错乱、并发渲染撕裂等问题都源于身份模型与副作用调度机制。

### 2. 底层原理剖析
## 2. 底层原理剖析

Fiber 节点是链表化工作单元，核心字段包括 tag、type、key、stateNode、child、sibling、index、alternate、flags、dependencies。current 树代表已提交状态，workInProgress 树代表本轮待提交状态。协调不是直接修改 current，而是克隆或复用生成 WIP 节点，最后 commit 后交换指针。

子节点协调的关键路径：
1. 归一化 children：单个 child、数组、Iterable 都转为可迭代目标序列。
2. 头尾快速匹配：先比较 oldFirstChild 与 newChildren 首项，以及 oldLastChild 与 newChildren 末项，若 key 与 type 相同则直接复用，避免建立 Map。
3. 通用身份匹配：对剩余旧兄弟节点建立 Map，键为 key；无 key 时退化为 index。键值指向旧 Fiber。
4. 遍历新 children：按身份查找旧候选。若找到且 type 相同，则复用旧 Fiber 的 stateNode、Hook 链、DOM 引用，并更新 props；若未找到或 type 不同，则创建新 Fiber 并标记 Placement。
5. 移动判定：维护 lastPlacedIndex。复用的旧节点若原始 index 小于 lastPlacedIndex，说明相对顺序倒退，需要 DOM 移动；否则更新 lastPlacedIndex。该机制使尾部追加通常零移动，头部插入或逆序会触发移动。
6. 清理旧节点：Map 中未被消费项标记 Deletion。

精确伪代码：

function reconcileChildren(oldFirstChild, newChildren):
  old = oldFirstChild
  lastPlacedIndex = -1
  effects = []

  // 头尾快速路径省略，以下为通用路径
  oldMap = Map()
  while old != null:
    id = old.key != null ? old.key : String(old.index)
    oldMap.set(id, old)
    old = old.sibling

  for newIndex from 0 to newChildren.length - 1:
    child = newChildren[newIndex]
    id = child.key != null ? child.key : String(newIndex)
    matched = oldMap.get(id)

    if matched != null and matched.type == child.type:
      // 身份与类型同时命中，才允许复用 Hook 状态和 DOM 节点
      wip = cloneOrReuse(matched, child)
      oldMap.delete(id)

      if matched.index < lastPlacedIndex:
        effects.push(Placement wip) // 需要 insertBefore
      else:
        lastPlacedIndex = matched.index
    else:
      wip = createFiber(child)
      effects.push(Placement wip)

    appendWipChild(wip)

  for remainingOld in oldMap.values():
    effects.push(Deletion remainingOld)

  return effects

Key 的底层语义是 nominal identity，而不是 structural equality。两个 Element 即使 type 相同、props 完全相同，只要 key 不同，React 就视为不同实例，会销毁旧 stateNode 并创建新实例。反之，key 相同但 props 变化，React 复用实例并触发 update。这类似于 Java 接口的名义类型与 TypeScript 接口的结构类型差异：Java 关心你声明成为谁，TS 关心你长得像谁；Fiber 复用关心你是谁，即 key 加 type，不关心你当前 props 是否与其他节点结构相同。

复杂度与性能：稳定 Key 使匹配接近 O(n) 哈希查找，减少组件挂载卸载、Hook 链重建、DOM 创建与垃圾回收压力。随机 Key 每轮都 create 与 delete，复杂度仍 O(n)，但常数项和内存 churn 极高。无 Key 在静态顺序下可 O(n) 复用，但动态插入、删除、排序时把 index 当身份，导致状态错绑；若类型不同还会触发大量替换。重复 Key 会覆盖 Map 项，使部分旧节点无法被正确匹配，产生未定义行为与多余删除创建。

### 3. 基础代码与实战验证
```text
## 3. 基础代码与实战验证

以下纯 JavaScript 模型抽取 React 子节点协调的身份匹配与移动判定，不依赖 React。它可验证：稳定 Key 让插入头部只产生一次创建；无 Key 把位置当身份，会产生状态错绑；不稳定 Key 会制造全量销毁重建。

function makeNode(key, value) {
  return { key: String(key), type: 'Item', value: value };
}

function reconcile(oldNodes, newNodes, mode) {
  const stats = { reuse: 0, create: 0, remove: 0, move: 0, mismatch: 0 };
  const oldMap = new Map();

  // 旧 Fiber 列表先建立身份索引：mode=key 使用稳定业务 ID，mode=index 模拟缺失 Key
  oldNodes.forEach(function (node, index) {
    const id = mode === 'key' ? node.key : 'idx:' + index;
    oldMap.set(id, { node: node, originalIndex: index });
  });

  let lastPlacedIndex = -1;
  const consumed = new Set();

  newNodes.forEach(function (target, newIndex) {
    // React 复用条件不是 props 相等，而是身份与组件类型一致
    const id = mode === 'key' ? target.key : 'idx:' + newIndex;
    const matched = oldMap.get(id);

    if (matched && matched.node.type === target.type) {
      // 命中后复用 stateNode、Hook 链表和 DOM 引用，只提交 props 更新
      stats.reuse += 1;
      consumed.add(id);

      // originalIndex 小于 lastPlacedIndex 表示相对顺序回退，需要真实 DOM 移动
      if (matched.originalIndex < lastPlacedIndex) {
        stats.move += 1;
      } else {
        lastPlacedIndex = matched.originalIndex;
      }

      // 无 Key 时索引匹配会把旧组件状态绑定到新数据项，这是列表 bug 根因
      if (mode === 'index' && matched.node.value !== target.value) {
        stats.mismatch += 1;
      }
    } else {
      // 未命中或类型不同：创建新 Fiber，并加入 Placement 副作用
      stats.create += 1;
    }
  });

  // 未被消费的旧身份进入 Deletion 队列，对应卸载组件、清理 Effect、移除 DOM
  oldMap.forEach(function (value, id) {
    if (!consumed.has(id)) {
      stats.remove += 1;
    }
  });

  return stats;
}

const oldList = [makeNode(1, 'A'), makeNode(2, 'B')];
const insertHead = [makeNode(3, 'X'), makeNode(1, 'A'), makeNode(2, 'B')];
const reverse = [makeNode(2, 'B'), makeNode(1, 'A')];
const unstableKey = [makeNode('render-2-a', 'A'), makeNode('render-2-b', 'B')];

console.log('稳定 Key 插入头部:', reconcile(oldList, insertHead, 'key'));
console.log('缺失 Key 插入头部:', reconcile(oldList, insertHead, 'index'));
console.log('稳定 Key 反转列表:', reconcile(oldList, reverse, 'key'));
console.log('不稳定 Key 更新列表:', reconcile(oldList, unstableKey, 'key'));

// 预期机制：稳定 Key 插入头部为 create=1,reuse=2,move=0；缺失 Key 会出现 mismatch；不稳定 Key 会 create=2,remove=2。
// 该模型省略 React 的头尾快速路径、Lanes 优先级、Effect List 和真实 DOM API，但保留了 Key 决定协调结果的核心机制。
```

### 4. 常见误区与进阶思考
## 4. 常见误区与进阶思考

误区一：把 Key 当成性能开关。Key 的首要职责是正确标识兄弟节点身份，性能只是正确身份带来的副产品。使用随机数或数组下标作为动态列表 Key，可能让 React 少做 DOM 移动，却造成组件状态、焦点、动画、请求副作用绑定到错误数据项；这种错误比多几次 insertBefore 更严重。

误区二：认为 Key 全局唯一或等价于 DOM id。React Key 只在同一父节点的 children 范围内有效，不同层级可以重复；它不会被渲染到 DOM，也不参与 CSS 选择器查询。把它当作全局唯一 ID 会导致设计耦合，而在同一层遗漏唯一性又会造成 Map 覆盖和节点丢失。

进阶思考题：如果一个列表项组件内部持有 useState、useEffect 订阅和 DOM ref，父组件在不改变 type 的情况下把 items 从 [A,B,C] 重排为 [C,A,B]。请从 Fiber 的 current 与 WIP 指针、key 身份表、lastPlacedIndex、Hook 链表复用、commit 阶段 insertBefore 五个层面解释：稳定 Key 与缺失 Key 分别会产生怎样的副作用队列？为什么缺失 Key 即使 DOM 文本看起来正确，仍可能导致 useEffect 清理函数作用于错误实例？
