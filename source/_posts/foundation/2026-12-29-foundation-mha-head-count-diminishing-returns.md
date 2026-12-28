---
title: "每日基础技术总结 · 2026-12-29 · Multi-Head Attention 中 Head 数量的增加并非总是带来性能提升的原因"
date: 2026-12-29 07:02:32
categories: [技术分享]
tags: ["技术分享", "AI 开发基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-29 · Multi-Head Attention 中 Head 数量的增加并非总是带来性能提升的原因

## 📚 今日主题

> **Multi-Head Attention 中 Head 数量的增加并非总是带来性能提升的原因**（AI 开发基础）

### 1. 核心概念速览
## 1. 定义与形式

Scaled Dot-Product Attention：

Attention(Q, K, V) = softmax(QKᵀ / √d_k) · V

Multi-Head Attention（头数 h，残差流宽度 d_model，d_k = d_v = d_model / h）：

head_i = Attention(X·W_i^Q, X·W_i^K, X·W_i^V)
MHA(X) = Concat(head_1, …, head_h) · W^O

其中 W_i^Q, W_i^K ∈ ℝ^(d_model×d_k)，W_i^V ∈ ℝ^(d_model×d_v)，W^O ∈ ℝ^(d_model×d_model)。

## 2. 本质

在 d_model 与参数预算固定的前提下，h 不是容量调节参数，而是“子空间划分粒度调节参数”：

- X 的 d_model 个通道被切成 h 组互不重叠的 d_k 维子空间；
- 每个子空间内独立定义一套双线性相似度（内积度量）与独立的值聚合；
- W^O 做跨头线性混合，把 h 个子空间的输出重新投影回 d_model。

多头引入的是“相似度度量的多样性”（多种关系模式并行建模），而非模型容量。Q/K/V/O 参数量合计 4·d_model²，与 h 无关；注意力主项 FLOPs 为 O(n²·d_model)，同样与 h 无关。换言之：h 改变的是“怎么切”，不是“有多少”。

## 3. 它解决什么问题

单头注意力只能用一套内积度量刻画“任意两个位置的相关性”，而自然语言/视觉中的关系是多类型并存的（位置邻近、句法依存、指代共指、稀有词复制、局部与长程）。多头通过划分子空间，让不同子空间承载不同类型的关系模式，输出端再线性混合——这是“用多个低维度量逼近一个高维多关系空间”的参数高效方案。

## 4. 为什么 h 增大不总带来提升（一句话）

h ↑ ⇔ d_k = d_model / h ↓。多样性的边际收益递减（任务所需的独立关系模式数量有限、头间冗余与梯度噪声上升），而每个头的表达自由度（秩上限、独占参数量、梯度信噪比）与硬件利用率同步下降，越过临界点后负收益主导。

## 5. 在体系中的位置

- Transformer block 的两大计算原语之一（另一个是 FFN），是 LLM / 多模态模型的骨架；
- h、d_k、d_model 直接决定张量并行的切分方式（按 head 切 QKV 与 W^O）、KV cache 布局、all-reduce 通信量，是训练与推理系统的关键超参；
- MQA / GQA / MLA 的本质就是“解耦 Q 头数与 KV 头数”，不理解 head 的语义就无法理解这些推理优化的取舍；
- head 剪枝（Michel et al. 2019《Are Sixteen Heads Really Better than One?》、Voita et al. 2019）是关于“参数冗余”最干净的实证案例之一。

### 2. 底层原理剖析
## 1. 前向过程的精确分解

    for layer:
        X ∈ ℝ^(n × d_model)
        for i in 1..h:
            Q_i = X · W_i^Q          # n × d_k,  d_k = d_model / h
            K_i = X · W_i^K          # n × d_k
            V_i = X · W_i^V          # n × d_k
            S_i = Q_i · K_iᵀ / √d_k  # n × n,   rank(S_i) ≤ min(n, d_k)
            A_i = softmax_row(S_i)   # 每行独立归一化，行和为 1
            H_i = A_i · V_i          # n × d_k
        Y = [H_1 | H_2 | … | H_h] · W^O   # n × d_model

关键点：W^O 是按列分块的，Y = Σ_i H_i · W^O_i，即 h 个“秩 ≤ min(n, d_k) 的注意力贡献”线性叠加。

## 2. 秩约束：d_k 是每个头的表达力硬上界

rank(S_i) ≤ min(n, d_k)；rank(H_i) ≤ min(n, d_k)；rank(Y) ≤ min(n, d_model)，后者与 h 无关。

所以 h 的作用是把“一个秩上限为 d_model 的注意力运算”拆成“h 个秩上限为 d_k 的注意力运算之和”。LLM 训练中 n（2k~128k）远大于 d_k（通常 64~128），因此约束恒为 rank(S_i) ≤ d_k 且随 h 反比收紧：单头能表达的关系函数族急剧缩小，而整体上界不变——这是纯粹的 re-parameterization，不是加容量。

## 3. 集成视角：bias–variance trade-off

每个头是一个容量 ∝ d_k 的弱学习器。h ↑：混合降低方差（更稳），同时抬高偏差（单头容量不足）。收益在 h ≈ 任务所需独立模式数附近饱和，再增加就只剩偏差与优化噪声。

## 4. 优化动力学：梯度信噪比与头坍缩

∂L/∂H_i 只经由 W^O 的第 i 个列块回流，单头梯度信号维度 ∝ d_k。h ↑ 时单头信号减弱，但 batch 内随机性带来的梯度噪声不随之减小 → 信噪比下降。更关键的是：头与头之间没有任何正交性约束，W^O 的线性混合允许它们互相补偿，训练动力学天然倾向于让多个头收敛到近似相同的模式（head redundancy / representation collapse）——这正是“剪掉大部分头不掉点”的机制根源。

## 5. 温度解耦：1/√d_k 排除了一个常见误解

logits 方差 ≈ d_k（q、k 各分量近似独立、单位方差），除以 √d_k 后归一到 O(1)，故“注意力锐度”与 h 解耦。“头多了注意力变糊”不是性能下降主因；主因是秩与容量（可用第 3 节代码验证：平均熵不随 h 单调变化，而 rank(logits) 被 d_k 直接封顶）。

## 6. 工程实现层

- FLOPs 与 h 近似无关，但 head_dim 过小（通常 < 32）会打不满 Tensor Core 的 tile、抬高 kernel launch 与访存占比，wall-clock 反而变慢；
- 张量并行按 head 切分，h 决定切分粒度与 all-reduce 频率；
- decode 阶段 KV cache 体积 ∝ num_kv_heads × d_head，这是 MQA/GQA 的真正动机（显存与带宽，而非表达力）。

## 7. 与前端已有概念的对比

- Web Worker vs head：Worker 数量对应真实独立的核，加 Worker 是扩容，吞吐近似线性；head 不持有独立算力与独立参数预算，它是划分，总参数与总 FLOPs 恒定。把 h++ 当作 worker++ 是最典型的错误类比。
- 数组分块并行 map vs 多头：把长度 N 的数组切成 h 段并行 map，总工作量不变，但每段过短时调度/同步开销占比上升、SIMD 利用率下降。对应到 MHA，就是 d_k 过小时的 kernel 低效与秩下降。
- TS interface / Java interface vs 多头：Java 的 interface 是名义子类型，实现关系显式声明并被编译器强制校验，多个实现必须各自满足契约；TS 的 interface 是结构化类型，编译期擦除、无运行时实体，两个类型只要结构兼容就“意外地”实现同一契约（accidental conformance）。MHA 的 h 个头更像 TS 的接口：只存在结构上的拼接（Concat + W^O），没有任何显式契约（正交性 / 多样性约束）规定“你必须学不同的东西”，loss 也绝不会因为两个头学到同一模式而报错。冗余因此可以合法存在——这是“多头 ≠ 多头都有用”的类型系统级解释。

## 8. 实测锚点

现代 LLM 普遍把 head_dim 钉在 64~128，并让 h 随 d_model 同步放大（GPT-3 175B：d_model=12288, h=96, d_k=128；Llama-2 7B：d_model=4096, h=32, d_k=128）。工程含义：加头必须伴随加宽，否则就是用秩换头数。

### 3. 基础代码与实战验证
```text
纯 NumPy 验证：固定 d_model 与 n，扫描 h，观察参数量、logits 秩、注意力熵、输出秩四者的行为。

    import numpy as np

    def softmax(x):
        # 沿最后一维逐行归一化：每行是一个 query 对全部 key 的权重分布，行和为 1
        x = x - x.max(axis=-1, keepdims=True)   # 减行最大值仅为数值稳定，不改变 softmax 结果
        e = np.exp(x)
        return e / e.sum(axis=-1, keepdims=True)

    n, d_model = 32, 64                         # n = 序列长度；d_model = 残差流宽度，全程固定
    rng = np.random.default_rng(0)
    X = rng.normal(size=(n, d_model))           # 模拟某一层 LayerNorm 之后的隐藏状态

    print(' h  d_k  total_params  per_head_params  rank(logits)  mean_entropy  rank(Y)')

    for h in [1, 2, 4, 8, 16, 32, 64]:
        d_k = d_model // h                      # 核心约束：d_k 与 h 成反比，d_model 不动
        # 所有投影矩阵统一按 1/sqrt(d_model) 缩放，保证 Q/K 的元素量级不随 h 漂移
        Wq = rng.normal(0, 1 / np.sqrt(d_model), (d_model, d_model))
        Wk = rng.normal(0, 1 / np.sqrt(d_model), (d_model, d_model))
        Wv = rng.normal(0, 1 / np.sqrt(d_model), (d_model, d_model))
        Wo = rng.normal(0, 1 / np.sqrt(d_model), (d_model, d_model))

        # (n, d_model) -> (h, n, d_k)：这次 reshape 就是多头的物理本体——
        # 把 d_model 个通道切成 h 组，而不是复制出 h 份独立算力
        Q = (X @ Wq).reshape(n, h, d_k).transpose(1, 0, 2)
        K = (X @ Wk).reshape(n, h, d_k).transpose(1, 0, 2)
        V = (X @ Wv).reshape(n, h, d_k).transpose(1, 0, 2)

        # 各头独立的双线性打分；1/sqrt(d_k) 把 logits 尺度归一到 O(1)，与 h 解耦
        logits = Q @ K.transpose(0, 2, 1) / np.sqrt(d_k)   # (h, n, n)
        A = softmax(logits)                                 # (h, n, n)

        # Concat + W_O：跨头线性混合，把 h 个子空间重新汇入 d_model 维残差流
        Y = (A @ V).transpose(1, 0, 2).reshape(n, d_model) @ Wo

        r_log = max(np.linalg.matrix_rank(logits[i]) for i in range(h))  # 理论值 min(n, d_k)
        ent = float(np.mean(-(A * np.log(A + 1e-12)).sum(-1)))          # 每行注意力熵的均值
        r_y = np.linalg.matrix_rank(Y)                                   # 理论值 min(n, d_model)

        total = 4 * d_model * d_model    # Wq/Wk/Wv/Wo 各 d_model² 个标量，与 h 无关
        per_head = 4 * d_model * d_k     # 单头独占参数，随 h 反比衰减
        print(f'{h:>3} {d_k:>4} {total:>13} {per_head:>16} {r_log:>13} {ent:>13.3f} {r_y:>8}')

输出解读（可直接对照理论值）：

1. total_params 恒为 4·64² = 16384 —— 加头不加参数，纯粹是划分。
2. rank(logits) 依次为 32, 32, 16, 8, 4, 2, 1：h ≤ d_model/n = 2 时被 n 封顶，此后被 d_k 直接封顶并线性下降 —— 单头可表达的关系函数族随 h 收缩。
3. mean_entropy 稳定在 ln(n) 量级附近且无单调趋势 —— 证明 1/√d_k 已把注意力锐度与 h 解耦，“变糊”不是掉点主因。
4. rank(Y) 恒为 min(n, d_model) = 32 —— 整体表达上界与 h 无关，h 只改变分解粒度。
5. 该实验用的是随机初始化，头间相似度接近 0；真实的头冗余（多个头学到近似同一模式）是训练动力学产物，需在训练后对 A_i 做两两余弦/JS 散度统计才能观测。
```

### 4. 常见误区与进阶思考
## 误区一：把多头当作并行扩容，认为 h 越大模型越强

错误推理链：head 是并行分支 → 加 head 等于加算力/加模型 → h 越大越好。

纠正：固定 d_model 时，h 是划分参数而非容量参数，总参数恒定，而单头容量 ∝ d_k = d_model/h 反比衰减。只有当 d_k 仍大于“任务所需单个关系模式的复杂度”、且 n ≤ d_k 时，增加头才是纯收益。这也解释了工程事实：LLM 中把 head_dim 固定在 64~128 并让 h 随 d_model 同步放大，而不是固定 d_model 硬堆头。

## 误区二：用注意力热力图“看起来不同”论证每个头都不可替代

纠正：分布差异不等于功能必要性。要证明冗余必须做消融：对每个头做一阶泰勒近似的重要性打分或直接 mask，再测下游指标（Michel et al. 2019 用一阶近似 + 小样本估计，剪掉大部分头 loss 几乎不变；Voita et al. 2019 发现只有位置头、句法头、稀有词头等少数关键头单剪即崩）。附带注意：小样本重要性估计方差极大，排序不稳定，必须用足够样本才能把“关键头”与“偶然头”分开——这一点与前端做性能剖析时“采样不足导致火焰图误判”同构。

## 进阶思考题

设某层已训练完成，h = 8、d_k = 64、d_model = 512。现将 8 个头“合并”为 1 个头（h = 1, d_k = 512），取 W^Q = [W_1^Q | W_2^Q | … | W_8^Q] ∈ ℝ^(512×512)（按列分块拼接），W^K、W^V 同理，并沿用同一个 W^O。请回答：

(a) 合并后的单头 logits 矩阵 S′ 与原 8 头 {S_i} 的精确关系式是什么？（注意 1/√d_k 缩放因子在合并前后不同）
(b) 为什么 softmax(S′) 不等于各头 softmax(S_i) 的加权平均？差异项的来源是什么？请从“各头能否独立控制注意力总量（mass）”的角度解释——这恰恰是多头存在的一个真实作用。
(c) 在什么条件下，合并后的注意力输出与原 8 头输出完全等价？该条件在实际训练中出现的概率有多大？

提示方向：softmax 的 log-sum-exp 形式使分母在合并后被所有头共享，破坏了每个头独立分配注意力质量的自由度；等价性只会在各头 logits 相差逐行常数偏移时成立，而这要求各头投影矩阵退化。
