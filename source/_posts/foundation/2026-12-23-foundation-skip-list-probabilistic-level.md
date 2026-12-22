---
title: "每日基础技术总结 · 2026-12-23 · 跳表（Skip List）的概率平衡特性与节点层级生成逻辑"
date: 2026-12-23 07:02:39
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-23 · 跳表（Skip List）的概率平衡特性与节点层级生成逻辑

## 📚 今日主题

> **跳表（Skip List）的概率平衡特性与节点层级生成逻辑**（算法与数据结构）

### 1. 核心概念速览
跳表（Skip List）是一种用随机化取代确定性再平衡的有序链表索引结构。第 0 层维护全量有序单链表，其上叠加若干稀疏索引层 L₁…L_k，满足两条不变量：(1) 集合包含关系 L_{i+1} ⊆ L_i；(2) 任意节点若存在于第 i 层，则必存在于 0…i-1 所有层，且各层的 next 指针构成同一条有序序列的子序列。查找从最高层的哨兵 head 出发，同层右移直到 next.key ≥ target，无法右移则下降一层，直至第 0 层。期望查找时间 O(log n)，期望指针总数 n/(1-p)（p=1/2 时为 2n）。

它解决的问题：有序链表插入/删除是 O(1) 局部操作、天然有序可范围遍历，但查找是 O(n)。平衡树（AVL/红黑树）把查找压到 O(log n)，代价是结构性变更（structural mutation）：旋转/分裂-合并要回改多个节点，写放大；并发下必须锁住被改动的子树，几乎不可能无锁；实现代码量高。跳表把『再平衡』的成本提前到节点创建时的一次 O(1) 抛硬币，此后节点高度（shape）永久固化，插入只需改写 O(log n) 条 next 指针，且这些指针分属不同节点的独立数组槽位——这一性质使其可用 CAS 单点原子写实现无锁插入，这正是 ConcurrentSkipListMap、LevelDB/RocksDB MemTable、Redis zset 底层选择它的根本原因。

在整个体系中的位置：它是『有序 + 范围查询 + 高并发写 + 内存态』象限的主力索引结构，与哈希表（O(1) 点查、无序、rehash 停顿）、红黑树（最坏 O(log n) 保证、旋转、需锁）、B+ 树（页对齐扇出、磁盘友好、分裂写放大）构成索引选型矩阵。它同时是『以随机化换取结构简单性』这一范式的代表实例，与全域哈希、随机化快排、Treap、布隆过滤器同源。对前端出身的工程师，它是理解 Redis zset 的双结构（dict + skiplist）、LSM-Tree 写路径（WAL→MemTable→SSTable）、倒排索引加速（Lucene 的 skip pointer）的前置知识。

### 2. 底层原理剖析
一、不变量与查找正确性
设第 i 层为有序链表 L_i，head 哨兵高度恒为 maxLevel（避免所有判空分支）。查找时若在 L_i 无法右移，说明 target ∈ (x.key, x.next[i].key)，而该区间在 L_{i-1} 中由更密的节点集合切分，仍是同一有序全集的前缀关系，因此下降不会漏检。这是『子集性 + 逐层有序』两条不变量共同保证的，与层级如何生成无关——层级生成本身不影响正确性，只影响复杂度。

二、层级生成：几何分布是全部来源
RANDOM_LEVEL():
    h ← 1
    while h < maxLevel and random() < p:
        h ← h + 1
    return h
P(height ≥ k) = p^(k-1)，即 height ~ 1 + Geometric(1-p)。三个关键性质：(1) 与 key 值无关；(2) 与插入顺序无关；(3) 与已插入节点数无关。因此复杂度不依赖数据分布，有序/逆序/对抗性输入都不会像朴素 BST 那样退化成链。这是跳表与『有序插入即崩』的二叉搜索树的本质分界。

