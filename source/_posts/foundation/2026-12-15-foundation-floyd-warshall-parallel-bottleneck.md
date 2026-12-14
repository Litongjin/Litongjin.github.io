---
title: "每日基础技术总结 · 2026-12-15 · Floyd-Warshall 动态规划状态转移方程的并行化潜在瓶颈"
date: 2026-12-15 07:02:28
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-15 · Floyd-Warshall 动态规划状态转移方程的并行化潜在瓶颈

## 📚 今日主题

> **Floyd-Warshall 动态规划状态转移方程的并行化潜在瓶颈**（算法与数据结构）

### 1. 核心概念速览
定义：Floyd–Warshall 在 (min,+) 热带半环上对邻接矩阵求 Kleene 闭包，其 DP 形式为
  dp[k][i][j] = 中转点集合限定为 {0..k-1} 时 i→j 的最短距离
  dp[k+1][i][j] = min(dp[k][i][j], dp[k][i][k] + dp[k][k][j])
  dp[0][i][j] = w(i,j)（无边为 +∞，i==j 为 0）

本质：这是半环上的第 k 步消元（tropical Gaussian elimination）。第 k 轮等价于一次秩 1 更新 D ← D ⊕ (D[:,k] ⊗ D[k,:])，其中 ⊗ 为 min-plus 外积，因此每轮只是 BLAS-2 型运算。三维状态中 k 是全序、本质串行的维度，i、j 是可完全并行的维度；并行上限与瓶颈完全由该依赖结构决定。

瓶颈的精确表述：总工作 W = Θ(n³)，关键路径（span）D = Θ(n)（层 k 仅依赖层 k−1，层内节点两两独立），故 T_p = Θ(n³/p + n)，最大加速比 Θ(n²)。n 轮之间必须插入全局屏障；每轮算术强度 ≈ 1 次 min-plus 运算 / 32 B，实际受内存带宽与同步延迟约束，而不受处理器数量约束。

体系位置：APSP 是图论基础算法（路由表收敛、中介中心性、传递闭包、差分约束系统、可达性判定），也是 GraphBLAS/半环计算、GPU 图算法（blocked FW、cuGraph）、以及「DP 依赖分层 = 并行同步点」这一通用范式的最小完备案例。

为什么必须掌握：它把「DP 的维度枚举顺序直接决定并行粒度与同步代价」暴露得毫无遮掩；同一套 work-span / 屏障 / 算术强度分析可无缝迁移到 Bellman-Ford 迭代、min-plus 矩阵乘、前缀扫描（scan）、RNN 时间步依赖等所有「外层串行、内层可并行」的计算。

### 2. 底层原理剖析
1) 滚动数组的合法性（为何二维数组够用）
第 k 轮只依赖层 k−1，故可原地覆写。原地安全的真正依据是读集不变量，并非「每个 (i,j) 只被写一次」：
  I_k：第 k 轮内，第 k 行 d[k][*] 只读（唯一能写行 k 的执行者是 i==k，被跳过）；d[i][k] 属于行 i，只有行 i 自己读写。
  ⇒ 每个 (i,j) 的读集 ⊆ {行 i, 行 k}，写集 ⊆ 行 i。按行划分执行者即天然无锁。

2) 依赖结构与 work-span
依赖边：(k,i,j) ← (k−1,i,j)、(k−1,i,k)、(k−1,k,j)。层内无依赖，层间全序。
W = Θ(n³)，span D = Θ(n)，T_p = Θ(n³/p + n)；p = n² 时 T = Θ(n)，加速比上界 n²。
伪代码：
  for k in 0..n-1:
      barrier_begin(k)                      // 层 k−1 的全部写入对层 k 可见
      parallel for i in 0..n-1 (按行块分给 p 个执行者):
          if i == k: continue
          dik  = d[i][k]                    // 行 i 私有，无跨执行者读
          rowK = d[k]                       // 只读，轮内不可写（不变量 I_k）
          for j in 0..n-1:
              d[i][j] = min(d[i][j], dik + rowK[j])
      barrier_end(k)
屏障数 = n；每次屏障代价 O(p)（中心化）或 O(log p)（树形），并伴随 cache 一致性流量与 NUMA 跨节点往返。

3) 真正卡住的是带宽而非 FLOPs
第 k 轮对 n² 个元素各做一次松弛：读 d[i][k]、d[k][j]、d[i][j]，写 d[i][j]。double 下 32 B / 1 次 min-plus，算术强度 ≈ 1/32 op·B⁻¹，属 BLAS-2（秩 1 更新）型，任何现代 CPU/GPU 上都是纯带宽受限。
n=4096：操作数 ≈ 6.9e10，全局访存 ≈ 2.2 TB；100 GB/s 下约 22 s，而同量级操作在 100 Gop/s 下仅约 0.7 s——差一个数量级以上。加核无效，降流量/提带宽才有效。

