---
title: "每日基础技术总结 · 2026-12-18 · KV Cache 在自回归推理中的显存占用计算与 PagedAttention 的分块逻辑"
date: 2026-12-18 07:02:49
categories: [技术分享]
tags: ["技术分享", "AI 开发基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-18 · KV Cache 在自回归推理中的显存占用计算与 PagedAttention 的分块逻辑

## 📚 今日主题

> **KV Cache 在自回归推理中的显存占用计算与 PagedAttention 的分块逻辑**（AI 开发基础）

### 1. 核心概念速览
## 1. 核心概念速览
KV Cache：在 decoder-only Transformer 自回归推理中，对每层每个 KV head 已处理 token 的 K/V 投影结果做持久化缓存。第 t 步只需为当前 token 计算 q_t、k_t、v_t，将 k_t/v_t 追加到 cache，并让 q_t 对 cache 中 0..t 的 K/V 做 scaled dot-product attention；历史 token 的 K/V 不再重算。它把每步 O(t*d^2) 的历史投影/注意力重算降为 O(t*d) 的注意力读取与 O(d^2) 的当前 token 投影，代价是显存随 batch、序列长度、层数、KV heads、head_dim、dtype 线性增长。

显存本质：KV Cache 是推理运行时状态，不是模型参数。总字节数（不含 allocator 元数据、对齐和碎片）为：
KV_bytes = N_seq * S * L * 2 * H_kv * D_head * bytes
其中 N_seq=并发序列数，S=序列长度（含生成 token），L=层数，H_kv=KV head 数（MHA 时 H_kv=H_q，GQA/MQA 时 H_kv<H_q），D_head=head_dim，因子 2 为 K 与 V。每 token 每层 K/V 元素数为 2*H_kv*D_head。若使用 KV cache quantization，则 bytes 按实际存储精度计算。

PagedAttention：把每个序列的逻辑 KV cache 划分为固定大小 block（如 B_blk=16 tokens），逻辑块通过 block table 映射到非连续物理块；物理块按需分配，最后一个块可有内部碎片；共享前缀和并行采样通过引用计数与 copy-on-write 复用物理块。attention kernel 在读取 K/V 时按 block table 做逻辑位置到物理块的地址翻译，按块加载 K/V tile 计算。

位置：属于推理引擎的显存管理与 attention kernel 协同层；上接请求调度与 batching，下接 GPU 显存分配与 CUDA kernel 访存。它直接决定 max_num_seqs、max_model_len、并发吞吐、TTFT/TPOT 与 OOM 边界。专业工程师必须掌握，因为后端推理服务的容量规划、性能调优、超长上下文与多租户隔离都落在这一层。

### 2. 底层原理剖析
## 2. 底层原理剖析
自回归第 t 步（单序列，忽略 batch）：
x_t -> q_t = x_t W_q; k_t = x_t W_k; v_t = x_t W_v
K_cache[l,h,t] = k_t; V_cache[l,h,t] = v_t
for h:
  s = q_t[h] @ K_cache[l,h,0:t+1]^T / sqrt(D_head)
  a = softmax(s)
  o_t[h] = a @ V_cache[l,h,0:t+1]
o_t -> ... -> logits -> sample token

关键点：K_cache/V_cache 按 layer 和 kv_head 独立存储；query head 可多于 kv_head（GQA），多个 query heads 读取同一组 K/V。因此显存公式必须用 H_kv，而不是 H_q。传统实现为每条序列按 max_model_len 预留连续 KV buffer：allocated = N_seq * max_model_len * L * 2 * H_kv * D_head * bytes；实际使用 S 可能远小于 max_model_len，产生内部碎片；动态连续扩容会产生外部碎片与拷贝。

PagedAttention 数据结构：
logical_pos -> logical_block = logical_pos // B_blk; offset = logical_pos % B_blk
block_table[logical_block] -> physical_block
physical KV 布局近似：kv_cache[2, L, num_physical_blocks, B_blk, H_kv, D_head]
单物理块字节数 = L * 2 * B_blk * H_kv * D_head * bytes（若布局按层展开，则 block id 在所有层间复用；不同引擎布局可能把层维放到块外，但公式等价）。序列块表长度 = ceil(S / B_blk)。总物理块需求约 = sum_i ceil(S_i / B_blk) - 可共享块数；实际分配受 free list、ref_count、COW 影响。

attention 读取流程：
for each query token:
  for logical_block in 0..ceil(S/B_blk)-1:
    p = block_table[logical_block]
    load K_tile = kv_cache[K, layer, p, :valid_len, kv_head, :]
    load V_tile = kv_cache[V, layer, p, :valid_len, kv_head, :]
    scores_tile = q @ K_tile^T * scale
    online_softmax 合并 scores_tile
  o = softmax_normalizer @ V
地址翻译发生在 kernel 内或由块表驱动，K/V 物理块不连续不影响正确性，但影响访存合并与 tile 效率；B_blk 需与 kernel tile、共享内存匹配。

共享与 COW：prefix caching 或 parallel sampling 时多个序列的 block_table 指向同一物理块，物理块 ref_count++。只读共享安全；当某序列要写入共享的最后一个未满块时，若 ref_count>1，分配新物理块、拷贝旧块内容、ref_count--，再写入，即 copy-on-write。已满块通常不再修改，可长期共享。

与前端概念对比：连续 KV cache 类似用固定长度 ArrayBuffer 或预分配数组按 maxLen 预留，容量换简单寻址；PagedAttention 类似操作系统虚拟内存页表：逻辑地址连续、物理页离散，block table 就是页表，物理块分配器就是 page allocator。它与前端虚拟列表的 index->DOM 映射同构在“逻辑索引到物理载体”的映射，但差异是：这里映射发生在 GPU kernel 访存路径，直接决定显存占用、DMA/合并访存和并发安全；前端虚拟列表主要优化 DOM 节点数量与布局，不涉及引用计数 COW 和物理内存碎片。与 Java/TS interface 的类型系统无关：PagedAttention 是运行时内存映射与生命周期管理，不是编译期契约。

### 3. 基础代码与实战验证
```text
## 3. 基础代码与实战验证
以下纯 Python 代码验证两件事：KV Cache 字节数公式；PagedAttention 的逻辑块到物理块映射与 COW 触发条件。

def kv_cache_bytes(num_seqs, seq_len, num_layers, num_kv_heads, head_dim, dtype_bytes):
    # 每 token 每层 K 和 V 各 H_kv*D_head 个元素，故乘 2
    per_token_per_layer = 2 * num_kv_heads * head_dim * dtype_bytes
    # 总字节数 = 并发序列数 * 序列长度 * 层数 * 每 token 每层字节
    return num_seqs * seq_len * num_layers * per_token_per_layer

# Llama-2-7B 量级：L=32, H_kv=32, D_head=128, fp16=2 bytes
# 每 token 全部层 = 32 * 2 * 32 * 128 * 2 = 524288 bytes = 512 KiB
print(kv_cache_bytes(1, 1, 32, 32, 128, 2))      # 524288
print(kv_cache_bytes(16, 4096, 32, 32, 128, 2))  # 34,359,738,368 bytes = 32 GiB

# GQA 例：L=80, H_kv=8, D_head=128, fp16；每 token 全部层 = 80*2*8*128*2 = 327680 bytes = 320 KiB
print(kv_cache_bytes(1, 1, 80, 8, 128, 2))       # 327680

class BlockTable:
    def __init__(self, block_size, free_blocks):
        self.block_size = block_size
        self.free_blocks = list(free_blocks)  # 物理块分配器：空闲物理块 id 列表
        self.table = []                       # 逻辑块号 -> 物理块号
        self.ref_count = {}                   # 物理块号 -> 引用计数，支持共享前缀

    def _alloc_phys(self):
        # 固定大小物理块分配；真实引擎用 free list 或位图，O(1) 取块
        p = self.free_blocks.pop(0)
        self.ref_count[p] = 1
        return p

    def append_token(self, logical_pos):
        lb = logical_pos // self.block_size      # 逻辑块号：序列内连续逻辑地址
        off = logical_pos % self.block_size      # 块内偏移：0..block_size-1
        if lb == len(self.table):
            # 首次触达新逻辑块，分配一个物理块；物理块 id 可完全离散
            self.table.append(self._alloc_phys())
        p = self.table[lb]
        # 若写入共享且未满的尾块，真实引擎在此处触发 COW：
        # if self.ref_count[p] > 1 and off == 0:
        #     new_p = self._alloc_phys(); copy_block(p -> new_p)
        #     self.ref_count[p] -= 1; self.table[lb] = new_p; p = new_p
        return p, off

    def translate(self, logical_pos):
        lb = logical_pos // self.block_size
        return self.table[lb], logical_pos % self.block_size

bt = BlockTable(block_size=4, free_blocks=[7, 2, 5, 1, 0, 3, 4, 6])
for pos in range(10):
    p, off = bt.append_token(pos)
    print(pos, '->', p, off)
# 逻辑块 0/1/2 映射到物理块 7/2/5；逻辑地址连续，物理块离散
# 若继续 append pos=10，则 lb=2, off=2，仍复用物理块 5 的第 2 个槽位
print('blocks=', bt.table, 'needed=', (10 + 3) // 4)

# 共享前缀示例：两个序列的 block_table 指向同一物理块时，ref_count 为 2；
# 任一序列追加写入共享尾块前必须先 COW，否则会污染另一序列的 K/V。
```

### 4. 常见误区与进阶思考
## 4. 常见误区与进阶思考
误区 1：把 PagedAttention 当成 KV Cache 压缩算法。PagedAttention 不改变活跃 token 的 K/V 元素数与字节数；它改变的是分配、映射、共享与碎片形态。稳态下若单条序列独立且块几乎写满，其 KV 数据量仍由公式 N_seq*S*L*2*H_kv*D_head*bytes 决定。收益来自：消除按 max_model_len 的连续预留、把内部碎片限制在每条序列最后一个块、用前缀共享和 COW 让相同前缀只存一份、提高可并发序列数。若没有共享且序列长度恰好对齐块大小，纯容量收益接近零，性能收益主要来自调度与访存组织。

误区 2：显存计算用 H_q 而非 H_kv，或忽略 dtype、层数、allocator 开销。GQA/MQA 下 K/V head 数远小于 query head 数，用 H_q 会把 KV Cache 高估数倍；同时未计入 block 对齐、页表元数据、CUDA context、activation、临时 workspace、内存池预留和碎片，会导致 max_num_seqs 规划过于乐观。工程上应以引擎实际 kv_cache_shape、block_size、gpu_memory_utilization 和 free blocks 反推并发上限。

进阶思考：给定 L、H_kv、D_head、dtype、B_blk、GPU 可用显存 M、平均输入/输出长度和前缀共享率，如何推导最大并发序列数 N_max 与最大上下文长度 S_max 的可行域？当 B_blk 从 16 调到 32，尾块内部碎片上界、block table 大小、attention kernel 的 K/V tile 访存效率、prefix sharing 命中粒度分别如何变化？为什么 PagedAttention 让 max_model_len 不再要求连续预留，但仍受物理块总数约束？
