---
title: "每日基础技术总结 · 2026-12-18 · A* 搜索算法中可采纳启发式函数（Admissible Heuristic）的定义与影响"
date: 2026-12-18 07:02:49
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-18 · A* 搜索算法中可采纳启发式函数（Admissible Heuristic）的定义与影响

## 📚 今日主题

> **A* 搜索算法中可采纳启发式函数（Admissible Heuristic）的定义与影响**（算法与数据结构）

### 1. 核心概念速览
A* 的评估函数为 f(n)=g(n)+h(n)：g(n) 是起点到 n 的已付代价，h(n) 是 n 到目标的最小代价估计。设 h*(n) 为 n 到目标的真实最优代价，则 h 可采纳（admissible）当且仅当 ∀n：0 ≤ h(n) ≤ h*(n)（且 h(goal)=0）。本质：h 是搜索空间上「剩余代价」的一个下界（lower bound），不要求精确，只要求永不高估。

它解决的问题：在把搜索导向目标的同时，保证 A* 首次弹出的目标节点其代价即最优。机制：A* 始终弹出 f 最小的节点；可采纳性保证最优路径上总存在 frontier 节点，其 f ≤ C*，因此任何代价大于 C* 的目标都不可能先被弹出。

体系位置：有信息搜索（informed search）的核心，是 Dijkstra（h≡0）与贪心最佳优先（只用 h）的一般化；与分支限界（branch-and-bound）中的可采纳界同源；是一切「启发式代价 + 优先队列」系统（8-puzzle、机器人路径规划、路由规划、LLM 约束解码的 best-first 变体）的正确性前提。

为什么必须掌握：h 是整个算法里唯一可设计的自由度，而可采纳性是对它的证明义务。违反它不会抛异常、不会让性能崩塌，只会静默返回次优解——这是最危险的一类缺陷：测试覆盖不到，指标看不出来。

### 2. 底层原理剖析
一、运行机制
OPEN ← 按 f=g+h 升序的优先队列；CLOSED ← 已扩展集
loop:
  n ← OPEN.pop_min()
  if goal(n): return g(n)
  CLOSED.add(n)
  for each (n,m,c) in Succ(n):
    if m in CLOSED: continue          // 不重开
    OPEN.push(m, g(n)+c)              // h 只进入 f，不改变 g 的累加

二、最优性证明（树搜索 / 允许重开）
反设返回目标 G2，g(G2)=C2 > C*。G2 弹出前，最优路径上必有至少一个节点 n 已生成未扩展（frontier 的分隔性）。由可采纳性：
  f(n) = g(n)+h(n) ≤ g(n)+h*(n) = C* < C2 = g(G2)+h(G2) = f(G2)   （h(G2)=0）
于是 n 的 f 严格小于 G2 的 f，G2 不可能被先弹出，矛盾。

三、可采纳 vs 一致
一致（consistent / monotone）：h(n) ≤ c(n,m) + h(m)，等价于沿任意路径 f 单调不减。
一致 ⇒ 可采纳（沿路径递推到目标，并用 h(goal)=0）；反之不成立。
一致的工程收益：节点首次弹出时 g 已最优，可立即封入 CLOSED 且永不重开，每节点至多扩展一次——这是实现里能省掉 reopen 的唯一依据。

四、对搜索行为的影响
1) 扩展数量：h 越贴近 h*，f 轮廓越窄。支配性：h1、h2 皆可采纳且 h1 ≥ h2 ⇒ h1 扩展的节点集是 h2 的子集（严格证明需要一致性）。
2) 越界即降级：h 高估时 f 不再是 C* 的下界，A* 退化为加权/贪心最佳优先；Weighted A*（f = g + (1+ε)h）以 ε 明码标价换速度，解代价上界 (1+ε)C*。
3) 计算成本：h 的构造（松弛建模、pattern database）与每次查询开销必须计入总预算；h 更紧但单次查询贵 10 倍通常不划算。
4) 构造可采纳 h 的通用手段是松弛：只删除约束、不增加动作（8-puzzle 允许任意换位 ⇒ Manhattan；网格允许穿墙 ⇒ Manhattan/欧氏；规划中忽略负交互 ⇒ h_add/h_max）。松弛问题的最优代价天然是原问题下界，故必然可采纳。

