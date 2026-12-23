---
title: "每日基础技术总结 · 2026-12-24 · Tensor Parallelism 中 All-Reduce 通信与 GEMM 计算的流水线重叠"
date: 2026-12-24 07:02:21
categories: [技术分享]
tags: ["技术分享", "AI 开发基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-24 · Tensor Parallelism 中 All-Reduce 通信与 GEMM 计算的流水线重叠

## 📚 今日主题

> **Tensor Parallelism 中 All-Reduce 通信与 GEMM 计算的流水线重叠**（AI 开发基础）

### 1. 核心概念速览
**定义**：在 1D 张量并行（Megatron 式）中，`RowParallelLinear` 的局部 GEMM 只产出沿 tensor-parallel rank 维的部分和（partial sum），必须经一次 all-reduce 才能得到完整激活张量。流水线重叠指：把 GEMM 的输出特征维 N 划分为 C 个 chunk，第 i 个 chunk 的 GEMM 一完成，立即在该 chunk 上发起 all-reduce（或其 reduce-scatter 阶段），使通信 kernel 与后续 chunk 的 GEMM kernel 在 device 上并发执行，把原本串行的 `compute → comm` 关键路径压缩为 `max(compute, comm) + tail`。

**本质**：把一条串行的“计算→通信”依赖链，重写为 chunk 粒度的数据流（dataflow）流水线，用依赖图中已验证可并行的部分填充关键路径上的气泡。可行性根源是：GEMM 在输出维 N 上逐列独立，all-reduce 是沿 rank 维的逐元素求和+广播，二者在 N 维上都可任意切分而不改变语义。

**解决什么问题**：TP 中每卡计算量 ∝ 1/P，而 all-reduce 的数据量 ∝ (P−1)/P（近似与 P 无关的常数），故 comm/compute 比 ∝ P。若不做重叠，all-reduce 直接叠加在每层关键路径上，扩展效率随 TP 度数急剧下降；重叠是把 TP 推到 8/16/64 度的前提之一。

**在体系中的位置**：位于三层交界处 —— (1) 计算图/算子调度层（GEMM 切块、依赖 DAG）；(2) 通信库层（NCCL 的 Ring/Tree/NVLS 算法族、reduce-scatter+all-gather 分解）；(3) GPU 执行模型层（CUDA stream、SM 空间分区、event 级同步、kernel 并发条件）。

**为什么必须掌握**：重叠是否生效无法从框架 API 观察（`async_op=True` 不等于重叠），只能从 SM 占用、stream 依赖、chunk 级同步、per-chunk 固定延迟这些底层量推断。它直接决定训练吞吐与可扩展的 TP 度数、推理的 TPOT/首 token 延迟，以及你能否判断一次“优化”究竟是隐藏了通信，还是把 GEMM 拖慢了。

### 2. 底层原理剖析
### 1. 通信必然位于关键路径
Megatron 1D TP 的层内结构：`ColumnParallelLinear`（切输出维 N，无通信）→ `RowParallelLinear`（切输入维 K，每卡只得到部分和）→ all-reduce（沿 rank 维求和）。前向每层至少 1 次 all-reduce，反向 1 次（可与 f/b 合并）。串行实现的时间下界：`T_layer = T_gemm + T_comm`。

### 2. 可重叠性的数学根源
`Y = Σ_r X_r W_r`，all-reduce 是沿 rank 维的逐元素累加 + 广播；GEMM 的第 j 个输出列块只依赖 W 的第 j 个列块。因此把 N 切成 C 块后，依赖图退化为 C 条互不相交的链：`gemm_c → rs_c → ag_c`（c = 0..C−1）。链间无数据依赖 ⇒ 可以流水；这是块级数据流并行，不是算法级并行。

### 3. Ring all-reduce 的内部结构决定重叠窗口
Ring all-reduce = reduce-scatter + all-gather，各 P−1 步，每步传 S/P 字节，单次总传输量 `2(P−1)/P · S`。
- reduce-scatter 的第 c 块只依赖 `gemm_c` ⇒ 可与本层后续 GEMM 块重叠；
- all-gather 的第 c 块完成后，下一层 ColumnParallel 的 `Z = Σ_c Y[:,c] · V[c,:]` 中第 c 个 K-block 即可开始累加 ⇒ all-gather 可与下一层 GEMM 的 K 循环重叠（需手写融合 kernel 或编译器配合，框架默认不会做）。
- 记固定延迟 `L = 2(P−1)α`（每 ring 步的协议头/launch/NVLink per-message 开销），带宽时间 `Bt = 2(P−1)/P · S/B`。

### 4. 调度模型与最优 chunk 数
伪代码（双 stream、chunk 级 event 依赖）：
```
on stream_compute, for c in 0..C-1:
    Y_c = X @ W_c            # tensor core 局部 GEMM
    event[c].record()
    stream_comm.wait_event(event[c])   # 只同步该 chunk，不做整层 barrier
    RS_c(Y_c)                          # ring reduce-scatter 第 c 块
on stream_comm:
    AG_c(...) → event_comm[c]
on stream_compute, 下一层:
    wait_event(event_comm[c]); Z += Y_c @ V_c   # K 维累加，逐块消费
```
makespan 递推：`t_g = T/C`，`t_c = L + Bt/C`；`gemm_end += t_g; start = max(gemm_end, comm_end); comm_end = start + t_c`。
完全隐藏条件 `t_c ≤ t_g` ⇒ **`C ≤ (T_gemm − Bt) / L`**。同时受粒度约束 `C ≤ N / tile_n`（块不能小于 tensor core tile / 向量化 / 报文最小有效载荷）。per-chunk 固定延迟 L 不随 C 缩小，故 C 超过上界后 makespan 反而线性增长（latency-bound）。

### 5. GPU 侧并发成立的必要条件（最容易被忽略的本质）
1. **不同 CUDA stream**（或单 kernel 内 warp specialization / programmatic dependent launch）。同 stream 上 NCCL 调用与 GEMM 严格 FIFO，异步只是 host 端不阻塞。
2. **SM 有剩余**：GPU 的 kernel 并发是空间分区，无抢占、非时间片。GEMM 若占满全部 SM 且 block 槽位用尽，NCCL kernel 只能排队等 GEMM 结束 ⇒ 时间线等价串行。故需限制 GEMM grid 规模或 NCCL 的 SM/线程配额（如 `NCCL_MAX_NTHREADS`、SM carving）。净收益 = 隐藏的通信时间 − GEMM 因 SM 减少而降速的损失，必须实测量化。
3. **chunk 级同步原语**：`cudaEventRecord` + `cudaStreamWaitEvent`，而非 `cudaDeviceSynchronize` / 整层 all-reduce 调用本身作为同步点（后者重叠窗口为 0）。
4. **双缓冲**：NCCL 读 chunk c 与 GEMM 写 chunk c+1 并发，需分离 buffer 避免 WAR 冲突；显存开销 +C×chunk。
5. **拓扑与算法**：NVLink/NVSwitch 上选 ring 还是 tree 取决于 S 与 P；NVLS/SHARP 把求和下推到交换机，直接削减 SM 占用与 α，等价于放大 `(T − Bt)/L` 上界。

### 6. 与前端的对应关系及本质差异
- **JS event loop 微任务 ↔ 单 stream 内 kernel 顺序**：前者协作式、可在 await 点插入其他任务；后者严格 FIFO 且 device kernel 不可中断。
- **Promise 依赖链 ↔ cudaEvent 依赖图**：同为 DAG，但前者是 host 侧逻辑依赖（解析顺序），后者是 device 侧执行依赖且粒度可细到 chunk 列块。
- **ReadableStream / chunked transfer-encoding ↔ chunked all-reduce / all-gather**：都是“不等完整数据、增量消费”；差异是 Web 流有显式背压协议，GPU 侧靠双缓冲深度与通信队列隐式背压。
- **Web Worker / 多核 ↔ 多 stream kernel 并发**：CPU 并发是时间片 + 多核隔离；GPU 并发是单设备内的空间分区（SM、寄存器、HBM 带宽），并发即资源竞争，不存在“免费并行”。
- **Node 的异步 I/O ↔ NCCL 异步调用**：这是最关键的差异。文件/网络 I/O 走 DMA 与内核线程，不消耗业务 CPU ⇒ 异步自然等于重叠；而 NCCL kernel 消耗 SM 周期与 HBM 带宽 ⇒ 异步调用不等于 wall time 重叠。

### 3. 基础代码与实战验证
```text
import numpy as np

# ===== 1) 语义验证：chunked reduce-scatter + all-gather 与整块 all-reduce 等价 =====
P, M, K, N = 4, 8, 16, 12                      # P=TP 度数；N 为 row-parallel 每卡输出宽度
rng = np.random.default_rng(0)
X = rng.standard_normal((M, K))
W = rng.standard_normal((K, P, N // P))
partial = [X @ W[:, r, :] for r in range(P)]   # rank r 只算出部分和（RowParallel 的真实产物）
ref = sum(partial)                             # 语义目标：沿 rank 维求和
C = 3
w = N // P // C                                # 每个 chunk 的列宽
# reduce-scatter：第 i 块由 rank i 归约持有，彼此的依赖只到自己的列块
rs = [sum(partial[r][:, i * w:(i + 1) * w] for r in range(P)) for i in range(C)]
# all-gather：把各 rank 持有的块拼回完整张量
gathered = np.concatenate([rs[i] for i in range(C)], axis=1)
assert np.allclose(gathered, ref)              # 切块只改调度，不改语义 => 重叠合法

# ===== 2) 调度验证：给定 per-chunk 固定延迟与带宽，扫描 C 看 makespan =====
def makespan(C, T, lat, bw_time):
    tg, tc = T / C, lat + bw_time / C          # 计算块时长 / 通信块时长（延迟项不随 C 缩小）
    gemm_end = comm_end = 0.0
    for _ in range(C):
        gemm_end += tg                          # 计算资源串行：GEMM 块之间不可并行
        start = max(gemm_end, comm_end)         # 通信块须等数据就绪，且通信资源独占
        comm_end = start + tc                   # 该块通信结束时刻
    return comm_end

T, LAT, BWT = 200.0, 10.0, 100.0               # µs：GEMM 总时长 / 总固定延迟 L / 总带宽时间 Bt
for C in (1, 2, 4, 8, 16, 32):
    print(f"C={C:2d}  makespan={makespan(C, T, LAT, BWT):7.2f} us")
# 预期输出：C=1:310.00（完全串行 = T+L+Bt）  C=2:260.00  C=4:235.00  C=8:222.50
#           C=16:272.50  C=32:426.25  => 最优在 tc≈tg 附近，与解析上界
#           C <= (T - Bt)/L = (200-100)/10 = 10 一致；C 过大后 L 主导，转为 latency-bound 反转。
```

### 4. 常见误区与进阶思考
**误区一：`async_op=True` 或另起一个 stream 就等于重叠。** 实际上重叠成立的链条是：独立 stream → chunk 级 event 依赖 → NCCL kernel 能在 GEMM 占用 SM 的同时被调度。任一环节缺失即退化为串行：(a) 同 stream 上 NCCL 调用与 GEMM 严格有序；(b) 只在整层 all-reduce 处同步，重叠窗口为 0；(c) GEMM 占满全部 SM 且无空闲 block 槽位时，NCCL kernel 排队等待——此时 host 端异步毫无意义，必须限制 GEMM grid 或给 NCCL 留 SM 配额。且重叠有代价：GEMM 可用 SM 减少导致单块变慢，净收益必须减去该项后才能判断是否真有收益。

**误区二：chunk 越多越好，且 all-reduce 能与“产生它的那个 GEMM”整体重叠。** 每 chunk 存在不随 C 缩小的固定延迟 α（ring 步数 2(P−1)、kernel launch、报文头、NVLink/IB per-message 开销），上界为 `C ≤ (T_gemm − Bt)/L`；超过后 makespan 随 C 线性放大。同时 chunk 变小会使 GEMM 的 N 维 tile 边界损失上升、arithmetic intensity 与 tensor core 利用率下降，并额外占据 `C × chunk` 的显存缓冲。另一个隐蔽点：数据依赖是严格的存在性约束——reduce-scatter 只能与“本层后续 chunk 的 GEMM”流水，真正能与 all-gather 完全重叠的是下一层 column-parallel GEMM 的 K 循环，这要求融合 kernel 或编译器重写；默认框架只做块级 all-reduce，重叠率远低于理论值。

**思考题**：设 P=8、单层 row-parallel 输出共 S 字节、NVLink 带宽 B、每 ring 步固定延迟 α 与 GEMM 时长 T_gemm，推导最优 chunk 数 C* 的闭式表达式；再解释：当 P 翻倍时，为什么“重叠带来的相对收益”收缩而“重叠的必要性”反而升高？（提示：T_gemm ∝ 1/P 使上界分子变小，`L = 2(P−1)α` 使分母线性增长，`C ≤ (T_gemm − Bt)/L` 迅速塌缩到 1；此时唯一的出路是增大 M 维 batch 提高 T_gemm、改用 NVLS/SHARP 或对称内存降低 α，而不是继续调 chunk 数。）
