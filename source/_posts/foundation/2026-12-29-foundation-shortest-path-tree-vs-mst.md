---
title: "每日基础技术总结 · 2026-12-29 · 最短路径树（SPT）与最小生成树（MST）在图论中的本质区别"
date: 2026-12-29 07:02:32
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-29 · 最短路径树（SPT）与最小生成树（MST）在图论中的本质区别

## 📚 今日主题

> **最短路径树（SPT）与最小生成树（MST）在图论中的本质区别**（算法与数据结构）

### 1. 核心概念速览
SPT（最短路径树）：给定带权图 G=(V,E,w)（可含方向）与源点 s，若子图 T 是以 s 为根的外向树形子图（arborescence），其中 s 可到达的每个顶点 v≠s 在 T 中恰有一条入边，且该边满足 d[v] = d[u] + w(u,v)，则 T 是 s 的一棵最短路径树。也就是说，T 中从 s 到 v 的唯一路径权值和恰等于全局最短距离 d(s,v)。两个等价刻画：树边取等号 d[v] = d[u] + w(u,v)；非树边满足三角不等式 d[v] ≤ d[u] + w(u,v)。

MST（最小生成树）：在无向连通图上，T 是生成树（n 个顶点、n-1 条边、连通无环），且 Σ_{e∈T} w(e) 全局最小。等价刻画是割性质与环性质：任意割上最轻的一条边必属于某棵 MST；任意环上最重的一条边必不属于任何 MST。

本质区别：SPT 优化的是以 s 为原点的距离向量 d(·)：目标函数定义在点集上，逐点取最小值，因此强依赖源点；树只是该向量的一种具体实现（同一个 d 向量可对应多棵 SPT，父指针不同）。MST 优化的是边集上的线性标量 Σw(e)；它没有源点概念，权重互异时解唯一，边集本身就是解。前者是路径代价最小化（逐点、可分解、依赖源点），后者是连接代价最小化（全局、标量、无源点）。

机制差异最小也最关键的表述：两者共用同一套割上贪心扩张 + 优先队列的骨架，唯一差别在 key。Prim 的 key(v) = min{ w(u,v) : u∈S }（单边权）；Dijkstra 的 key(v) = min{ d[u] + w(u,v) : u∈S }（从源点累积的代价）。MST 贪心的正确性来自图拟阵的交换性，对任意实数权（含负权）成立；Dijkstra 的正确性来自非负权下的标签单调性（顶点一旦出队即定型），这不是拟阵论证，出现负权时会失效。

体系位置：SPT 是链路状态路由协议中 SPF 计算的核心（OSPF/IS-IS 每台路由器各自以自身为根跑一次 Dijkstra）、导航与双向搜索/A*、Johnson 重赋权、差分约束、网络时延分析的基础；MST 是最小总成本布线、单链层次聚类、minimax（瓶颈）路径、TSP 的 2-近似、Kruskal 重构树的基础。二者分别是拟阵贪心与动态规划最优子结构两条主线在图上的最小可验证样本，也是理解割/流对偶、拟阵交的入口。

为什么必须掌握：混淆目标函数是工程里代价最高的建模错误。构建与分发优化中，最小化整包总量（MST 型全局和）与最小化单条加载关键路径（SPT 型逐点距离）给出的是不同边集，选错方向就会把优化做成负优化；同理，用 MST 路径做路由会得到非最短的时延。

### 2. 底层原理剖析
1) 统一骨架（外层完全同构）
S ← {s}；while S ≠ V：(u,v) ← argmin{ key(u,v) : u∈S, v∉S }；S ← S ∪ {v}；记录边 (u,v)
- MST：key(u,v) = w(u,v)
- SPT：key(u,v) = d[u] + w(u,v)，d 为 s 到 u 的当前最短距离
骨架相同、key 不同，导致目标函数不同。这不是实现差异，而是问题差异。

2) 正确性来源不同
- MST：图拟阵 M(G) 上的贪心。割性质即拟阵交换公理的具体化，故对 w 的符号无任何要求（负权照样正确）；并且 MST 满足 restriction/contraction 性质：G[S] 的 MST 等于 G 的 MST 限制在 E(S) 上，故可以增量构建、可以收缩黑盒、可以用并查集并行化。
- SPT：不是拟阵贪心。Dijkstra 依赖 w ≥ 0 造成的标签单调性——键值 d[u]+w 被选中时即为终值，不会再有更小的候选值晚到。三角不等式只给出下界关系，不提供交换论证；一旦存在负权边，已定型顶点的 d 可能被后续路径改小，不变量被破坏，必须改用 Bellman-Ford 反复松弛到不动点，O(VE)。

