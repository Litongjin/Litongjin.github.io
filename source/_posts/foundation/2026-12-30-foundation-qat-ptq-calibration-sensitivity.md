---
title: "每日基础技术总结 · 2026-12-30 · Quantization-Aware Training (QAT) 与 Post-Training Quantization (PTQ) 的校准数据敏感度差异"
date: 2026-12-30 07:01:30
categories: [技术分享]
tags: ["技术分享", "AI 开发基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-30 · Quantization-Aware Training (QAT) 与 Post-Training Quantization (PTQ) 的校准数据敏感度差异

## 📚 今日主题

> **Quantization-Aware Training (QAT) 与 Post-Training Quantization (PTQ) 的校准数据敏感度差异**（AI 开发基础）

### 1. 核心概念速览
**定义与边界。** Post-Training Quantization（PTQ）在浮点模型训练完成后，用有限校准数据执行前向传播，估计激活范围或层输出误差代理，确定 scale、zero-point 等量化参数并冻结；基础 PTQ 不再依据任务损失训练权重。Quantization-Aware Training（QAT）则在训练或微调前向中插入 fake quantization，即执行真实的量化—反量化数值变换，反向通过 STE 等近似梯度共同调整权重和可选的量化参数。

严格来说，QAT 使用的是微调/训练数据，而非 PTQ 意义上的一次性校准集。所谓“校准数据敏感度”至少应拆成三项：有限样本导致的统计方差、样本对激活尾部及各层输入支撑的覆盖度、校准/训练分布相对部署分布的偏移。比较时必须固定数据预算、数据分布、W/A 位宽、量化粒度、静态或动态激活量化以及验证集。

**本质差异。** PTQ 将经验校准统计直接物化为部署数值格式，统计误差会进入每一次推理；QAT 将量化误差纳入任务目标，使权重与 scale 能围绕量化后的任务损失共同适应，因此通常对一次性 observer 估计的小样本噪声更不敏感，也不要求 scale 精确重建浮点激活分布。但 QAT 不能从不具备覆盖度的数据中恢复信息，仍可能过拟合小数据集，并对分布偏移、学习率和微调步数敏感；它往往还需要比 PTQ 更多的代表性数据和算力。

该问题位于浮点训练与整数推理部署的交界，上游关联训练、图融合和模型压缩，下游关联推理编译器、整数 kernel、累加器位宽及硬件舍入规则。量化改变的是模型的数值函数，不是无损压缩 artifact；工程师必须掌握它，才能定位低比特精度回归、设计有效的校准/验证集，并正确选择 PTQ、QAT 或混合方案。

### 2. 底层原理剖析
**1. 误差为什么由校准数据进入模型。** 仿射量化可写为 q = clamp(round(x/s) + z, qmin, qmax)，反量化 x_hat = s(q-z)。未截断时，舍入误差通常不超过 s/2；截断误差不受该界限约束。减小 s 会降低舍入粒度，却缩小可表示范围并增加饱和；增大 s 则相反。PTQ 的 min/max、percentile、histogram-KL 或 MSE 搜索，本质上都是在有限经验样本上权衡这两类误差。

基础 PTQ 流程为：冻结浮点图 → 插入 observer → 在 D_cal 上前向并收集逐层、逐 tensor 或逐 channel 统计 → 搜索并冻结 s、z → 量化权重及激活 → 在独立部署分布验证集上评估。小样本容易漏掉激活尾部，使范围估计偏小；maxabs 又会被单个离群值拉大，使正常值的有效量化位数下降。增加来自同一分布的独立样本通常能降低估计方差，但不能修复错误域、错误序列长度或错误输入覆盖率。

不要把 PTQ 等同于 min/max。GPTQ 类方法利用校准激活近似二阶信息并进行权重误差补偿，AWQ 类方法利用激活统计识别显著通道；它们的数据依赖路径不同，但仍依赖经验分布代理。纯权重量化、动态激活量化及 data-free PTQ 又具有不同的数据依赖。因此不能脱离具体算法笼统声明“PTQ 需要多少条数据”。

**2. QAT 为什么能降低一部分敏感度。** 其目标是最小化 E[(x,y)~D_train] L(f_fake_quant(x; θ,s), y)。前向中的舍入、截断和量化网格应与部署一致；反向时 round 不可按普通函数求导，STE 用人为指定的近似梯度把误差信号传回浮点主权重。scale 可由 LSQ 一类方法学习，也可由 observer 在训练过程中以 EMA 更新并最终冻结。

PTQ 中基础流程不再调整 θ，Δs 直接影响部署输出；QAT 中任务损失可通过 ∂L/∂θ 和可选的 ∂L/∂s 驱动共同补偿，使某些舍入误差被权重吸收，并选择对任务更有利、而非仅对激活重建更有利的截断范围。多步 EMA 只有在持续看到代表性新批次时才有统计意义；在同一小集合上反复训练不会增加数据支撑集，反而可能过拟合。若不同输入在单一量化通道中被截断成同一个值，下游权重无法仅凭该通道重新区分它们。

**3. 与前端已有机制的边界对比。** V8 的 profile-guided 优化中，不准确的 profile 主要导致优化选择不佳或去优化，JS 语言语义仍保持不变；PTQ 的不准确 profile 会改变 scale/zero-point，从而改变网络数值函数，部署端不存在通用的“自动回到 FP32”语义保障。QAT 是把目标运行约束纳入反馈优化，不是 TypeScript 类型擦除那种保持运行语义的转换；STE 也只是有偏的梯度近似，不保证 fake-quant 训练指标等价于真实后端指标。

### 3. 基础代码与实战验证
```text
下面仅用 NumPy 验证 PTQ 的范围估计如何随校准样本量和覆盖度变化；不依赖训练框架。

import numpy as np

Q = 127

def fake_q(x, s):
    # np.rint 执行舍入，clip 执行 int8 对称饱和；乘回 s 即量化—反量化
    return s * np.clip(np.rint(x / s), -Q, Q)

def test_mse(s, x):
    w = 1.7
    # 只量化激活，隔离校准数据对激活 scale 的影响
    return np.mean((w * fake_q(x, s) - w * x) ** 2)

rng = np.random.default_rng(7)
x_test = rng.normal(size=200000)  # 固定的部署代理分布

for n in (8, 128, 8192):
    errors = []
    for _ in range(200):
        cal = rng.normal(size=n)
        # PTQ：经验 maxabs 被直接冻结为部署 scale；零范围仅作数值保护
        s = max(float(np.max(np.abs(cal))) / Q, 1e-12)
        errors.append(test_mse(s, x_test))
    # 重点观察跨次实验的波动和稳定性，不要把均值单调下降当作定理
    print(n, float(np.mean(errors)), float(np.std(errors)))

# 样本量足够但支撑覆盖错误：范围约只有 ±0.01，测试分布大量饱和
cal = rng.uniform(-0.01, 0.01, size=8192)
s_narrow = float(np.max(np.abs(cal))) / Q
print('narrow coverage:', test_mse(s_narrow, x_test))

QAT 的最小机制可写成以下框架无关伪代码：

for x, y in representative_train_stream:
    xq = fake_q(x, s)                 # 前向必须产生真实量化网格上的值
    wq = fake_q(w, sw)                # 权重 fake quant，粒度与部署一致
    loss = task_loss(model_forward(xq, wq), y)
    # 反向以 STE 近似穿过 round/clamp，更新浮点主权重 w
    # 若 s 可学习，则依据任务损失更新 s；否则用训练批次 EMA 更新 observer
    # 仅在这批数据上重复迭代，不会获得未出现输入区域的梯度信息

freeze(s, z, sw)
export_integer_graph_and_validate_on_real_backend()

受控实验应再比较三种情况：代表性数据上的 PTQ、同数据预算下的 QAT、仅在 narrow coverage 数据上微调的 QAT。第三种情况用于验证：QAT 能优化已有数据上的任务损失，却不能凭空恢复测试分布尾部信息。
```

### 4. 常见误区与进阶思考
**误区一：QAT 不需要校准数据，或天然不怕分布偏移；PTQ 只要继续增加校准样本就能解决。** 前者混淆了统计估计敏感度与数据覆盖敏感度，后者混淆了采样方差与分布偏移。来自错误域的更多样本只会让错误统计更稳定；QAT 在小而窄的数据上同样会过拟合。工程上应按部署域、输入长度、异常值及关键任务切片构建独立验证集，不能只报告校准集损失。

**误区二：fake-quant 训练精度达标，就等于导出后的整数模型精度达标。** 训练图与后端可能在舍入规则、饱和行为、per-channel 轴、zero-point、权重布局、BN/激活融合、累加器位宽及溢出处理上不同。必须以导出的真实量化 artifact 在目标 kernel 上做端到端校验，同时保留浮点、fake-quant、整数后端三组数值对照。

**进阶思考题：** 若 PTQ 与 QAT 只能使用完全相同的 8 条窄分布样本，为什么 QAT 不必然更不敏感，甚至可能因过拟合而更差？请分别从“任务梯度可获得的信息”“scale 的任务最优与激活重建最优”“单通道截断后的输入不可区分性”推导，并说明增加什么样本、引入可学习 scale 或改为代表性数据流微调，分别只能解决哪一类敏感度。
