---
title: "每日基础技术总结 · 2026-12-17 · KMP 算法 Next 数组的推导过程与边界条件处理"
date: 2026-12-17 09:33:41
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-17 · KMP 算法 Next 数组的推导过程与边界条件处理

## 📚 今日主题

> **KMP 算法 Next 数组的推导过程与边界条件处理**（算法与数据结构）

### 1. 核心概念速览
KMP 的 Next 数组（更准确地称前缀函数/失效函数）定义为：对模式串 P[0..m-1]，pi[i] = max{ k | 0 <= k <= i 且 P[0..k-1] = P[i-k+1..i] }，即子串 P[0..i] 的最长相等真前缀与真后缀长度。不同教材的 next 数组常是 pi 的偏移版本（如 next[0]=-1、next[i]=pi[i-1] 或 pi[i]-1），本质是同一失效状态的不同编号。它解决单模式串精确匹配中朴素算法失败后主串指针回退的问题：预处理模式串自匹配信息，使主串指针单调前进，失配时只回退模式串状态。它在字符串匹配、自动机、文本检索、编译器词法分析、日志/代码搜索、生物序列比对中处于基础位置；pi 数组是模式串的确定性失配转移表，也是理解 AC 自动机 fail 指针的前置。专业工程师必须掌握它，因为它训练的是不变量、边界索引和均摊复杂度分析。

### 2. 底层原理剖析
推导不变量：预处理阶段处理到 i 时，j 始终等于 pi[i-1]，即 P[0..i-1] 的最长 border 长度；因此 P[0..j-1] 已与 P[i-j..i-1] 相等，下一个待比较字符是 P[j]。若 P[i]==P[j]，则候选 border 扩展为 j+1，pi[i]=j+1。否则当前长度 j 不可行，需要找 P[0..j-1] 的最长 border k=pi[j-1]；因为任何更短的候选 border 必然是 P[0..j-1] 的 border，所以令 j=k 继续比较。循环直到 j=0。若 j=0 仍不匹配，pi[i]=0；若匹配，j=1。

边界条件：i 从 1 开始，pi[0]=0；while 条件必须 j>0，否则 pi[-1] 越界；j=0 时 if 比较 P[i] 与 P[0] 安全；空模式串直接返回空 pi。匹配阶段 j 是已匹配长度，不是下标；j==m 时 pattern[j] 越界，所以命中后立即记录并令 j=pi[m-1] 以支持重叠匹配。

复杂度：外层 m/n 步，j 每步最多 +1，while 每回退一次 j 严格减小，总回退次数不超过总增加次数，故 O(m+n)。

对比前端：String.prototype.indexOf 语义相同但引擎实现不一定是 KMP（可能是 Two-Way/Boyer-Moore 变体）；KMP 与正则 NFA 回溯的区别是失败函数把模式串编译成确定性失配转移，主串指针不回退，而正则回溯在失败时会回退并尝试分支，最坏可指数。与朴素滑动窗口相比，KMP 失败时不是窗口整体右移一位，而是利用 border 跳跃。

### 3. 基础代码与实战验证
```text
function buildPi(p) {
  const m = p.length;
  const pi = new Array(m).fill(0);
  // pi[0] 恒为 0：单字符子串没有真前缀/真后缀
  for (let i = 1, j = 0; i < m; i++) {
    // 进入循环时 j = pi[i-1]，即 P[0..i-1] 的最长 border 长度
    while (j > 0 && p[i] !== p[j]) {
      // 失配：退到当前 border 的 border；j=0 时短路，避免 pi[-1]
      j = pi[j - 1];
    }
    if (p[i] === p[j]) j++; // 扩展成功；j=0 时即比较 P[i] 与 P[0]
    pi[i] = j; // 记录 P[0..i] 的最长相等真前后缀长度
  }
  return pi;
}

function kmpSearchAll(text, pattern) {
  const res = [];
  if (pattern.length === 0) return res; // 空模式串显式约定不参与本实现
  const pi = buildPi(pattern);
  for (let i = 0, j = 0; i < text.length; i++) {
    // j 是已匹配长度，text[i] 与 pattern[j] 比较；主串指针 i 不回退
    while (j > 0 && text[i] !== pattern[j]) j = pi[j - 1];
    if (text[i] === pattern[j]) j++; // 当前字符纳入已匹配前缀
    if (j === pattern.length) {
      res.push(i - j + 1); // 命中起点
      j = pi[j - 1]; // 重叠匹配：回到最长 border，而不是清零
    }
  }
  return res;
}

// 验证：
// buildPi('a') => [0]
// buildPi('ababaca') => [0,0,1,2,3,0,1]
// kmpSearchAll('abababab','abab') => [0,2,4]
```

### 4. 常见误区与进阶思考
误区 1：把 pi 与 next 混用。pi[i] 是长度，next[i] 常被定义为 pi[i]-1 或 pi[i-1] 右移，next[0] 可能为 -1。若代码里一边用 j=pi[j-1] 一边又按 next[j] 回退，会出现差一越界或死循环；本质是状态编号约定不同，必须固定“j 是已匹配长度”这一不变量。

误区 2：命中后把 j 清零，或 while 条件写成 j>=0。清零会丢失重叠匹配（如 T='aaaaa'、P='aa' 只返回一个）；j>=0 且 j=0 时访问 pi[-1] 越界。正确做法是命中后 j=pi[m-1]，失配循环先判 j>0。

思考题：为什么失配时回退到 pi[j-1] 而不是 pi[j]？请利用“已匹配长度 j 的任意 border 的 border 仍是原串 border”证明回退序列恰好覆盖所有可能候选，并说明 j=0 时为何必须短路；再对 P='aaaa' 写出 pi 与命中后的 j 状态序列。
