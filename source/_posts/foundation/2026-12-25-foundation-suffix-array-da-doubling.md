---
title: "每日基础技术总结 · 2026-12-25 · 后缀数组（Suffix Array）的 DA 算法倍增构造法解析"
date: 2026-12-25 07:01:59
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-25 · 后缀数组（Suffix Array）的 DA 算法倍增构造法解析

## 📚 今日主题

> **后缀数组（Suffix Array）的 DA 算法倍增构造法解析**（算法与数据结构）

### 1. 核心概念速览
### 1. 核心概念速览

**定义**：后缀数组 SA 是长度为 n 的整数数组，SA[k]=i 表示 s[i..n-1] 是全体后缀中字典序第 k 小的后缀起点；rank 为逆映射，rank[i]=k，满足 SA[rank[i]]=i 且 rank[SA[k]]=k。DA 倍增构造法把后缀序问题转化为长度 2^t 前缀序问题：初始按单字符定 rank，每轮用二元键 (rank[i], rank[i+2^t] 或越界哨兵 -1) 排序所有起点，再压缩为新 rank，直到长度覆盖整个串或 rank 全异。比较排序实现复杂度 O(n log^2 n)，基数/计数排序 O(n log n)，空间 O(n)。

**本质**：对后缀的等价类做倍增细化。rank 数组编码当前长度前缀的字典序等价类；二元键把两个半长等价类拼接成全长的可比较整数键；排序与压缩把等价类数单调提升，最多 O(log n) 轮覆盖完整后缀。

**位置与必要性**：它解决大规模字符串的后缀有序索引问题，是 LCP、模式匹配、重复子串、最长公共子串、BWT/FM-index、基因组比对与压缩检索的基础结构。专业工程师掌握它是理解等价类细化、整数键排序、索引压缩和 O(n log n) 字符串算法的基础。

### 2. 底层原理剖析
### 2. 底层原理剖析

**不变量**：第 t 轮开始时，令 len=2^t，rank[i] 表示子串 s[i..i+len-1]（越界截断）在全体同长度子串中的字典序排名。初始 len=1，rank 为单字符排名。

**合并步骤**：长度 2len 的子串可拆成前 len 与后 len 两段。对起点 i，构造键 key(i)=(rank[i], rank[i+len] if i+len<n else -1)。按 key 排序所有 i，即得到长度 2len 子串的字典序。随后扫描有序 sa，比较相邻 key：不同则等价类编号加一，相同则复用编号，从而把 key 压缩成新的稠密 rank。

**伪代码**：
初始化 sa=[0..n-1]，rank[i]=字符序，len=1
while len<n 且 max(rank)<n-1：
    sa.sort(key=i -> (rank[i], rank[i+len] 或 -1))
    扫描 sa 计算 tmpRank：相邻 key 不同则编号递增
    rank=tmpRank
    len=len*2
返回 sa

**正确性归纳**：基例 len=1 由字符序成立。若 rank 正确编码长度 len 的序，则任意两个长度 2len 子串的字典序先由前 len 段决定，前段相等时由后 len 段决定，故二元键比较与完整 2len 子串比较等价。压缩后 rank 精确表示新等价类。当 len>=n 时，比较长度已覆盖任一后缀；越界哨兵 -1 小于所有 rank，保证短后缀作为前缀时排在更长后缀之前，与标准字典序一致。

**复杂度**：每轮比较排序 O(n log n)，共 O(log n) 轮，得 O(n log^2 n)；若利用 rank 为有界整数做计数/基数排序，每轮 O(n)，总 O(n log n)。空间 O(n)。

**与前端已有概念对比**：JS 的 sort(comparator) 只暴露三态比较结果；DA 显式构造可比较的二元整数键，避免比较长字符串。rank 压缩类似把复合键映射为稠密枚举 ID；SA/rank 互逆类似 indexById 与 idByIndex。若在比较器里用 s.slice(i) 比较，等价于把 O(1) 键比较退化为 O(n) 字符串比较，总复杂度恶化。

### 3. 基础代码与实战验证
```text
### 3. 基础代码与实战验证

def build_sa(s):
    n = len(s)
    if n <= 1:
        return list(range(n))
    sa = list(range(n))
    rank = [ord(c) for c in s]  # 初始 rank：长度为 1 的前缀按字符序编码
    tmp = [0] * n
    k = 1
    while k < n:
        # 长度 k 的前缀序已知；二元键 (rank[i], rank[i+k]) 决定长度 2k 的前缀序
        sa.sort(key=lambda i: (rank[i], rank[i + k] if i + k < n else -1))
        tmp[sa[0]] = 0
        for j in range(1, n):
            a = sa[j - 1]
            b = sa[j]
            pa = (rank[a], rank[a + k] if a + k < n else -1)
            pb = (rank[b], rank[b + k] if b + k < n else -1)
            tmp[b] = tmp[a] + (1 if pb != pa else 0)  # 相邻键不同则等价类编号递增
        rank, tmp = tmp, rank  # 新 rank 生效，旧数组复用为下一轮缓冲区
        if rank[sa[-1]] == n - 1:  # 所有后缀已完全区分，提前终止
            break
        k <<= 1
    return sa

s = 'banana'
sa = build_sa(s)
print(sa)  # [5, 3, 1, 0, 4, 2]
assert [s[i:] for i in sa] == sorted(s[i:] for i in range(len(s)))
print('ok')

验证点：sa 的顺序与直接对后缀切片排序一致；每轮 sort 的 key 只读取 O(1) 个 rank，不构造长切片；rank 压缩保证整数键范围不超过 n。
```

### 4. 常见误区与进阶思考
### 4. 常见误区与进阶思考

**误区一**：把 DA 当作直接对 s[i:] 排序，或在 sort 比较器里切片比较。每轮 O(n log n) 次比较，每次 O(n)，总 O(n^2 log n)，且产生大量临时字符串；DA 的关键是 rank 二元键为 O(1) 比较。

**误区二**：忽略越界哨兵与提前终止条件。哨兵必须小于所有 rank（常用 -1），否则短后缀作为前缀时的序会错；提前终止应基于最大 rank 是否达到 n-1（所有等价类已区分），或长度已覆盖 n，不能仅凭轮数想当然。另需区分：比较排序版是 O(n log^2 n)，不是 O(n log n)。

**进阶思考题**：若 n 极大且字符集为 Unicode，将每轮排序改为基数排序/计数排序时，初始 rank 直接用 ord(c) 会带来什么工程问题？如何在不改变 SA 正确性的前提下做初始坐标压缩，并证明压缩前后二元键排序结果同构？