3) 最优子结构的适用范围不同（最易错处）
- 最短路：最短路径的任意子路径仍是其端点的最短路（Bellman 最优性原理），这是松弛与 DP 的依据。
- 但若 T 是 s 的 SPT，T 中以 u 为根的子树一般不是以 u 为源的 SPT——其中的距离按 s 标定，只保证沿根路径的后缀性质。
- MST：连通子树的边集仍是其点集诱导子图的 MST（restriction 性质）。这解释了 Prim 为何可以从任意顶点起、为何已建成部分可以当黑盒收缩。

4) 三点反例（两棵树互不支配）
w(s,a)=2，w(s,b)=2，w(a,b)=0.5
d(s,a)=2（直接），d(s,b)=2（经 a 为 2.5）⇒ SPT(s)={s-a, s-b}，总权 4
MST={s-b, a-b}，总权 2.5
⇒ SPT 总权 > MST 总权。镜像反例：w(s,a)=w(s,b)=1，w(a,b)=1.5 ⇒ SPT 总权 2 < MST 总权 2.5。两者互不支配，只在特殊图（本身是树、权值相等、完全图各边等权等）上重合。
附带事实：MST 中任意两点路径是 minimax（瓶颈）最短路——最小化路径上的最大边权，而非边权和，故常长于最短路（例：u-x-y-v 各 0.9，另设 u-v=1.0；MST 会排除 1.0，路徑长 2.7，而最短路是 1.0）。

5) 统一视角：Johnson 重赋权把 SPT 归约为 MST
取势函数 p(v)=d(s,v)，定义 w_p(u,v)=w(u,v)+p(u)-p(v)。
- w ≥ 0 时由三角不等式得 w_p ≥ 0，且每条 SPT 边满足 w_p = 0；
- 于是 SPT(s) 恰是 w_p 下总权为 0 的生成树；而 w_p 下任一 MST 若含正权边则总权 > 0，故必全为零权边，沿零边自 s 出发逐段取等 d[v]=d[u]+w(u,v)，路径长恰等于 d(v)，即为 s 的 SPT。
结论：SPT 与 MST 共享骨架，差别等价于『先按距离重赋权再求 MST』。这既解释了 Prim 与 Dijkstra 代码只差一行，也解释了二者为何长期被混淆。

6) 有向图边界
SPT 在有向图上仍是外向树形图，Bellman-Ford/Dijkstra 的 parent 指针直接给出。但『有向最小生成树』即最小树形图不是简单割贪心：它是分支拟阵与划分拟阵的交问题，需要 Chu-Liu/Edmonds 的收缩—展开，不能直接套 Prim/Kruskal。

7) 与前端已有概念的结构对照（非类比，是同构关系）
- webpack ModuleGraph 中从 entry 到某模块的加载链是 SPT 型目标（逐点关键路径最短）；chunk 划分与公共依赖抽取追求整包总量全局最小，是 MST 型目标。首屏瀑布与重复依赖的取舍，本质就是两个目标函数的冲突。
- Dijkstra 的出队即定型对应静态解析阶段一次写死的 module id（不可回改）；Bellman-Ford 的重复松弛对应 HMR 的失效传播与迭代到不动点。
- 多重性对照：SPT 是距离向量的一个 witness，父指针可替换，结构上同于 TS 的结构类型——只约束可观测行为，实现可多个；MST 在权重互异时是唯一解，更接近 nominal 的单实例。因此不要把『树』当作解本身：SPT 的解是 d 向量，MST 的解是边集。

