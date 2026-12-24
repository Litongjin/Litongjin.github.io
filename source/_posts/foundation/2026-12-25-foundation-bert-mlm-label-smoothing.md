---
title: "每日基础技术总结 · 2026-12-25 · BERT Masked Language Modeling 标签平滑（Label Smoothing）的改进效应"
date: 2026-12-25 07:01:59
categories: [技术分享]
tags: ["技术分享", "AI 开发基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-25 · BERT Masked Language Modeling 标签平滑（Label Smoothing）的改进效应

## 📚 今日主题

> **BERT Masked Language Modeling 标签平滑（Label Smoothing）的改进效应**（AI 开发基础）

### 1. 核心概念速览
## 核心概念速览

- MLM 形式化：给定上下文，模型在词表 V 上对 masked 位置输出 logits z，p = softmax(z)，真实 token 为 y。标准目标是 one-hot 交叉熵 L_CE = -log p_y。
- Label Smoothing：把硬目标 one-hot 改为软目标 q_y = 1-ε+ε/V，q_v = ε/V（v≠y）。损失为 L_LS = -Σ_v q_v log p_v = (1-ε)(-log p_y) + ε/V Σ_v (-log p_v)。
- 本质：在输出分布层面注入与均匀分布的混合先验，限制真实类概率上限，抑制 logits 无界增大，等价于交叉熵叠加一个带权熵正则项。
- 解决什么问题：硬标签使模型持续把真实类 logit 推高，导致过置信、概率校准差、泛化受损；LS 改变最优解和梯度场，使模型对非真实类保留最小概率质量。
- 体系位置：属于预训练目标函数层的正则化，与 dropout、weight decay 同属训练期约束，但作用于输出概率分布而非参数或激活。专业工程师必须掌握，因为损失函数直接决定表示几何、概率校准和预训练到下游微调的迁移行为。

### 2. 底层原理剖析
## 底层原理剖析

### 1. 梯度与最优解
对 softmax + 交叉熵，∂L/∂z_v = p_v - q_v。代入 LS 目标：
- 真实类梯度：p_y - (1-ε+ε/V)；
- 非真实类梯度：p_v - ε/V。
令梯度为零得驻点：p_y* = 1-ε+ε/V，p_v* = ε/V。因此真实类最大概率被硬性限制在 1-ε+ε/V；V 很大时约等于 1-ε。非真实类被均匀抬升到 ε/V，真实类 logit 与其余 logit 的差距被压缩，logits 范数增长受到约束。

### 2. MLM 的特殊性
MLM 的词表 V 通常为 3 万量级，且每个 batch 只有约 15% token 被 mask。uniform LS 的单类平滑质量 ε/V 极小，但总平滑质量仍为 ε。梯度中非真实类项 p_v - ε/V 会对全词表施加分散的负梯度，形成输出层上的均匀收缩效应。由于词频长尾严重，均匀平滑把相同目标质量分配给高频词和低频词，可能偏离语言先验；改进变体使用 q = (1-ε)onehot(y) + ε r，其中 r 为 unigram 频率或自适应分布，使非真实类梯度变为 p_v - ε r_v，按先验分配平滑质量。自适应 ε 可在训练早期增大平滑以稳定优化，后期减小以恢复判别性。

### 3. 机制伪代码
for each masked position:
  z = model(context)              # [V]
  p = softmax(z)
  q = (1-ε) * onehot(y) + ε/V * 1
  L += -Σ_v q_v log p_v
  ∂L/∂z_v = p_v - q_v
更新参数，使 p 逼近 q，而不是逼近 one-hot。

### 4. 与前端概念对比
one-hot 目标类似 TypeScript 的 literal union / discriminated union：标签在类型层是单一精确分支，匹配失败即错误；soft label 类似把分支选择变成概率分布，允许其他分支携带低概率质量。差异在于：TS 类型约束是静态、离散、不可微的；label smoothing 是训练期连续可微的目标分布变换，直接改变梯度场与最优 logits。交叉熵类似运行时按概率匹配分支，LS 相当于在匹配目标中注入一个均匀或先验先验。

### 3. 基础代码与实战验证
```text
import numpy as np

def mlm_label_smoothing(logits, y, eps):
    # logits: 长度为 V 的实数向量；y: 真实 token 下标；eps: 平滑系数
    V = logits.shape[0]
    z = logits - np.max(logits)          # 数值稳定：减去最大 logit，不改变 softmax
    p = np.exp(z)
    p = p / np.sum(p)                    # p = softmax(logits)
    q = np.full(V, eps / V)              # 非真实类目标质量：eps/V
    q[y] += 1.0 - eps                    # 真实类目标质量：1-eps+eps/V
    loss = -np.sum(q * np.log(p + 1e-12))# 交叉熵 H(q,p)，等价于 (1-eps)CE + eps/V * sum(-log p_v)
    grad = p - q                         # softmax+交叉熵对 logits 的梯度
    return loss, grad, p, q

V = 5
eps = 0.1
y = 2
q = np.full(V, eps / V)
q[y] += 1.0 - eps
logits = np.log(q)                       # 构造使 softmax(logits)=q 的 logits，即最优解
loss, grad, p, q2 = mlm_label_smoothing(logits, y, eps)
print('p_y=', p[y])                      # 0.92 = 1-0.1+0.1/5，最大真实类概率被限制
print('max_abs_grad=', np.max(np.abs(grad)))  # 约 0，说明 q 是损失驻点
# 若 p 为 one-hot，则真实类梯度 = eps - eps/V，非真实类梯度 = -eps/V
```

### 4. 常见误区与进阶思考
## 常见误区与进阶思考

- 误区一：把 label smoothing 当成简单加噪声或万能提分手段，认为 ε 越大越好。实际它改变最优解：真实类概率上限被压到 1-ε+ε/V，ε 过大会导致欠拟合、表示判别性下降，并可能损害需要高置信预测的下游任务。
- 误区二：在 MLM 中直接照搬分类任务的 uniform LS，忽略词表规模与词频长尾。V 很大时单类 ε/V 很小，但总平滑质量 ε 不可忽略；均匀平滑给低频词与高频词相同目标质量，可能引入先验偏差。更合理的改进是 frequency-aware 或 adaptive LS，并在微调阶段评估是否关闭。
- 思考题：设 BERT 词表 V=30522，ε=0.1，采用 uniform LS，真实 token 的最优概率上限是多少？若改为 q = (1-ε)onehot(y) + ε r（r 为 unigram 频率），写出非真实类梯度并解释为什么低频词与高频词的更新强度不同。进一步思考：为什么该改进可能提升 MLM 概率校准，却不一定在所有下游任务上带来收益？