五、与前端已掌握概念的对应
- 与 Array.prototype.sort 的 comparator 契约同构：comparator 必须反对称、传递，否则 V8 的 TimSort 不抛异常，只给出未定义顺序。可采纳性就是 A* 对 h 的同类契约——违反后得到的是静默的次优结果，不是崩溃。
- 与 TypeScript 类型检查的差异：TS 是编译期可判定的静态检查；可采纳性在运行时不可断言（验证 h(n) ≤ h*(n) 需要先知道 h*(n)，等价于先解原问题），只能构造性证明。它属于「证明义务」，不是「测试项」。
- 与优先级调度（事件循环的 microtask/macrotask 顺序、React 的 lane 优先级）同类：弹出顺序即算法语义，h 是注入优先队列的距离提示；h ≡ 0 时 A* 就是 Dijkstra，退化为只按 g 排序。

### 3. 基础代码与实战验证
```text
// 单目标有向图：S->A(1)->G(1) 总代价 2（最优）；S->B(2)->G(1) 总代价 3
const graph = {
  S: [['A', 1], ['B', 2]],
  A: [['G', 1]],
  B: [['G', 1]],
  G: []
};

// A* 主体：唯一可变部分是 h；f = g + h 决定弹出顺序
function astar(h) {
  const open = [{ node: 'S', g: 0 }];
  const closed = new Set();
  while (open.length) {
    open.sort((x, y) => (x.g + h[x.node]) - (y.g + h[y.node])); // 简化优先队列：每次取 f 最小者
    const cur = open.shift();
    if (closed.has(cur.node)) continue;      // 图搜索：节点只扩展一次，永不重开
    closed.add(cur.node);
    if (cur.node === 'G') return cur.g;      // 首次弹出目标即返回：该步的最优性完全由 h 保证
    for (const [next, w] of graph[cur.node]) {
      if (closed.has(next)) continue;
      open.push({ node: next, g: cur.g + w }); // h 参与 f 但不改变 g，只影响扩展顺序、不影响代价累加
    }
  }
  return Infinity;
}

const hStar      = { S: 2, A: 1, B: 1, G: 0 }; // 真实剩余最优代价（反向 Dijkstra 求得）
const hAdmissible = { S: 2, A: 1, B: 1, G: 0 }; // h = h*：可采纳且一致
const hZero      = { S: 0, A: 0, B: 0, G: 0 }; // h ≡ 0：可采纳，退化为 Dijkstra
const hInflated  = { S: 0, A: 5, B: 0, G: 0 }; // h(A)=5 > h*(A)=1：不可采纳；且 5 > c(A,G)+h(G)=1 破坏一致性

// 可采纳性校验：∀n, 0 ≤ h(n) ≤ h*(n)
for (const n in hStar) console.log(n, hInflated[n] <= hStar[n]); // A 输出 false，其余 true

console.log(astar(hAdmissible)); // 2 —— 最优：f(A)=1+1=2 先于 B 的 f=3
console.log(astar(hZero));       // 2 —— 最优，但 h 无方向信息，f 轮廓更宽
console.log(astar(hInflated));   // 3 —— 次优：f(A)=1+5=6 被推后，B 先扩展并把 G(g=3) 先弹出
```

### 4. 常见误区与进阶思考
误区一：把「可采纳」当「一致」用。可采纳只保证树搜索（或允许重开）意义下的最优；工程实现几乎都是带 CLOSED、不重开的图搜索，此时若 h 可采纳但不一致，节点可能以次优 g 被首次弹出并永久封死，最优路径被 CLOSED 剪掉。要么证明一致性以换取「免重开」，要么在发现更小 g 时重开（reopen），或改为同一节点可多次入队、弹出时比较 g。

误区二：把 h「越大越好」当成无条件成立，或误以为可采纳带来的是性能保证。h 变大只有在不超过 h* 时才是免费的：一旦越过 h* 即失去最优性保证（Weighted A* 用 ε 明码标价：解代价 ≤ (1+ε)C*）；同时 h 的构造与查询开销必须计入总预算。另一类误判是把「松弛得到的一定可采纳」当成无条件成立——只有松弛仅删除约束、不引入新动作，且松弛最优代价确为原问题下界时才成立。

思考题：在网格上构造一个可采纳但不可一致的 h（提示：让 f 沿某条路径下降），给出「CLOSED 不重开」实现下的次优反例；并论证：把实现改为允许重开（同节点多次入队、按 g 更新）后，为什么仅凭可采纳性即可恢复最优，而不需要一致性？