4) 分块（blocked / tiled）FW：同时压缩屏障数与访存
以 b×b 分块，共 n/b 个 pivot 块，每个 pivot 轮三阶段：
  Phase 1（串行）：对 pivot 块 (K,K) 内部做 b 轮 FW，O(b³) 工作，数据驻留 cache / shared memory
  barrier
  Phase 2（并行）：更新行带 (K,*) 与列带 (*,K)，共 2(n/b − 1) 个块，均以 pivot 块的行/列为输入
  barrier
  Phase 3（并行）：其余块 D[I][J] ⊕= D[I][K] ⊗ D[K][J]（块级 min-plus 外积）
  barrier
屏障数 n → 3n/b；全局访存 Θ(n³) → Θ(n³/b)（b=64 时 2.2 TB → ~34 GB，与 FLOP 时间同量级）。
Phase 3 无需加锁的依据是不变量 I_k 的块级推广：写集 {(I,J) : I≠K, J≠K} 与读集 {(I,K)} ∪ {(K,J)} 不相交——这正是必须分三阶段、而不能以某个 pivot 块一次完成的原因。

5) 与前端已有概念的对照
- 第 k 轮 ≡ 一次 commit：轮内 n² 个更新可任意并行/乱序，但整轮结果必须在下一轮开始前对全体可见；增加 worker 只压缩单轮时间，不减少轮数。
- n 个屏障 ≡ n 次 join。浏览器中只能在 worker 内用 SharedArrayBuffer + Atomics.wait/notify 实现阻塞式屏障（主线程自旋会阻塞事件循环并导致页面无法响应），这直接决定了浏览器内 FW 的弱扩展性。
- 跨 k 并行必须同时持有层 k−1 与层 k ⇒ 需要展开 k 维或双缓冲，与 React 的 current / workInProgress 双树动机同构：一个稳定可读快照 + 一个可写下一状态。
- 与 BFS frontier 并行对照：两者都是沿层并行，但 BFS 层宽不定且需原子去重；FW 每层固定 n²、写集互斥，并行结构更干净，因此瓶颈更纯粹地落在同步与带宽上。

