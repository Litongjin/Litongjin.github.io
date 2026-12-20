---
title: "每日基础技术总结 · 2026-12-21 · 向量数据库 HNSW 算法中游标跳跃（CandList）管理的内存碎片问题"
date: 2026-12-21 07:02:18
categories: [技术分享]
tags: ["技术分享", "AI 开发基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-21 · 向量数据库 HNSW 算法中游标跳跃（CandList）管理的内存碎片问题

## 📚 今日主题

> **向量数据库 HNSW 算法中游标跳跃（CandList）管理的内存碎片问题**（AI 开发基础）

### 1. 核心概念速览
CandList 是 HNSW 搜索过程中维护的候选前沿最小堆：每轮弹出距查询点最近且未扩展的节点，并把其邻居中满足「优于当前结果集最差项或结果集未满 ef」的节点压入候选堆；同时结果集 W 维护最多 ef 个最优节点。该知识点讨论的是：CandList 在查询期间高频 enqueue/dequeue，若候选项按条目独立 new/delete，或每个查询创建/扩容/释放动态数组，就会与 HNSW 图中长生命周期的邻居数组、节点元数据交错分配，形成外部碎片、内部碎片、allocator 元数据开销与缓存/TLB 局部性退化；所谓「游标跳跃」本质是候选游标/迭代器在非连续物理块间移动，逻辑堆序仍正确，但访存路径变差。其解决目标不是改变 HNSW 的图搜索正确性，而是把候选管理从「通用堆分配器上的小对象 churn」转为「连续存储 + 索引堆 + 可复用 arena/slab + 有界容量」的运行时内存模型。它位于向量数据库 ANN 查询执行层与 native 内存管理层的交界处；专业工程师必须掌握，因为 HNSW 的渐进复杂度 O(log ef) 隐藏了 allocator 常数、尾延迟、并发竞争与 RSS 预算，生产环境的 P99 往往由这些底层细节决定。

### 2. 底层原理剖析
HNSW layer0 搜索的逻辑骨架：
- C 为候选最小堆，按 dist(q, node) 排序；W 为结果最大堆，保留当前最优 ef 个节点；visited 使用 generation stamp 避免每查询清空大表。
- push entry 到 C 与 W。
- while C 非空：c = C.pop_min()；若 W 已满且 dist(c,q) > W.max()，可提前终止；否则扫描 c 的邻居 n。
- 对未访问 n：若 |W| < ef 或 dist(n,q) < W.max()，则 C.push(n) 且 W.push(n)，W 超过 ef 时 W.pop_max()。

内存碎片机制：
1) 若 C 用链表节点 new Node 实现，每个候选项是一次小块分配，pop 时 delete；一次查询可能产生大量短生命周期小块，查询结束后集中释放。
2) HNSW 图节点、邻居数组、层级链接是长生命周期对象，占用 chunk 中大量块；候选小块穿插在它们之间分配/释放，形成大小不一的空洞，glibc malloc 等分配器即使总空闲内存足够，也可能因无法合并/复用为连续大块而产生外部碎片。
3) 小块按 size class 向上取整产生内部碎片；allocator 的 chunk header、free-list 指针、tcache 元数据进一步放大开销。
4) 多线程查询时，每线程 arena/tcache 与跨线程 free 会造成竞争和内存滞留；RSS 上升不一定等于泄漏，可能是碎片与缓存未归还。
5) 游标跳跃：链表游标沿 next 指针访问非连续地址，CPU prefetch 失效；若用 vector 且保存裸指针/迭代器，扩容重分配会使游标失效；sift-up/sift-down 改变堆槽位置，任何指向堆槽的裸指针都不可靠。

工程化机制：C 用连续 Item 数组实现二叉堆，游标是数组下标而非节点指针；按 efSearch 与邻居度上界预留容量，或使用 chunked arena 在溢出时追加连续块；查询结束 O(1) reset，不逐项 free；线程本地复用最大容量，避免每查询 malloc/free；W 同样连续化，ef 较小时用插入排序优于通用堆。

与前端知识对照：TS interface 是编译期结构约束，擦除后无运行时实体；Java interface 是运行时类型与方法表。类似地，CandList 的 push/pop 抽象接口不决定物理布局，碎片发生在接口背后的 allocator 与内存排布。JS Array 的 push/pop 看似连续，且 V8 GC 可移动/压缩对象；native HNSW 不能依赖 tracing GC 自动压缩，必须显式 arena 与索引化。React 中不要依赖可变列表位置持有 DOM 引用，类似地候选堆 sift 后槽位变化，应持有 node id 或稳定索引，而不是指向堆槽的裸指针。

