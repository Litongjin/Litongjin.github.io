---
title: "每日基础技术总结 · 2026-12-24 · 伸展树（Splay Tree）的 Splaying 操作对局部性的时间均摊优势"
date: 2026-12-24 07:02:21
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-24 · 伸展树（Splay Tree）的 Splaying 操作对局部性的时间均摊优势

## 📚 今日主题

> **伸展树（Splay Tree）的 Splaying 操作对局部性的时间均摊优势**（算法与数据结构）

### 1. 核心概念速览
**定义**：伸展树（Splay Tree）是一类自调整二叉搜索树（self-adjusting BST）。它不存储任何平衡元数据（无高度、无颜色、无 size 之外的辅助字段），每次 `find` / `insert` / `delete` 结束时，通过一组旋转（splay 操作）把本次访问到的节点（未命中时为最后访问节点）提升到根。

**它解决什么问题**：传统平衡树（AVL / 红黑树）维护的是与访问模式无关的全局不变量“树高 = O(log n)”，为此付出两类成本：(1) 每个节点 O(1) 的元数据与维护逻辑；(2) 即使 99% 的访问集中在 1% 的键上，仍然支付 log n 的代价。伸展树把“平衡”这一静态不变量替换为“按访问频率自适应”的动态不变量：刚被访问的节点位于根，代价被“摊销”为树形状的重构。当访问序列具有时间局部性（工作集 << 全集）或顺序局部性时，操作序列的总代价可逼近最优的静态/动态搜索树。

**机制**：`splay(x)` 自底向上沿 x 到根的路径成对旋转，分 zig（父为根）、zig-zig（x 与父同侧，先旋父再旋 x）、zig-zag（异侧，连旋 x 两次）三种情形。单次最坏 O(n)；m 次操作均摊 O(log n)（势能函数 `Φ = Σ log2 |subtree(v)|`）；更强结论包括静态最优性、工作集定理、动态 finger 定理、顺序访问定理（按序访问全部 n 个键总代价 O(n)，均摊 O(1)/次）。

**在体系中的位置**：它是“均摊分析 + 自适应数据结构”这一范式的标准载体，是 Link-Cut Tree、动态树、top tree 的基座（LCT 的每一次 access 都是一次 splay），也是势能法（potential method）最经典的教学案例。

**为什么专业工程师必须掌握**：前端日常接触的 LRU 缓存（`Map` + 双向链表）、V8 的 inline cache / hidden class、HTTP 缓存，都是“结构外的旁路缓存”；伸展树是“结构即缓存”的极端形态——用旋转替代哈希表，用均摊替代显式记账，且天然保持有序性（支持前驱/后继/范围查询）。理解它，才能判断“何时该用哈希+LRU、何时该用自适应有序结构”，也才看得懂 LCT 这类以 splay 为原语的进阶结构。

### 2. 底层原理剖析
**1. 唯一原语是旋转**
左旋/右旋是保持中序遍历不变的局部重构，只改 4 个指针，实际代价 O(1)。所有自适应性都从这一个 O(1) 操作复合而来，没有额外的 rebalance 判定分支。

**2. splay 的三情形与“成对”的必要性**
```
splay(x):
  while x.parent != null:
    p = x.parent; g = p.parent
    if g == null:                  # zig
        rotate(x)
    elif sameSide(x, p, g):        # zig-zig：x 与 p 同为左孩子或同为右孩子
        rotate(p); rotate(x)       #   必须先旋父、再旋 x（自底向上成对）
    else:                          # zig-zag：异侧
        rotate(x); rotate(x)       #   等价于 AVL 双旋
```
zig-zig 的“先父后子”不是风格问题：成对旋转使得路径上**每个**节点（而非仅 x）的深度大致减半，这是势能下降的根源。若沿路径逐级单旋到根（move-to-root），路径上大部分中间节点深度不变，势能论证失败，顺序访问代价退化为 Θ(n log n)，静态最优性与工作集定理全部丧失。

