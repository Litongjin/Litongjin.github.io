---
title: "每日基础技术总结 · 2027-01-02 · 强连通分量（SCC）分解：Tarjan 算法中 Low-link 值的维护"
date: 2027-01-02 07:01:20
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2027-01-02 · 强连通分量（SCC）分解：Tarjan 算法中 Low-link 值的维护

## 📚 今日主题

> **强连通分量（SCC）分解：Tarjan 算法中 Low-link 值的维护**（算法与数据结构）

### 1. 核心概念速览
**定义**：有向图 G=(V,E) 中，强连通分量（SCC）是极大的顶点集合，集合内任意两个顶点 u、v 均存在 u→v 与 v→u 的有向路径。SCC 分解将顶点划分为若干等价类；把每个分量收缩为一个顶点后，得到无环的凝聚图（condensation DAG），后续才能安全进行拓扑排序、动态规划或分阶段调度。

**Tarjan 的本质**：用一次 DFS，同时维护发现时间 `dfn`、可回接的最早发现时间 `low`、候选栈 `S` 及 `onStack`。`low-link` 不是全图可达顶点中的最小编号，而是当前 DFS 活跃上下文中，能够证明若干顶点仍可能属于同一 SCC 的回接边界。当 `low[v]===dfn[v]` 时，v 是一个 SCC 的 DFS 根，栈顶到 v 的连续顶点段恰好构成该分量。

**体系位置与价值**：这是线性时间图分解、依赖环处理和图到 DAG 归约的基础算法，直接服务于 ESM 模块环分析、构建依赖调度、编译器程序分析、状态空间压缩及 2-SAT。专业工程师需要掌握的不只是模板，而是树边与非树边为何采用不同的 `low` 更新、为何只处理栈内顶点，以及根判定与出栈区间为何成立；这些不变式决定了迭代化、并行任务建模和大图工程实现是否正确。

### 2. 底层原理剖析
**1. 状态与局部转移**

- `dfn[v]`：v 的 DFS 发现序，首次访问时确定，之后不变。
- `low[v]`：初始为 `dfn[v]`；在以 v 为根的 DFS 子树内，根据树边回溯结果以及指向当前候选栈内顶点的非树边，维护可用于当前 SCC 判定的最早回接位置。
- `S`：保存已经发现、但尚未被划入某个已完成 SCC 的顶点。
- `onStack[v]`：区分“仍在当前 SCC 判定上下文中”与“所属 SCC 已经完成”。

处理顶点 v 的全部出边 (v,w) 时：

1. **w 未访问**：(v,w) 是树边。先执行 `dfs(w)`，再在 w 的后序位置执行 `low[v]=min(low[v],low[w])`。父节点继承的是子 DFS 子树整体的回接能力。
2. **w 已访问且 `onStack[w]`**：这是指向活跃 DFS 结构的非树边，执行 `low[v]=min(low[v],dfn[w])`。这里只采用边 v→w 明确建立的回接位置，不采用 `low[w]`。
3. **w 已访问且不在栈中**：w 所属 SCC 已经完成，忽略该边。单向边 v→w 不能提供 w 所在分量返回 v 的证据。

处理完所有出边后，若 `low[v]===dfn[v]`，说明 v 的未结算 DFS 子树不能回接到比 v 更早的活跃顶点。此时反复弹出 S，直到弹出 v；弹出的连续段就是一个 SCC。若 `low[v]<dfn[v]`，v 能到达某个更早的活跃祖先，而该祖先又能沿 DFS 树路径到达 v，因此 v 尚不能作为分量根被结算。

每个顶点只入栈、出栈一次，每条边只检查一次，因此时间复杂度为 **O(V+E)**，除图存储外的辅助空间为 **O(V)**。

**2. 与前端已有知识体系的对应及差异**