三、期望代价（Pugh 的经典估计）
反向上溯等价视图：从目标节点出发，以概率 p 上升一层、以概率 1-p 左移一个节点，构成一次带偏随机游走；走完 n 个节点水平距离的期望步数给出查找比较次数 ≈ log_{1/p} n / p + 1/(1-p)。空间期望：E[Σ height] = n·Σ_{k≥1} p^(k-1) = n/(1-p)。代入数值可得有意思的结论：p=1/2 时时间 ≈ 2log₂n、指针 2n；p=1/4 时 4log₄n = 2log₂n，时间同阶而指针降到 4n/3 —— 这就是 Redis 取 p=1/4、maxLevel=32 的依据。maxLevel 的合理下界为 log_{1/p}(n_max)，否则最高层近乎只有哨兵，索引退化为低层线性扫描。

四、与前端已有概念的差异
(1) JS 的 Array 索引是『位置 → 值』的算术映射（O(1)、稠密、无序语义），跳表的层是独立的稀疏索引结构，与数据分离维护，等价于数据库的二级索引 vs 聚簇索引之别。(2) TypeScript 的 Map 迭代序是插入序，不是 key 有序；JS 语言层没有有序映射容器，需要有序遍历只能排序数组或自行实现，跳表正是该空缺的标准填法。(3) React Fiber 也用 next/child/sibling 指针链接，但没有任何跳过层，遍历恒为 O(n)；跳表的分层指针本质上是为『跳过』付费。(4) 并发语义差异极大：JS 单线程无需考虑，而跳表的节点 shape 不可变使其在读多写多场景可用 CAS 无锁写，这点红黑树的旋转做不到。

五、与平衡树的对照
红黑树：最坏 O(log n) 上界、旋转、写放大、并发需锁、缓存局部性中等。B+ 树：页对齐、扇出大、磁盘最优、分裂合并写放大。跳表：概率 O(log n)（w.h.p.）、零旋转、写路径只碰 O(log n) 条指针、范围查询可直接沿第 0 层顺扫也可借上层跳跃、节点平均高度小、指针追逐导致缓存不友好。选型结论：内存态 + 并发写 + 范围查询选跳表；磁盘态 + 点查/扫描选 B+ 树；纯点查选哈希。

### 3. 基础代码与实战验证
```text
// 极简跳表：仅依赖语言内建能力，用于验证层级分布与查找路径
class SkipList {
  constructor(p = 0.5, maxLevel = 16) {
    this.p = p;
    this.maxLevel = maxLevel;
    // 哨兵高度恒为 maxLevel：查找/插入循环中永不判空 head.next，省掉分支
    this.head = { key: -Infinity, next: new Array(maxLevel).fill(null) };
    this.level = 1; // 当前已启用的最高层数（1-based），初始只有第 0 层
  }

  // 概率平衡的全部来源：独立同分布伯努利序列，P(h>=k)=p^(k-1)
  // 与 key、与插入顺序、与已有节点数均无关 => 对抗性输入无法构造退化
  randomLevel() {
    let h = 1;
    while (h < this.maxLevel && Math.random() < this.p) h++;
    return h;
  }

  search(key) {
    let cur = this.head;
    // 自顶向下：同层能右移就右移，不能右移则下降一层
    // 每层的比较次数期望为常数，层数期望为 O(log n)
    for (let i = this.level - 1; i >= 0; i--) {
      while (cur.next[i] && cur.next[i].key < key) cur = cur.next[i];
    }
    cur = cur.next[0]; // 第 0 层是全量有序链表，落点的下一个即唯一候选
    return cur && cur.key === key ? cur : null;
  }

  insert(key) {
    // update[i] 记录第 i 层插入位置的前驱：下降路径上每层的『最后可右移节点』
    const update = new Array(this.maxLevel).fill(this.head);
    let cur = this.head;
    for (let i = this.level - 1; i >= 0; i--) {
      while (cur.next[i] && cur.next[i].key < key) cur = cur.next[i];
      update[i] = cur;
    }

    const h = this.randomLevel();
    if (h > this.level) {
      // 新增的层此前不存在，其唯一前驱只能是哨兵，next 已被 fill(null) 置空
      for (let i = this.level; i < h; i++) update[i] = this.head;
      this.level = h;
    }

    const node = { key, next: new Array(h).fill(null) }; // 节点高度在此刻永久固化
    for (let i = 0; i < h; i++) {
      // 仅做单槽位指针拼接：无分裂、无旋转、无回溯，故可逐槽 CAS 无锁化
      node.next[i] = update[i].next[i];
      update[i].next[i] = node;
    }
  }

  remove(key) {
    const update = new Array(this.level).fill(this.head);
    let cur = this.head;
    for (let i = this.level - 1; i >= 0; i--) {
      while (cur.next[i] && cur.next[i].key < key) cur = cur.next[i];
      update[i] = cur;
    }
    const target = cur.next[0];
    if (!target || target.key !== key) return false;
    for (let i = 0; i < this.level; i++) {
      // 只在真正指向 target 的层摘链：层数高于 target 高度的前驱不会命中
      if (update[i].next[i] === target) update[i].next[i] = target.next[i];
    }
    // 仅收缩变空的顶层，绝不降低既有节点的高度
    while (this.level > 1 && this.head.next[this.level - 1] === null) this.level--;
    return true;
  }
}

// ---- 实战验证：层级分布是否收敛到几何分布 ----
const N = 20000;
const sl = new SkipList(0.5, 16);
const keys = [];
for (let i = 0; i < N; i++) keys.push(i);
for (let i = keys.length - 1; i > 0; i--) { // Fisher-Yates 打乱：验证结果与插入顺序无关
  const j = Math.floor(Math.random() * (i + 1));
  const t = keys[i]; keys[i] = keys[j]; keys[j] = t;
}
for (const k of keys) sl.insert(k);

const byHeight = new Array(sl.maxLevel).fill(0);
let p0 = sl.head.next[0];
while (p0) { byHeight[p0.next.length - 1]++; p0 = p0.next[0]; }
for (let i = 0; i < sl.maxLevel; i++) {
  let c = 0;
  for (let h = i; h < sl.maxLevel; h++) c += byHeight[h]; // 第 i 层节点数 = 高度 >= i+1 的节点数
  console.log('level', i, 'actual', c, 'theory', (N * Math.pow(0.5, i)).toFixed(1));
}
// 典型输出：level0 20000/20000, level1 ~10000/10000, level2 ~5000/5000, level3 ~2500/2500 ...
// 观察：每层节点数约为上层的 p 倍，总指针数收敛于 N/(1-p)=2N

// ---- 查找路径验证：把比较轨迹打出来，可见『逐层下降』的阶梯形态 ----
console.log(sl.search(12345) ? 'hit' : 'miss');
```