### 3. 基础代码与实战验证
```text
#include <vector>
#include <algorithm>
struct Item { float d; int id; };

struct FragCandList {
  struct Node { Item x; Node* next; };
  Node* head = nullptr;
  void push(Item x) {
    Node* n = new Node{x, head}; // 每个候选独立 new：小块高频分配
    head = n;                    // 游标沿 next 指针跳跃，物理地址不连续
  }
  bool pop(Item& out) {
    if (!head) return false;
    Node* p = head; out = p->x; head = p->next;
    delete p;                    // 立即 free：留下与图数据交错的空洞
    return true;
  }
};

struct ArenaCandList {
  std::vector<Item> a;
  int n = 0;
  explicit ArenaCandList(int cap) { a.resize(cap); } // 一次分配，查询间可复用
  void push(Item x) {
    int i = n++; a[i] = x;      // 连续存储；无 per-item 分配
    while (i > 0) {
      int p = (i - 1) / 2;
      if (a[p].d <= a[i].d) break;
      std::swap(a[p], a[i]); i = p;
    }
  }
  bool pop(Item& out) {
    if (n == 0) return false;
    out = a[0];
    a[0] = a[--n];               // 只改索引 n，不 delete；游标是下标非指针
    int i = 0;
    for (;;) {
      int l = 2*i+1, r = l+1, m = i;
      if (l < n && a[l].d < a[m].d) m = l;
      if (r < n && a[r].d < a[m].d) m = r;
      if (m == i) break;
      std::swap(a[i], a[m]); i = m;
    }
    return true;
  }
  void clear() { n = 0; }        // O(1) 复位，内存块留在池中复用
};

int main() {
  const int Q = 1000000, EF = 64;
  FragCandList f;
  ArenaCandList a(EF * 32);      // 预留上界；实际按 efSearch 与度上界设界
  for (int q = 0; q < Q; ++q) {
    for (int i = 0; i < EF; ++i) {
      Item x{float((i * 1103515245u + q) % 100000) / 7.0f, i};
      f.push(x); a.push(x);
    }
    Item out;
    while (f.pop(out)) {}        // 每轮产生/释放 EF 个独立小块
    a.clear();                   // 仅复位 n；无 free，避免碎片与分配器竞争
  }
  return 0;
}

验证方式：用 heaptrack、valgrind massif 或 /usr/bin/time -v 对比两版程序的 per-query 分配次数、RSS、页错误与 allocator bin 命中；FragCandList 会表现为大量短生命周期小块与高分配次数，ArenaCandList 表现为固定容量复用与连续访存。生产实现还需处理容量溢出：可追加 chunk，但每个 chunk 内连续，游标用 chunk index + offset，不持有跨扩容的裸指针。
```

### 4. 常见误区与进阶思考
误区一：认为 CandList 容量严格被 efSearch 上界约束，因此固定数组永远安全。实际上候选堆可能因陈旧候选、邻居扩展顺序与 W 驱逐策略暂时超过 ef；其上界依赖 M、efSearch、图度分布和提前终止条件。固定过小会触发扩容或溢出，扩容又可能使游标/指针失效；固定过大则浪费缓存与内存。正确做法是给出保守上界或 chunked arena，并在 allocator 层监控。
误区二：认为内存碎片只由大块分配或泄漏造成，临时小对象无所谓；或认为每个查询 reserve(ef) 就彻底解决。高频小对象 churn 会带来 allocator 元数据、外部碎片、tcache 滞留、多线程竞争与缓存/TLB 局部性退化；每查询 reserve 仍然是 malloc/free，容量随 efSearch 变化会落入不同 size class，且 vector 扩容会破坏基于指针的游标。应使用线程本地复用、索引堆、O(1) reset，并用指标区分泄漏、外部碎片和局部性退化。
思考题：假设把 CandList 改成线程本地固定容量数组并在查询间复用，为什么在 efSearch 动态变化、查询任务跨线程迁移、图中长生命周期邻居数组与候选块交错分配的场景下仍可能出现碎片或尾延迟？请设计一组 allocator 层指标（如 per-query alloc 次数、malloc_usable_size 分布、RSS、page faults、TLB/cache miss、bin 命中率）来区分内存泄漏、外部碎片与缓存局部性退化。
