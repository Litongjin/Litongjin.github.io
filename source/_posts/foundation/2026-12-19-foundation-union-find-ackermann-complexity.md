---
title: "每日基础技术总结 · 2026-12-19 · 并查集路径压缩与按秩合并的时间复杂度分析（Ackermann 函数反函数）"
date: 2026-12-19 07:00:43
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-19 · 并查集路径压缩与按秩合并的时间复杂度分析（Ackermann 函数反函数）

## 📚 今日主题

> **并查集路径压缩与按秩合并的时间复杂度分析（Ackermann 函数反函数）**（算法与数据结构）

### 1. 核心概念速览
1. 核心概念速览：
并查集（Disjoint Set Union, DSU/Union-Find）维护 n 个元素的动态等价关系划分，支持 make-set、find(x) 返回 x 所在集合的代表元、union(a,b) 合并两个集合。本质是用有根森林表示等价类：parent[x]=x 为根，find 沿 parent 指针上行求根，union 将一棵树的根挂到另一棵树的根。路径压缩在 find 后把路径上节点直接指向根；按秩合并（union by rank/size）总把低秩/小集合挂到高秩/大集合下，抑制树高。两者结合后，对 m 次 find/union 操作、n 个元素，总时间 O(m α(n))，空间 O(n)，其中 α 是 Ackermann 函数反函数，增长极慢，实际规模下 α(n)≤4，可视为近线性。它解决的是只增不删的等价类合并与连通性查询，是 Kruskal 最小生成树、无向图连通分量、图像连通域/聚类、网络动态连通性、编译器等价类分析的基础设施。专业工程师必须掌握它，因为它是「等价关系维护」的规范解，也是摊还分析、势能法、平衡启发式与反 Ackermann 复杂度的经典载体；理解它才能避免把「平均很快」误当成「单次最坏 O(1)」，并在需要撤销/持久化时正确取舍。

### 2. 底层原理剖析
2. 底层原理剖析：
数据结构状态：parent[0..n-1]，rank[0..n-1]。初始 parent[i]=i，rank[i]=0，每个元素自成一棵单节点树。
find(x)：
  r=x
  while parent[r]!=r: r=parent[r]
  // 路径压缩：第二趟把 x 到 r 路径上所有节点挂到 r
  while parent[x]!=x:
    p=parent[x]; parent[x]=r; x=p
  return r
union(a,b)：
  ra=find(a); rb=find(b)
  if ra==rb: return false
  if rank[ra]<rank[rb]: swap(ra,rb)
  parent[rb]=ra
  if rank[ra]==rank[rb]: rank[ra]++
  return true
正确性核心：parent 链最终必达根，根是集合唯一代表元；union 只改根指针，不破坏已有等价类；路径压缩只改指向，不改变根与连通关系。
按秩合并的 rank 是树高上界，不是精确高度。路径压缩会破坏「rank=真实高度」的关系，但 rank 仍可作为合并启发式：低 rank 根挂到高 rank 根下不会使高 rank 树的高度超过原 rank+1 的上界。仅按秩合并时树高 O(log n)，单次 find O(log n)；仅路径压缩时最坏/均摊可退到 O((m+n) log n) 量级；二者同时使用才得到 O(m α(n)) 的经典上界（Tarjan）。
复杂度为何出现 α：路径压缩使节点一旦被查找就「扁平化」，后续查找代价下降；按秩合并限制未压缩路径的长度。对操作序列做势能/摊还分析，可得总代价与 m·α(n) 同阶。Ackermann 函数 A(m,n) 的一种定义：A(0,n)=n+1；A(m+1,0)=A(m,1)；A(m+1,n+1)=A(m,A(m+1,n))。反函数 α(n)=min{k≥0 | A(k,k)≥n}（不同教材常数变体不影响结论）。A 增长极快，故 α 增长极慢，远慢于 log* n；对任何工程可观测的 n，α(n) 不超过常数 4 左右。注意 O(m α(n)) 是操作序列摊还上界，不是单次 find 的最坏上界：在一条未压缩长链上，某次 find 仍可扫描 O(n) 个节点；摊还分摊到大量操作后接近线性。
与前端已有概念的异同：parent 上行查找类似 DOM 的 parentNode 或 JS 原型链向上查找，但并查集只维护代表元与等价类，不保留完整祖先语义，也不支持按 key 查找；路径压缩类似把查询结果 memoize/扁平化祖先链，按秩合并类似用平衡策略避免链表化。JS 的 Set/Map 只能判断成员，不能高效维护动态合并的等价类；普通树结构也没有「合并两棵树并快速判同集合」的原生近线性原语。并查集只处理无向等价关系/连通性，不适用于有向图可达性或方向敏感的环检测。