### 4. 常见误区与进阶思考
误区一：把『概率平衡』读成『不保证复杂度，可能退化成链表，所以不如红黑树稳』。事实上跳表给出的是 with high probability 界：高度分布为几何分布，退化事件概率随 n 指数衰减；更关键的是它与输入数据分布完全解耦，有序/逆序/构造性输入都无法触发退化（这正是朴素 BST 的死因）。真正的风险边界不在概率本身，而在工程参数与随机源：可预测的 PRNG 会被攻击者用于制造超长层/哈希碰撞式退化，maxLevel 设置不足会让复杂度发生量级劣化。

误区二：认为节点层数会在插入后动态增长或删除后自动重排，像 B+ 树分裂那样自适应。经典实现的 height 在节点创建瞬间固化，删除只摘链不降高（除收缩空的顶层）。这个『shape 不可变』恰恰是无锁并发的必要条件：并发写只需对前驱节点的单个 next[i] 槽位做 CAS，读路径永远不会观察到节点内部数组被替换；若允许动态增高，就要面对数组替换的读写竞态、内存回收（RCU/hazard pointer）以及遍历中节点被搬移的 ABA 问题。顺带一个常被忽略的选型错误：跳表不适合做磁盘索引——指针追逐导致缓存缺失率高、无页内连续布局，磁盘层始终是 B+ 树/块索引的地盘，跳表只活在内存层（MemTable、zset）与倒排链的 skip pointer 上。

思考题：设 p=1/4，节点数 n=10^6。请给出 maxLevel 的合理下界并论证；再分析当 maxLevel 被人为截断到显著小于该下界时，查找代价是『常数倍劣化』还是『量级劣化』——提示：第 i 层的节点数期望为 n·p^i，逐层右移的比较次数受该层节点密度约束，尝试写出总比较次数关于 maxLevel 的表达式，并考察 n·p^(maxLevel-1) ≪ 1 时的极限行为。