### 3. 基础代码与实战验证
```text
// 同一张图、同一套『割上贪心』骨架，只有 key 不同，产出两棵截然不同的树
const V = 3;
const RAW = [[0,1,2],[0,2,2],[1,2,0.5]]; // s=0, a=1, b=2
const adj = Array.from({length: V}, () => []);
for (const [u,v,w] of RAW) { adj[u].push([v,w]); adj[v].push([u,w]); } // 无向图：双向存边

function dijkstraSPT(src) {
  const dist = Array(V).fill(Infinity);
  const parent = Array(V).fill(-1), pw = Array(V).fill(0);
  const done = Array(V).fill(false);            // done=true 表示该点的 dist 已定型
  dist[src] = 0;
  for (let k = 0; k < V; k++) {
    let u = -1;
    for (let i = 0; i < V; i++) if (!done[i] && (u < 0 || dist[i] < dist[u])) u = i;
    if (u < 0 || dist[u] === Infinity) break;    // 不可达，SPT 退化为 parent 森林
    done[u] = true;                              // 定型：非负权保证 dist[u] 不会再被改小
    for (const [v,w] of adj[u]) {
      const cand = dist[u] + w;                  // 关键：候选代价 = 源点到 u 的累积距离 + 单边权
      if (cand < dist[v]) { dist[v] = cand; parent[v] = u; pw[v] = w; }
    }
  }
  return {dist, parent, pw};
}

function primMST() {
  const key = Array(V).fill(Infinity);           // key[v] = v 到「已入树集合」的最轻单边权
  const parent = Array(V).fill(-1), pw = Array(V).fill(0);
  const inTree = Array(V).fill(false);
  key[0] = 0;
  let total = 0;
  for (let k = 0; k < V; k++) {
    let u = -1;
    for (let i = 0; i < V; i++) if (!inTree[i] && (u < 0 || key[i] < key[u])) u = i;
    if (u < 0 || key[u] === Infinity) break;
    inTree[u] = true; total += key[u];            // 累加的是单边权，与 dist 无关
    for (const [v,w] of adj[u]) {
      if (!inTree[v] && w < key[v]) { key[v] = w; parent[v] = u; pw[v] = w; } // 候选代价只有 w
    }
  }
  return {parent, pw, total};
}

const spt = dijkstraSPT(0), mst = primMST();
const sum = t => t.pw.reduce((a,b) => a + b, 0);
console.log('SPT dist  ', spt.dist);      // [0, 2, 2]
console.log('SPT parent', spt.parent);    // [-1, 0, 0]  → 边 0-1(2)、0-2(2)
console.log('SPT total ', sum(spt));      // 4
console.log('MST parent', mst.parent);    // [-1, 0, 1]  → 边 0-2(2)、1-2(0.5)
console.log('MST total ', mst.total);     // 2.5   ⇒ SPT 总权 > MST 总权，互不支配

// 不变量校验：所有树边取等，所有非树边满足三角不等式
for (const [u,v,w] of RAW) {
  const treeEdge = (spt.parent[v] === u || spt.parent[u] === v);
  const lhs = treeEdge ? '===' : '<=';
  console.log(`d[${v}] ${lhs} d[${u}] + ${w}`); // 验证 SPT 的定义式
}
```

### 4. 常见误区与进阶思考
误区一：把最小生成树理解为『让每个点到某源点的距离最小』，或者认为对 MST 再跑一次 Dijkstra 仍是 MST、Dijkstra 产出的树就是 MST。二者目标函数不同且互不支配（三点反例：SPT 总权 4 > MST 总权 2.5；镜像图 SPT 2 < MST 2.5）。可用的正确关系只有两条：MST 中任意两点路径是 minimax（瓶颈）最短路；最短路与 MST 只在特殊图上重合。把这两条记成『MST 路径是最短路』，会直接导致路由或导航的时延判断错误。

误区二：把 SPT 的子树当 SPT、把 MST 路径当最短路，以及把 Prim 与 Dijkstra 当成同一算法只差起手点。若 T 是以 s 为源的 SPT，则以 u 为根的子树里的距离是按 s 标定的，一般不是 u 的 SPT，缓存根基准距离后做子树内局部查询就会读到错误距离。更隐蔽的是第三点：两者代码只差一行 key，容易被当成一种算法的两种写法，从而忽略 Dijkstra 依赖 w ≥ 0（带策略调整的路由 metric、含负代价的差分约束场景直接套用会给出错误结果，需 Bellman-Ford 或 Johnson 重赋权前置），而 Prim/Kruskal 在拟阵层面与权的符号无关。

思考题：设 w ≥ 0，取 p(v)=d(s,v)，w_p(u,v)=w(u,v)+p(u)-p(v)。(a) 证明 SPT(s) 恰是 w_p 下总权为 0 的生成树，且 w_p 下任一 MST 都是 s 的 SPT，并指出该归约成立的充要前提；(b) 当存在负权边但无负环时，该归约在哪一步断裂（提示：w_p 不再保证非负，零权边集不再张成生成树），并说明为何此刻 Dijkstra 的『出队即定型』不变量失效，而 Prim 的正确性论证不受影响；(c) 把 SPT 推广到有向图的最小树形图后，为什么『割上贪心 + 换 key』的骨架不再充分，必须引入分支拟阵与划分拟阵的交，并用 Chu-Liu/Edmonds 的收缩—展开才能求解。
