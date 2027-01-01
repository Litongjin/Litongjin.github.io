---
title: "每日基础技术总结 · 2027-01-02 · Inpainting Diffusion 中噪声调度（Noise Schedule）在掩码区域的特殊处理"
date: 2027-01-02 07:01:20
categories: [技术分享]
tags: ["技术分享", "AI 开发基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2027-01-02 · Inpainting Diffusion 中噪声调度（Noise Schedule）在掩码区域的特殊处理

## 📚 今日主题

> **Inpainting Diffusion 中噪声调度（Noise Schedule）在掩码区域的特殊处理**（AI 开发基础）

### 1. 核心概念速览
噪声调度由 βₜ、αₜ=1−βₜ、ᾱₜ=∏ₛ≤ₜαₛ 定义，决定前向过程 q(zₜ|z₀)=N(√ᾱₜ·z₀,(1−ᾱₜ)I) 以及反向采样器各步的系数。Inpainting 中所谓“掩码区域的特殊处理”，在 replacement-based 方案里**不是给掩码区单独设置一套 βₜ**，而是在共享时间轴上对状态施加分区约束：M=1 的待生成区执行模型反向更新，已知区 C=1−M 被重新投影到目标时刻的 q(zₜ|z₀)，随后合并成完整状态，再进入下一次 U-Net 推理。

它解决两个独立问题：已知内容保持，以及已知区与生成区在中间去噪轨迹上的噪声水平一致。若已知区始终保持干净，而网络仍收到全局时间步 t，高 t 时网络期望看到的是接近标准高斯的上下文，实际却收到低方差原图，形成训练—推理分布偏移，常表现为接缝、纹理不连续和曝光漂移。

该机制位于扩散模型的**采样器与状态控制层**，不改变 VAE、U-Net 或注意力本身。工程上必须掌握它，因为 timestep 的 off-by-one、latent mask 对齐、噪声重投影和最终像素合成是不同层次的操作；混用这些操作会导致难以通过网络 loss 或单步输出定位的生成错误。还需注意：原生条件式 inpainting 模型可以把干净上下文放在额外条件通道中，此时主状态 zₜ 仍可按整图统一加噪，并不必然需要逐步 replacement。

### 2. 底层原理剖析
**1. 特殊处理的对象是状态轨迹，不是 βₜ 本身**

标准预训练扩散模型通常只接受标量 t 或等价的全局噪声水平条件，因此同一次网络前向中的 zₜ 应满足同一个 ᾱₜ。replacement-based 反向步可写为：

zₜ₋₁ᵁ = Stepθ(zₜ,t,c)，表示待生成区的模型更新；
zₜ₋₁ᴷ ~ q(zₜ₋₁|z₀)，表示已知区按目标时刻重新加噪；
zₜ₋₁ = M⊙zₜ₋₁ᵁ + C⊙zₜ₋₁ᴷ。

有些实现先构造当前时刻的已知区再执行 step，只是索引平移，不变量是：被送入下一次网络前向的已知区必须具有当前 t 所要求的均值和方差。t=0 时 q 退化为 z₀，已知区才恢复为无噪声内容。

**2. 每步重投影不等于全局一致性保证**

重投影只保证已知区的逐时刻边际分布符合 q，并防止模型持续改写已知区；它并不自动保证边界语义协调。RePaint 一类 resampling 会在部分时间步重复“反向一步—前向加噪回去—重新反向”，让生成区多次吸收已知区上下文。它改变的是采样轨迹和计算预算，仍不是修改掩码区的 β 表。

**3. 与原生条件式 inpainting 的边界**

典型多通道 inpainting U-Net 可接收完整加噪 latent、mask、masked-image latent 等条件。干净上下文作为独立条件通道是合法的，因为它没有被声称为 zₜ；把干净上下文直接混入 zₜ、却仍使用全局 t，则必须用相同的状态构造训练，或提供逐像素噪声水平/时间条件。仅在 mask 上加权训练 loss 也只改变优化目标，不等价于改变前向 q 或推理约束。

**4. Latent 与像素空间不能混为一谈**

二值 mask 需对齐 VAE 下采样后的 latent 网格。软 mask 的线性插值不再严格保证已知像素服从 q；VAE 的感受野和解码器还可能改变未掩码像素，因此要求逐像素保持时，通常还需在解码后做最终像素合成。

从工程视角看，M⊙A+C⊙B 与 shader 的逐片元选择相同；但它不同于 Canvas/CSS 的最终显示合成：合并结果会反馈为下一步 U-Net 输入，因而影响整个后续轨迹。mask 是采样循环中的运行时状态不变量，不能推迟成一次最终贴图。

### 3. 基础代码与实战验证
```text
下面仅用 NumPy 和一个零噪声预测的 DDIM 步验证状态不变量，不验证生成质量；真实模型只需替换 eps_theta 的计算。
import numpy as np

rng = np.random.default_rng(7)
betas = np.array([0.2, 0.4, 0.6, 0.8])  # 玩具调度，仅用于覆盖高噪声阶段
abar = np.concatenate(([1.0], np.cumprod(1.0 - betas)))  # abar[0]=1，abar[t] 对应 q(z_t|z0)
T = len(betas)

x0 = np.full((1, 1, 4, 4), 0.6, dtype=np.float64)
M = np.zeros_like(x0)
M[..., 1:3, 1:3] = 1.0  # M=1：待生成区；C=1-M：已知区
C = 1.0 - M
known = C.astype(bool)
masked = M.astype(bool)

z = rng.standard_normal(x0.shape)  # 从共享的全局终止时刻开始反向链

def q_sample_known(t):
    # 每次构造目标时刻的已知区样本；其边际均值、方差严格由同一个 abar[t] 决定
    eps = rng.standard_normal(x0.shape)
    return np.sqrt(abar[t]) * x0 + np.sqrt(1.0 - abar[t]) * eps

for t in range(T, 0, -1):
    # 用 eps_theta=0 的 DDIM(eta=0) 替代 U-Net，以隔离验证调度与状态合并
    eps_theta = np.zeros_like(z)
    x0_hat = (z - np.sqrt(1.0 - abar[t]) * eps_theta) / np.sqrt(abar[t])
    z_prev_model = np.sqrt(abar[t - 1]) * x0_hat + np.sqrt(1.0 - abar[t - 1]) * eps_theta

    # 关键：已知区不是一直保持 x0，而是重投影到目标 t-1 的前向噪声边际
    z_prev_known = q_sample_known(t - 1)
    z = M * z_prev_model + C * z_prev_known

    # 已知区被精确覆盖；待生成区保留模型反向步的结果
    np.testing.assert_allclose(C * z, C * z_prev_known)
    if t > 1:
        assert not np.allclose(z[known], x0[known])  # 中间时刻已知区也必须带噪

print('final known-region max error:', np.max(np.abs((z - x0)[known])))  # t=0 时精确回到 x0
print('masked samples:', z[masked][:4])  # 仍来自模型轨迹，而非已知区投影
```

### 4. 常见误区与进阶思考
**误区 1：把特殊处理理解为“mask 内正常去噪，mask 外始终不加噪”，或随意给两区使用不同 β 表。** 对只接受全局 t 的预训练模型，这会直接破坏 zₜ 的分布约定。高 t 时已知区应接近 N(0,I)，而不是原图。混合噪声状态并非绝对不可行，但必须在训练中一致使用，并通常需要独立干净条件通道或逐像素噪声水平条件，不能直接套到现有采样器上。

**误区 2：把最终贴回原图、逐步重投影和 resampling 当成同一件事。** 最终贴回只保证输出像素保持，不能修复中间上下文的噪声失配；逐步重投影保证状态约束，但不保证边界协调；resampling 通过增加轨迹迭代改善协调。三者可以组合，不能相互替代。软 mask、latent 解码后内容漂移也不是调整 βₜ 能解决的问题。

**进阶思考题：** 假设 U-Net 只在完整的 q(zₜ|z₀) 状态上训练。推理时若已知区始终输入 z₀、待生成区输入对应时刻的 zₜ，却仍传入标量 t，请从已知区的条件均值、方差以及 ε 预测目标出发，说明为什么即使最终像素完全贴回，也不能保证边界协调。若必须让这种混合噪声状态严格成立，模型的条件输入、时间/噪声水平表示以及训练时的状态构造分别需要怎样修改？