**3. 均摊分析（势能法）**
定义 `w(v) = log2(size(v))`，`Φ(T) = Σ w(v)`。一次旋转的均摊代价 = 实际 O(1) + ΔΦ。可证 `splay(x)` 的 `ΔΦ ≤ 3(w(root) − w(x)) + O(1) ≤ 3 log2 n`，故均摊 O(log n)。直觉：x 被提向根时其子树变大（w 增），但路径上祖先的子树规模同步缩小（w 减），总增量被 telescoping 抵消——**昂贵的那一次操作已经把“信用”预付进了树形里**。

**4. 局部性红利的确切来源**
- 顺序访问定理：根是刚访问的键，其后继位于根的右子树最左端，深度 1~2，几次旋转即到根，因此整轮升序扫描总代价 O(n)。
- 工作集定理：若上次访问 x 之后访问了 t 个不同元素，则本次访问 x 的均摊代价 O(log t)——t 远小于 n 时，即“热点自愈”。
- 注意粒度为**单个节点**而非“top-k 集合”，见误区部分。

**5. 与前端已有概念的对照**
- **手写 LRU（`Map` + 双向链表）**：提升 O(1) 期望时间，但需哈希桶 + 前后指针的额外空间，且条目集合无序；splay 无哈希、无额外指针，缓存语义由树形状隐式承载，但提升代价 O(log n) 均摊，且**查找会 mutate 结构**。
- **V8 inline cache / hidden class transition**：同样是对访问局部性的利用，但它是引擎侧旁路记录（结构外）；splay 是把提升写回索引本身（结构内），因此能同时服务有序范围查询。
- **AVL / 红黑树**：维护“高度/颜色”这种与访问模式无关的全局不变量，最坏 O(log n)、读操作幂等（可并发只读、可持久化）；splay 放弃最坏界与幂等性，换取零元数据 + 自适应最优性。这是典型的“最坏情况保证 vs 均摊期望收益”取舍。
- **不可变状态（Redux / React state）**：结构共享要求读操作不修改结构；splay 的查找是写操作，与 path-copying 天然冲突。

### 3. 基础代码与实战验证
```text
// ---- 最小伸展树：三个原语 rotate / splay / find ----
class Node {
  key: number;
  left: Node | null = null;
  right: Node | null = null;
  parent: Node | null = null;
  constructor(k: number) { this.key = k; }
}

let cmp = 0; // 全局比较计数器，用于量化“代价”

// 单旋转：把 x 提升一层，保持中序遍历不变，只改 4 个指针，实际代价 O(1)
function rotate(x: Node): void {
  const p = x.parent!, g = p.parent;
  if (x === p.left) {              // x 是左孩子 → 右旋
    p.left = x.right;              // x 的右子树改挂到 p 左侧，中序序列不变
    if (x.right) x.right.parent = p;
    x.right = p;
  } else {                         // x 是右孩子 → 左旋
    p.right = x.left;
    if (x.left) x.left.parent = p;
    x.left = p;
  }
  p.parent = x;                    // p 下沉为 x 的孩子
  x.parent = g;                    // x 顶替 p 原位置
  if (g) { if (g.left === p) g.left = x; else g.right = x; }
}

// splay：自底向上把 x 旋到根；三情形的旋转组合是均摊界成立的关键
function splay(x: Node): Node {
  while (x.parent) {
    const p = x.parent, g = p.parent;
    if (!g) rotate(x);                                   // zig
    else if ((p.left === x) === (g.left === p)) {        // zig-zig：同侧
      rotate(p); rotate(x);                              // 必须先旋父再旋 x（成对减半深度）
    } else {                                             // zig-zag：异侧
      rotate(x); rotate(x);                              // 连旋两次，等价 AVL 双旋
    }
  }
  return x;
}

class SplayTree {
  root: Node | null = null;

  find(k: number): Node | null {
    let cur = this.root, last: Node | null = null;
    while (cur) {
      cmp++;                                             // 每次键比较计为 1 单位代价
      if (k === cur.key) { this.root = splay(cur); return cur; }
      last = cur;
      cur = k < cur.key ? cur.left : cur.right;
    }
    if (last) this.root = splay(last);                   // 未命中时提升“最后访问节点”：局部性的来源
    return null;
  }

  insert(k: number): void {
    if (!this.root) { this.root = new Node(k); return; }
    let cur = this.root;
    for (;;) {
      cmp++;
      if (k < cur.key) {
        if (cur.left) cur = cur.left;
        else { const n = new Node(k); n.parent = cur; cur.left = n; this.root = splay(n); return; }
      } else {
        if (cur.right) cur = cur.right;
        else { const n = new Node(k); n.parent = cur; cur.right = n; this.root = splay(n); return; }
      }
    }
  }
}

// ---- 验证顺序访问定理：升序插入 + 升序访问 ----
type P = { key: number; left: P | null; right: P | null };
function buildPlainBST(n: number): P | null {
  let root: P | null = null;
  for (let i = 1; i <= n; i++) {
    const node: P = { key: i, left: null, right: null };
    if (!root) { root = node; continue; }
    let c: P = root;
    while (true) {
      if (i < c.key) { if (c.left) c = c.left; else { c.left = node; break; } }
      else { if (c.right) c = c.right; else { c.right = node; break; } }
    }
  }
  return root;
}

const N = 1000;

// 对照组：普通 BST 在升序插入后退化为右链，逐个查找 1..N 的代价 = N(N+1)/2
cmp = 0;
const plain = buildPlainBST(N);
for (let i = 1; i <= N; i++) {
  let c: any = plain;
  while (c) { cmp++; if (i === c.key) break; c = i < c.key ? c.left : c.right; }
}
const plainCmp = cmp;                 // ≈ 500500，Θ(N^2)

// 实验组：同样的插入/访问序列，splay 树总代价应为 O(N)
cmp = 0;
const st = new SplayTree();
for (let i = 1; i <= N; i++) st.insert(i);
for (let i = 1; i <= N; i++) st.find(i);
const splayCmp = cmp;                 // 数倍 N 量级，Θ(N)

console.log({ plainCmp, splayCmp });  // 量级差异即“均摊 O(1)/次的顺序访问定理”的直接证据
```