- ESM `import` 可建模为有向模块依赖图，SCC 是一组闭合的循环依赖模块；收缩后得到的 DAG 才具有拓扑序。但 SCC 只描述静态图结构，不直接等同于 Node.js 或浏览器对循环模块的具体求值顺序。
- 普通 JS/TS DFS 中的 `visited Set` 只解决重复遍历和可达性问题；它不能判断路径是否闭合，也不能确定 SCC 边界。Tarjan 增加的不是另一个访问标记，而是 `low` 的回接不变式与活跃栈生命周期。
- 算法候选栈 S 不等于 JS 递归调用栈。子调用 `dfs(w)` 返回后，只要 w 的 SCC 尚未闭合，w 仍保留在 S 中。生产环境处理超大图时，递归实现还可能触发调用栈溢出，需要显式 DFS 帧及后序事件。

### 3. 基础代码与实战验证
```text
function tarjanSCC(graph: number[][]): number[][] {
  const n = graph.length;
  const dfn = new Array<number>(n).fill(-1); // -1 表示尚未发现
  const low = new Array<number>(n).fill(0);
  const onStack = new Array<boolean>(n).fill(false);
  const stack: number[] = [];               // SCC 候选栈，不是递归调用栈
  const components: number[][] = [];
  let time = 0;

  function dfs(v: number): void {
    dfn[v] = low[v] = time++;               // 初始只能保证回接到自身
    stack.push(v);
    onStack[v] = true;

    for (const w of graph[v]) {
      if (dfn[w] === -1) {
        dfs(w);
        // 树边：子调用完成后，合并其子树整体的最早回接位置
        low[v] = Math.min(low[v], low[w]);
      } else if (onStack[w]) {
        // 非树边：仅使用 v→w 明确到达的发现序，不能使用 low[w]
        low[v] = Math.min(low[v], dfn[w]);
      }
      // 已访问但不在栈中的 w 属于已完成 SCC，直接忽略
    }

    if (low[v] === dfn[v]) {
      // v 无法回接到更早活跃顶点，栈顶至 v 的连续段构成一个 SCC
      const component: number[] = [];
      let w = -1;
      do {
        w = stack.pop()!;
        onStack[w] = false;                 // 该顶点的 SCC 归属已经封闭
        component.push(w);
      } while (w !== v);
      components.push(component);
    }
  }

  for (let v = 0; v < n; v++) {
    if (dfn[v] === -1) dfs(v);              // 覆盖非连通有向图
  }
  return components;
}

const graph = [
  [1],    // 0 → 1
  [2, 3], // 1 → 2，1 → 3
  [0],    // 2 → 0
  [4],    // 3 → 4
  [3]     // 4 → 3
];

console.log(JSON.stringify(tarjanSCC(graph)));

验证结果：[[4,3],[2,1,0]]。边 2→0 使 `low[2]=0`，随后通过树边回溯使 `low[1]`、`low[0]` 也变为 0，因此 0 最后作为根弹出 {0,1,2}。边 4→3 只使 `low[4]=3`，故 `low[3]===dfn[3]===3`，{3,4} 会先被独立弹出。分量及分量内部的输出顺序由 DFS 顺序决定，不应作为业务语义依赖。
```

### 4. 常见误区与进阶思考
1. **对所有已访问顶点统一使用 `low[w]`，或把 `visited` 当成 `onStack`。** 树边继承 `low[w]`，是因为父节点需要子 DFS 子树的整体回接结果；指向栈内顶点的非树边只证明当前顶点可以直接到达 w，标准更新应取 `dfn[w]`，不能把 w 的其他 DFS 分支信息无依据并入。已经出栈的顶点则属于已封闭 SCC，不能再参与当前分量合并。

2. **只输出根顶点，或把候选栈 S 等同于递归调用栈。** `low[v]===dfn[v]` 不是只标记 v，而是要求弹出 S 中直到 v 的整个连续段；子 DFS 返回也并不意味着对应顶点应立即出栈。改成迭代 DFS 时，还必须保存出边游标，并在子帧完成后执行父节点的 `low` 合并，不能在发现子节点时提前合并。

**进阶思考题**：严格证明：当 v 的所有出边处理完毕且 `low[v]===dfn[v]` 时，为什么 S 中从 v 到栈顶的每个顶点都与 v 互相可达，并且 v 所属 SCC 不会遗漏该区间之外的顶点？进一步指出：若非树边也改用 `low[w]`，会破坏该证明中的哪一条回接依据；若改为迭代 DFS，为什么树边的 `low` 合并必须绑定子帧的 post-order 事件？