### 3. 基础代码与实战验证
```text
const INF = Number.POSITIVE_INFINITY;

// (A) 原地滚动数组版：空间 O(n^2)，等价于在层 k−1 上覆写得到层 k
function fwInPlace(w) {
  const n = w.length;
  const d = w.map(r => r.slice());
  let rounds = 0, ops = 0;
  for (let k = 0; k < n; k++) {              // 外层次序 = n 个全局同步点，这一维不可并行
    rounds++;
    const rowK = d[k];                       // I_k：轮 k 内行 k 只读（写行 k 的执行者是 i==k，被跳过）
    for (let i = 0; i < n; i++) {            // 该维按行切片交给 p 个执行者：读集 = 行 i ∪ 行 k
      if (i === k) continue;
      const dik = d[i][k];                   // 属于行 i，只有行 i 读写 ⇒ 与行 i 的写同属一个所有者
      if (dik === INF) continue;             // 不可达剪枝：整行跳过，不破坏与分层实现的等价性
      const rowI = d[i];
      for (let j = 0; j < n; j++) {
        const alt = dik + rowK[j];           // 3 读 1 写 ⇒ 算术强度 ≈ 1 min-plus / 32 B（double）
        if (alt < rowI[j]) rowI[j] = alt;    // 写集 = 行 i，与其他行的执行者不相交 ⇒ 轮内无写冲突
        ops++;
      }
    }
  }
  return { d, rounds, ops };
}

// (B) 分层参照实现：严格只读 prev，天然可并行，用于验证 (A) 的滚动数组等价性
function fwLayered(w) {
  const n = w.length;
  let prev = w.map(r => r.slice());
  for (let k = 0; k < n; k++) {
    const cur = prev.map(r => r.slice());    // 层 k 写缓冲：与层 k−1 的快照分离（双缓冲）
    for (let i = 0; i < n; i++)
      for (let j = 0; j < n; j++) {
        const via = prev[i][k] + prev[k][j]; // 只读层 k−1，无读后写，故可整层并行
        cur[i][j] = via < prev[i][j] ? via : prev[i][j];
      }
    prev = cur;                              // 一次屏障：整层原子可见
  }
  return prev;
}

// 随机图（含负权、排除 i==j 以保证无负环）上比对两种实现
function randGraph(n, p, maxW) {
  const d = Array.from({ length: n }, (_, i) => Array.from({ length: n }, (_, j) => (i === j ? 0 : INF)));
  for (let i = 0; i < n; i++)
    for (let j = 0; j < n; j++)
      if (i !== j && Math.random() < p) d[i][j] = Math.floor(Math.random() * (2 * maxW + 1)) - maxW;
  return d;
}
const eq = (a, b) => a.every((r, i) => r.every((v, j) => v === b[i][j]));
for (let t = 0; t < 200; t++) {
  const g = randGraph(7, 0.5, 4);
  if (!eq(fwInPlace(g).d, fwLayered(g))) throw new Error('mismatch'); // 全部通过：原地 ≡ 分层
}

// (C) 错误并行化示范：按「列」划分给两个执行者，两种交错顺序给出不同结果
function fwRoundColumnSplit(d, k, order) {
  const rowK = d[k];
  const worker = (j) => {                    // 执行者只拥有列 j
    for (let i = 0; i < d.length; i++) {
      if (i === k) continue;
      const dik = d[i][k];                   // 读列 k，而列 k 由另一个执行者写 ⇒ 真实数据竞争
      const alt = dik + rowK[j];
      if (alt < d[i][j]) d[i][j] = alt;
    }
  };
  (order === 'A-first' ? [0, 1] : [1, 0]).forEach(worker);
  return d;
}
{
  const g = [[0, 1], [-2, 0]];
  fwInPlace(g);                              // 跑完 k=0：d[1][1] = -1，已存在负环，d[k][k] < 0
  const a = fwRoundColumnSplit([[0, 1], [-2, -1]], 1, 'A-first'); // a[0][0] = -1
  const b = fwRoundColumnSplit([[0, 1], [-2, -1]], 1, 'B-first'); // b[0][0] = -2
  console.log(a[0][0], b[0][0]);             // 同一轮、同一输入，结果依赖执行顺序 ⇒ 违反 I_k
}

// 负环判据：跑满 n 轮后存在 d[i][i] < 0；注意 (A)(B) 在负环下仍逐元素相等，
// 因为行 i 只读自己的 k 列与行 k 且读后写，与分层实现同构——负环破坏的是「最短路有定义」，不是原地语义。
```

### 4. 常见误区与进阶思考
误区一：「内层 n² 完全独立 ⇒ 可像矩阵乘一样随核数线性扩展。」实际受三重约束：(a) span = Θ(n) 的串行链，p = n² 时加速比上界也仅 n²、时间不可能低于 Θ(n)；(b) 每轮一次全局屏障、共 n 次，同步开销与一致性流量随 p 上升，正确度量是「每轮同步成本 / (n²·t_op)」的比值，n 只有数百量级时串行更快；(c) 算术强度 ~1/32 op·B⁻¹ 的 BLAS-2 访存模式，加核先撞带宽墙。优化方向是分块降流量与降屏障数（3n/b），不是堆核。

误区二：「只要每个 (i,j) 只被一个线程写，原地并行就安全。」真正的充分条件是读集不变量 I_k：写集必须与「被他人读取的共享部分」（行 k、块列 (I,K)、块行 (K,J)）不相交。按列划分、或沿 i+j+k 等值面做 wavefront 跨轮流水都会破坏它；wavefront 的代价是必须放弃滚动数组（展开 k 维，O(n³) 空间）或引入版本号/双缓冲，空间与带宽开销通常超过省下的屏障。补充陷阱：即使 d[k][k]==0 使对列 k 的写退化为「写同值」，在 C++/Java/Go 内存模型下非原子并发读写仍构成 data race（UB，编译器可假定无竞争而合并/重排可见性）；必须靠所有权划分或原子操作在结构上消灭竞争，而不能依赖「值恰好没变」。

进阶思考题：给定 p = n² 个执行者与共享内存，请论证为何不能用 wavefront（沿 k+i+j 或 i+j 等值面调度）在保持 O(n²) 空间、原地语义的前提下把屏障数降到 O(1)；并说明分块方案把屏障数降到 3n/b 后，Phase 3 的读写块集合为何天然不相交、因而不需要双缓冲。（提示：把 (k,i,j) 展成三维依赖图，分析层 k 的行 k / 列 k 在交错波前下会被哪些更晚的波前写入；再把不变量 I_k 推广到块级，检查写集 {(I,J): I≠K, J≠K} 与读集 {(I,K)} ∪ {(K,J)} 的相交性。）