### 4. 常见误区与进阶思考
**误区 1：把均摊 O(log n) 当成单次最坏界。** splay 的单次操作最坏是 O(n)（访问最深节点）。均摊界只对操作序列成立，且依赖势能函数初值——它保证“总账”，不保证“每一笔”。因此：对延迟敏感的路径（16ms 帧预算、实时音视频、内存分配器）、需要结构持久化/不可变（Redux、React state、path-copying）、需要并发只读的场景，splay 都不合适，因为它的 `find` 是写操作，节点引用会因旋转而失效（不能当稳定句柄/迭代器游标使用）。

**误区 2：认为 zig-zig 可以用两次单旋简化，或直接用“逐级单旋到根”实现。** 这会让路径上中间节点的深度保持不变，势能论证失效；顺序访问代价从 Θ(n) 退化为 Θ(n log n)，静态最优性与工作集定理均不成立。另外也别把 splay 等同于 LRU：splay 只把**被访问的单个节点**提到根，最近访问的 k 个元素可能散落在树中，并不形成精确的“top-k 集合”；当 k 个热点随机轮转时，其性能可能不如哈希表 + 显式 LRU 链表（后者提升是 O(1) 且集合精确）。

**思考题**：Sleator 与 Tarjan 已证明 splay 树具有**静态最优性**——对任意访问序列，其代价是任意固定最优静态 BST 代价的常数倍（势能函数中用访问概率 p 加权 `w(v)=log2(S(v)/p(v))` 即可完成证明）。但同一篇论文提出的**动态最优性猜想**（Dynamic Optimality Conjecture）至今未解决：splay 树是否为 O(1)-competitive 于任意动态最优的离线算法（允许每次访问后按最优策略重构树）？请回答两点：(a) 静态最优性证明中，势能函数如何利用“整段序列的访问频率是固定可预知的”这一前提；(b) 为什么这一技巧无法直接推广到在线竞争比分析——即“未来访问分布未知、且对手可自适应地构造访问序列”时，势能函数会遇到什么障碍。