### 3. 基础代码与实战验证
```text
3. 基础代码与实战验证：
class UnionFind {
  constructor(n) {
    this.parent = Array.from({ length: n }, (_, i) => i); // 初始每个节点自成一棵单节点树，根指向自身
    this.rank = new Array(n).fill(0); // rank 是树高上界，用于按秩合并
    this.count = n; // 当前连通分量/集合数量
  }

  find(x) {
    let root = x;
    while (this.parent[root] !== root) root = this.parent[root]; // 第一趟：沿 parent 链上行到根
    while (this.parent[x] !== x) { // 第二趟：路径压缩，把 x 到 root 路径上的节点直挂到根
      const p = this.parent[x]; // 先保存原父节点，否则修改后无法继续上行
      this.parent[x] = root; // 当前节点直接指向根，降低后续查找深度
      x = p; // 继续处理原路径上的下一个节点
    }
    return root; // 返回集合唯一代表元
  }

  union(a, b) {
    let ra = this.find(a); // 找到 a 的根
    let rb = this.find(b); // 找到 b 的根
    if (ra === rb) return false; // 已在同一集合，无需合并
    if (this.rank[ra] < this.rank[rb]) { // 低秩根挂到高秩根下，抑制树高
      const t = ra; ra = rb; rb = t;
    }
    this.parent[rb] = ra; // 只改根指针，整棵 rb 树并入 ra 树
    if (this.rank[ra] === this.rank[rb]) this.rank[ra]++; // 两树等高时新树高上界加一
    this.count--; // 集合数量减少
    return true;
  }

  connected(a, b) {
    return this.find(a) === this.find(b); // 代表元相同即同属一个等价类
  }
}

// 验证：合并 0-1、2-3、1-2，则 0..3 连通；4 独立
const uf = new UnionFind(5);
uf.union(0, 1);
uf.union(2, 3);
uf.union(1, 2);
console.log(uf.connected(0, 3)); // true：路径压缩后 find 返回同一根
console.log(uf.connected(0, 4)); // false：4 仍为独立根
console.log(uf.count); // 2：{0,1,2,3} 与 {4}

// 可加观测：连续 find(0) 后打印 parent，路径被压缩为近似星形，后续查找接近 O(1)
console.log(uf.find(0), uf.parent);

复杂度验证思路：构造 n 个节点依次 union 成链（若故意逆序/按错误方向合并可制造深链），再对叶节点反复 find。仅路径压缩时首次 find 可能 O(n)，但后续被压缩；若同时按秩合并，链深被限制在 O(log n) 上界，整体操作序列为 O(m α(n))。注意该结论是摊还的，单次 find 不能用 O(α(n)) 断言。
```

### 4. 常见误区与进阶思考
4. 常见误区与进阶思考：
误区一：把 O(m α(n)) 误解为每次 find 都是 O(α(n)) 甚至 O(1)。α 是操作序列的摊还因子；未压缩的长链上单次 find 仍可能 O(n)，只是总代价被大量操作分摊。工程上若对单次尾延迟敏感，仍需关注最坏链与具体访问模式。
误区二：认为路径压缩后 rank 仍是精确树高，或认为只加路径压缩就自动达到 α(n)。路径压缩会改变实际高度，rank 只是合并时使用的上界启发式；单独路径压缩而没有按秩/按大小合并，不能保证经典 O(m α(n)) 上界。另一个常见错误是把并查集用于有向图可达性/有向环检测：它只维护无向等价关系，方向信息会丢失。
进阶思考：若要支持「撤销最近一次 union」以服务回溯搜索/可持久化场景，为什么通常不能同时使用路径压缩？请设计一个仅用按秩合并（或按大小合并）加操作栈的回滚方案，分析单次 union/find 与回滚的复杂度，并说明路径压缩破坏可回滚性的根本原因。
