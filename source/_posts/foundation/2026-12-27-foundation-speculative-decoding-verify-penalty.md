---
title: "每日基础技术总结 · 2026-12-27 · Speculative Decoding（投机解码）中草稿模型校验失败的吞吐量惩罚"
date: 2026-12-27 07:01:48
categories: [技术分享]
tags: ["技术分享", "AI 开发基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-27 · Speculative Decoding（投机解码）中草稿模型校验失败的吞吐量惩罚

## 📚 今日主题

> **Speculative Decoding（投机解码）中草稿模型校验失败的吞吐量惩罚**（AI 开发基础）

### 1. 核心概念速览
## 核心概念速览

**定义**：投机解码（Speculative Decoding）是在**不改变目标模型输出分布**的前提下，把自回归解码的「每步 1 token」串行链，重构为「草稿模型串行出 γ 个候选 + 目标模型一次并行校验 γ+1 个位置」的解码策略。校验采用修正拒绝采样（modified rejection sampling）：对草稿第 i 个 token x_i，以 min(1, p(x_i)/q(x_i)) 的概率接受；在首个拒绝位置，从归一化后的残差分布 (p−q)+ 中重采样 1 个 token 并终止本轮，其后所有草稿全部丢弃；如果 γ 个草稿全部通过，则由目标模型在位置 γ+1 额外产出一个 bonus token。

**它解决什么问题**：LLM 自回归解码在 batch=1、低并发场景下属于**内存带宽受限（memory-bound）**：每生成 1 个 token 都要把全部权重从 HBM 读一遍，SM 算力大量闲置。投机解码用闲置算力并行校验多个候选 token，把一次权重读取摊薄到多个 token 上，从而降低 TPOT。

**它引入什么代价（即本知识点）**：校验失败时，目标模型已经为 γ+1 个位置付出了前向计算，却只产出 1 个有效 token；被丢弃位置对应的 KV 必须从 cache 中截断回滚，而**已消耗的算力无法回收**。在 compute-bound 区间，这就是实打实的 FLOPs 与 token 槽位浪费；吞吐惩罚随 γ 线性放大、随接受率 α 下降而恶化。

**在体系中的位置**：属于推理系统层的**解码策略**优化，与 KV Cache 管理（PagedAttention）、连续批处理（continuous batching）、量化、算子融合同层；它不改模型结构、不改训练，只改 serving 的调度协议与采样协议。掌握它，本质上是掌握**延迟指标与吞吐指标在不同资源约束下的相互转换**，这是从「会调 API」到「能做推理容量规划」的分水岭。

### 2. 底层原理剖析
## 底层原理剖析

### 单轮迭代的控制流

```
speculative_round(prefix, gamma):
    # 阶段 1：草稿（γ 次串行小模型前向，每次只出 1 token，存在真实串行依赖）
    draft = []
    for i in 1..gamma:
        x ~ q(· | prefix, draft);  draft.append(x)

    # 阶段 2：并行校验（1 次目标模型前向，一次吐出 γ+1 组分布 p_1..p_{γ+1}）
    p = target_forward(prefix ++ draft)          # KV 先全部写入
    kv_target.commit(len(prefix) + gamma + 1)

    for i in 1..gamma:
        r ~ U(0,1)
        if r < min(1, p_i(draft[i]) / q_i(draft[i])):
            n += 1                               # 接受，KV 保留
        else:
            y ~ normalize((p_i - q_i)+)          # 修正采样：保证边缘分布仍严格等于 p
            kv_target.truncate(len(prefix) + n + 1)   # 回滚 i..γ 位置的 KV
            return prefix ++ draft[0:n] ++ [y]   # 本轮产出 n+1 个 token

    y ~ p_{γ+1}(·)                               # 全接受：白送 1 个 bonus token
    return prefix ++ draft ++ [y]                # 本轮产出 γ+1 个 token
```

### 定量模型

逐 token 接受率 α = Σ_x min(p(x), q(x)) = 1 − TV(p, q)（TV 为全变差距离）。由于各位置独立检验，第 i 位是首个拒绝的概率为 α^(i−1)(1−α)。

**单轮期望产出**：E[T] = Σ_{i=0}^{γ} α^i = (1 − α^(γ+1)) / (1 − α)

**单轮成本**（以「目标模型单 token 前向」为单位，c = 草稿模型单 token 成本 / 目标模型单 token 成本）：
- memory-bound（低 batch、权重读取主导）：C ≈ 1 + γ·c，因为校验 γ+1 个位置与解码 1 个 token 的墙钟时间接近同阶；
- compute-bound（大 batch、算力饱和）：C ≈ γ + 1，校验的每个位置都真实占满算力槽位。

**吞吐比** S(γ) = E[T] / C。取 α=0.725、c=0.1：

| γ | E[T] | 首轮即失败占比 | 被丢弃位置/轮 | S(memory-bound) | S(compute-bound) |
|---|---|---|---|---|---|
| 1 | 1.725 | 27.5% | 0.275 | 1.57 | 0.86 |
| 2 | 2.251 | 27.5% | 0.749 | 1.88 | 0.75 |
| 3 | 2.631 | 27.5% | 1.369 | 2.02 | 0.66 |
| 4 | 2.908 | 27.5% | 2.092 | **2.08** | 0.58 |
| 6 | 3.253 | 27.5% | 2.747 | 2.03 | 0.47 |
| 10 | 3.490 | 27.5% | 3.510 | 1.75 | 0.32 |

关键结论：memory-bound 区间 S 关于 γ 存在内部极值（此处 γ≈4）；compute-bound 区间 S 随 γ **单调下降**，α 再高也无法抵偿 1/(γ+1) 的槽位放大效应。γ=4 时，校验阶段有 (γ+1) − E[T] = 2.09 个位置的算力**产出的是被丢弃的 token**，占 41.8%。

### 惩罚的三层来源

1. **FLOPs 层**：被丢弃位置的矩阵乘已经执行，无法撤回。
2. **KV Cache 层**：写入的 KV 是真实显存带宽开销；truncate 本身是 O(1) 的 block table 索引截断，但带宽已花掉。
3. **Batch 调度层（最容易被忽略）**：连续批处理中，每条序列的 γ+1 个位置各自占据一个 token 槽位。被丢弃的槽位**不能**自动回填给其他序列（除非调度器支持 token-level 抢占与重排），于是惩罚从「单序列损失」放大为「全局吞吐损失」。

### 与前端/系统已有概念的对比

- **CPU 分支预测失败 → 流水线冲刷**：结构上高度类似。γ 相当于投机窗口或流水线深度，α 相当于预测准确率，代价相当于冲刷深度；E[IPC] 的推导形式与这里的 E[tokens/step] 相同。差异在于：硅片的预测器成本趋近于零，而草稿模型是一个真实的神经网络前向，c 不为 0，且草稿阶段是 γ 次**串行**前向，每次都有 kernel launch 与访存延迟，小模型时这部分固定开销经常吞掉收益。
- **乐观更新（Optimistic UI）+ 回滚**：语义上是同一类「先假设成功、失败再回滚」的协议。但前端回滚的代价近似 O(1)（一次 DOM diff 重渲染），且失败只影响本用户；投机解码的回滚要丢弃已计算的 FLOPs 与 KV，代价随 γ 线性增长，且通过 batch 共享对其他请求产生**拥塞外部性**。
- **资源预取（prefetch）**：命中节省一次 RTT，未命中浪费带宽，同构。但预取的浪费是网络带宽（可通过多路复用隔离），投机解码的浪费是 GPU 算力（批内零隔离）。

### 3. 基础代码与实战验证
```python
import random

# 目标模型 p 与草稿模型 q 在同一词表（V=8）上的单 token 分布
P = [0.30, 0.20, 0.15, 0.12, 0.10, 0.06, 0.04, 0.03]
Q = [0.125] * 8      # 故意偏离 p：alpha = sum(min(p,q)) = 0.725

def draw(dist, rng):
    # 逆变换采样：O(V)，一次 U(0,1) 即确定 token
    u, acc = rng.random(), 0.0
    for i, w in enumerate(dist):
        acc += w
        if u < acc:
            return i
    return len(dist) - 1

def round_once(gamma, rng):
    # 阶段 1：草稿模型串行前向 gamma 次（此处用独立同分布近似，保留逐位置接受率结构）
    drafted = [draw(Q, rng) for _ in range(gamma)]

    # 阶段 2：目标模型一次并行前向，逐位置做修正拒绝采样
    for i, x in enumerate(drafted):
        # 位置 i 的接受概率 = min(1, p(x)/q(x))，逐位置独立的伯努利检验
        if rng.random() < min(1.0, P[x] / Q[x]):
            continue
        # 首个拒绝位置：从残差 (p-q)+ 归一化后重采样，保证输出边缘分布严格等于 p
        resid = [max(0.0, P[j] - Q[j]) for j in range(8)]
        s = sum(resid)
        draw([v / s for v in resid], rng) if s > 1e-12 else draw(P, rng)
        # 产出 i+1 个 token；但目标模型已为 gamma+1 个位置付过算力，i..gamma-1 号位置被丢弃
        return i + 1, gamma - i
    # 全部通过：gamma 个草稿 + 位置 gamma+1 的 bonus token
    return gamma + 1, 0

def bench(gamma, iters=200000, c=0.1, seed=42):
    rng = random.Random(seed)
    emitted = wasted = first_fail = 0
    for _ in range(iters):
        e, w = round_once(gamma, rng)
        emitted += e
        wasted += w
        if e == 1:
            first_fail += 1
    per_round = emitted / iters                       # 每轮平均有效产出 token 数
    # memory-bound：verify 一次前向约等于读一遍权重，成本≈1；草稿成本≈gamma*c
    s_mem = per_round / (1 + gamma * c)
    # compute-bound：verify 的每个位置都占满算力槽位，成本≈gamma+1
    s_comp = per_round / (gamma + 1)
    print(f'gamma={gamma:2d} 产出/轮={per_round:5.3f} 首轮即失败={first_fail/iters:5.1%} '
          f'浪费位置/轮={wasted/iters:5.3f} S_mem={s_mem:5.3f} S_compute={s_comp:5.3f}')

for g in (1, 2, 3, 4, 6, 8, 10):
    bench(g)

# 解析式对照：alpha = sum_x min(p,q) = 1 - TV(p,q)
alpha = sum(min(p, q) for p, q in zip(P, Q))
print('alpha =', round(alpha, 4),
      'E[T|gamma=4] =', round((1 - alpha ** 5) / (1 - alpha), 4))   # 期望 2.908
```

### 4. 常见误区与进阶思考
## 常见误区与进阶思考

### 误区一：把投机解码当作「无条件无损加速」

「不影响输出分布」是**正确性**性质，不等于「无条件提速」。它是典型的 compute-for-latency 交易：在 memory-bound（batch 小、串行依赖主导）区间，校验的 γ+1 个位置几乎不增加墙钟时间，收益为正；一旦进入 compute-bound（大 batch、算力饱和、或目标模型本身小到算力吃满），verify 的 γ+1 个位置会在 batch 内真实占据 γ+1 个 token 槽位，被丢弃位置的算力无法回填给其他序列，系统级吞吐按 1/(γ+1) 量级衰减。大量「投机解码提速 2x」的结论只在 batch≤4、短上下文、单请求基准下成立；线上高并发 serving 中，同一策略可能让 GPU tokens/s 反而下降。此外，草稿阶段是 γ 次**串行**前向，每次都有 kernel launch 与访存固定开销，当目标模型本身很小或 γ 很小时，这部分开销足以吞掉全部收益——收益不是由 α 单独决定的，而是由 α、γ、c 与 kernel 固定开销联合决定。

### 误区二：忽略「分布等价」的成立前提与 KV 回滚的精确性

校验失败后，若直接取目标模型在该位置的采样结果或 argmax，输出分布会被系统性带偏：直接采样 p、或用 argmax 替代，都会引入与 q 相关的偏差，前者改变了接受/拒绝的联合分布，后者更把随机解码退化为贪心。只有从归一化的 (p−q)+ 残差分布重采样，才能让最终 token 的边缘分布严格等于 p。另一处高频错误是 KV Cache 的截断粒度：必须精确 truncate 到「已接受前缀长度」这一位置（`len(prefix) + n`，再追加修正 token），草稿模型与目标模型两侧都要对齐；截断晚了会让后续位置在错误的 KV 上继续做注意力计算，产生难以复现的输出漂移。

### 进阶思考题

设连续批处理的 token 槽位预算固定为 B（每步可计算 B 个位置），有 N 条并发序列，第 i 条序列的逐 token 接受率为 α_i。若对序列 i 启用 γ_i，则该序列每步占用 (γ_i + 1) 个槽位、期望产出 (1 − α_i^(γ_i+1))/(1 − α_i) 个 token。

1. 请写出系统级 tokens/step 的目标函数，并证明它是关于 γ_i 的凹函数或在边界取极值。
2. 由此说明：为什么 compute-bound 区间的最优策略是「按序列自适应 γ（α 高的序列给大 γ，α 低的直接关闭投机、退回朴素解码）」，而不是「全局统一 γ」？
3. 进一步：如果调度器不支持 token-level 的槽位回收与重排，第 2 问的结论会发生什么变化？

真正理解这三点，才算掌握了「投机解码的吞吐惩罚」不是一个经验参数问题，而是一个带资源约束的联合优化问题。
