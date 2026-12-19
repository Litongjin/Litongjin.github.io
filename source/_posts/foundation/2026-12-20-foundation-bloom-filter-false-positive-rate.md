---
title: "每日基础技术总结 · 2026-12-20 · Bloom Filter 误判率的数学推导与哈希函数数量最优解"
date: 2026-12-20 07:01:07
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-20 · Bloom Filter 误判率的数学推导与哈希函数数量最优解

## 📚 今日主题

> **Bloom Filter 误判率的数学推导与哈希函数数量最优解**（算法与数据结构）

### 1. 核心概念速览
**定义**：Bloom Filter 是这样一个结构：它有一个 m 位的位数组 B 和 k 个哈希函数 h_1..h_k。add(x) 对 i=1..k 执行 B[h_i(x) mod m] = 1；has(x) 检查这 k 个坐标，若全为 1 则返回「可能存在」，只要有一个为 0 就返回「一定不存在」。结构不变量：假阴性恒为 0；仅存在假阳性，且误判率 p 可被设计控制。结构不保存任何原始 key，因此不可枚举、不可删除。

**解决什么问题**：当集合规模 n 很大、单条 key 很长、业务只关心「是否存在」、且允许可控误判时，Bloom Filter 把每元素的空间开销从 O(|key|) 降到约 1.4427·log2(1/p) bit。p = 1% 时约 9.6 bit/元素，n = 10^6 仅需 1.14 MB，比存原始字符串低 2~3 个数量级。本质是用「位级碰撞的概率」替代「精确存储」，是一种以正确性上界换空间下界的单向权衡。

**机制**：先用 k 个哈希把 key 空间折叠到 m 维位向量；查询时，把「k 个坐标是否同时为 1」作为成员性的概率证据。误判率由位数组的置 1 比例（饱和度）与 k 的乘积结构共同决定，最优工作点是位数组恰好半满。

**体系位置**：概率数据结构（probabilistic data structures）家族成员；与 HyperLogLog（基数估计）、Count-Min Sketch（频次估计）、Cuckoo Filter / Blocked Bloom Filter（可删除、cache 友好）、MinHash（集合相似度）同属一类。落地位置：LSM-Tree 存储引擎（RocksDB / LevelDB / Cassandra）用 BF 跳过不可能命中的 SSTable 磁盘 I/O；缓存穿透防护（Redis 前置 BF）；爬虫 URL 与 CDN 去重；Chrome Safe Browsing 本地前缀集合；区块链 SPV 过滤（BIP37）；大模型训练数据去重。

**为什么必须掌握**：它是「空间下界 + 概率正确性」这一工程范式的标准样本。工程上需要会做三件事：由 (n, p) 反解 (m, k)；评估超载后的非线性退化；判断哈希质量与双哈希近似能否支撑理论误判率。这三点在任何涉及大规模集合判存的系统里都会被追问到。

### 2. 底层原理剖析
## 1. 误判率公式的逐步推导

设 m 位、k 个哈希、已插入 n 个元素，共执行 kn 次置位；假设哈希落点近似均匀且相互独立。

- 步骤 1：某一次置位未命中某个特定位的概率 = 1 - 1/m。
- 步骤 2：kn 次置位后该位仍为 0 的概率 = (1 - 1/m)^{kn}。由 ln(1 - 1/m) = -1/m - 1/(2m^2) - O(m^-3) 得 (1 - 1/m)^{kn} = e^{-kn/m}·(1 - O(kn/m^2))，因此 ≈ e^{-kn/m}。当 m 远大于 kn 时，这个近似误差可以忽略；m 很小时必须使用精确式。
- 步骤 3：一次针对非成员 x 的查询的误判概率 = k 个坐标全为 1 = (1 - (1 - 1/m)^{kn})^k ≈ (1 - e^{-kn/m})^k。这里额外用了「k 个坐标独立」的近似；严格成立要求 h_i 相互独立且落点独立，工程上由双哈希逼近（见误区 2）。
- 记录位数组的空位率 x = e^{-kn/m}（近似），则 p = (1 - x)^k，且 ln x = -kn/m，即 k = -(m/n)·ln x。

## 2. 哈希函数数量 k 的最优解

代入后把 ln p 化为 x 的单变量函数：ln p = k·ln(1 - x) = [-(m/n)·ln x]·ln(1 - x)。在 m/n 固定的前提下，最小化 ln p 等价于最小化 F(x) = -ln x · ln(1 - x)，x ∈ (0, 1)。

F'(x) = -ln(1 - x)/x + ln x/(1 - x)；令 F'(x) = 0，两边乘 x(1 - x)，得到驻点方程：

(1 - x)·ln(1 - x) = x·ln x

令 G(x) = (1 - x)ln(1 - x) - x ln x。G(1/2) = 0；在 (0, 1/2) 上 G > 0，在 (1/2, 1) 上 G < 0（两端极限均为 0，中间仅一个零点），故 x = 1/2 是唯一驻点且为极小点。

于是：x = e^{-kn/m} = 1/2，即 k_opt = (m/n)·ln2 ≈ 0.6931·(m/n)。

其几何意义是：当位数组恰好有一半为 1 时，k 的两个反向效应（每增加一个 hash 就多出一次必须命中的检查，同时提高饱和度）的边际收益相互抵消。

把这个 k 代回结果，得到最小误判率：

p_min = (1/2)^k_opt = 2^{-(m/n)ln2} = e^{-(m/n)(ln2)^2} ≈ 0.6185^{m/n}

## 3. 设计反解（工程公式）

给定目标 p 与预期容量 n：

- m = ceil( -n·ln p / (ln2)^2 ) = ceil( 1.4427·n·log2(1/p) )
- k = max(1, round( (m/n)·ln2 )) ≈ round( log2(1/p) )
- 取整后必须用精确式 p_real = (1 - e^{-kn/m})^k 复核；因为 k 取整会让 p_real 略高于目标，必要时把 m 向上增加 1%~2%。

## 4. 运行时机制（伪代码）

add(x):  for i in 1..k: B[h_i(x) mod m] = 1
has(x):  for i in 1..k: if B[h_i(x) mod m] == 0 then return 一定不存在
         return 可能存在   // 误判发生在此分支

时间复杂度 O(k)（双哈希实现下只需 2 次完整哈希 + k 次整数运算）；空间复杂度 O(m) bit，与 key 长度无关。

## 5. 与前端的已有认知对比

- **vs JS Set / Map**：Set 靠「桶 + 精确比较（SameValueZero）」消解冲突，因此精确、可枚举、可删除，内存 ∝ Σ|key| + 桶与 entry 开销（V8 中每个 entry 数十字节量级）。Bloom Filter 靠「多坐标与运算」把冲突吸收成误判：m/8 字节即可覆盖 n 个元素，且位数组小到可常驻 L2/L3（1e6 元素 / p=1% 约 1.14 MB），但代价是不可枚举、不可删除、结论是概率性的。二者共享同一个前提：哈希把 key 折叠到有限地址空间；分歧在于冲突是「被解决」还是「被容忍」。
- **vs Array<boolean>**：前端若用布尔数组当位图，在 V8 中会退化成 8 字节/元素甚至 PACKED_ELEMENTS 指针数组；Uint8Array + 位掩码（p >> 3 与 p & 7）带来 8~64 倍的空间差。Bloom Filter 的空间优势正是建立在这种位级紧凑存储上，脱离了位压缩就失去意义。
- **不要强行类比类型系统**：BF 的概率性来自信息论层面的下界（不存原始 key 就无法精确判定），与 TS 的类型擦除、结构化类型是无关的两件事。

### 3. 基础代码与实战验证
```text
// ===== 1. 双哈希：用 2 次哈希计算模拟 k 个独立哈希（Kirsch-Mitzenmacher） =====
function fnv1a(str, seed) {
  let h = (0x811c9dc5 ^ seed) >>> 0;
  for (let i = 0; i < str.length; i++) {
    h ^= str.charCodeAt(i);
    h = Math.imul(h, 0x01000193) >>> 0;   // 32 位整数乘法并按 2^32 取模，防止 double 精度污染低位
  }
  return h >>> 0;
}

class BloomFilter {
  constructor(m, k) {
    this.m = m;
    this.k = k;
    this.bits = new Uint8Array((m + 7) >> 3);   // 位压缩：m 个 bit 占 ceil(m/8) 字节，无装箱开销
  }

  positions(key) {
    const h1 = fnv1a(key, 0x9747b28c);
    const h2 = fnv1a(key, 0x5bd1e995) | 1;      // 强制奇数，减小 h2 与 m 的公共因子导致的短环路
    const out = new Array(this.k);
    for (let i = 0; i < this.k; i++) {
      out[i] = ((h1 + Math.imul(i, h2)) >>> 0) % this.m;   // h_i(x) = h1 + i*h2 (mod m)
    }
    return out;
  }

  add(key) {
    const pos = this.positions(key);
    for (let i = 0; i < pos.length; i++) {
      this.bits[pos[i] >> 3] |= 1 << (pos[i] & 7);   // 位寻址：字节下标 p>>3，位偏移 p&7
    }
  }

  has(key) {
    const pos = this.positions(key);
    for (let i = 0; i < pos.length; i++) {
      if ((this.bits[pos[i] >> 3] & (1 << (pos[i] & 7))) === 0) return false;  // 任一 0 位 → 确定不存在；假阴性不可能
    }
    return true;   // k 位全 1 → 可能存在，误判率 p 在此产生
  }
}

// ===== 2. 实测误判率 vs 理论值，验证 k_opt = (m/n)·ln2 与 p = (1 - e^{-kn/m})^k =====
const n = 1000, m = 10000;   // m/n = 10 → k_opt = 10*0.6931 ≈ 6.93，p_min ≈ 0.6185^10 ≈ 0.0082
for (let k = 1; k <= 12; k++) {
  const bf = new BloomFilter(m, k);
  for (let i = 0; i < n; i++) bf.add('member_' + i);
  let fp = 0;
  const T = 50000;
  for (let i = 0; i < T; i++) if (bf.has('alien_' + i)) fp++;   // alien 与 member 无交集，返回 true 即为误判
  const theory = Math.pow(1 - Math.exp(-k * n / m), k);
  console.log(k, (fp / T).toFixed(5), theory.toFixed(5));
}
// 预期：p 随 k 下降至 k=7 触底（实测 ≈0.008，理论 0.00819），k>7 后回升——饱和度增长压倒需命中位数的增加

// ===== 3. 由 (n, p) 反解设计参数，并回代复核取整误差 =====
function design(n, targetP) {
  const m = Math.ceil(-n * Math.log(targetP) / (Math.LN2 * Math.LN2));   // m = -n·ln p / (ln2)^2 = 1.4427·n·log2(1/p)
  const k = Math.max(1, Math.round((m / n) * Math.LN2));                // k = (m/n)·ln2
  const pReal = Math.pow(1 - Math.exp(-k * n / m), k);                  // 取整后必须回代真实误判率
  return { m, k, bitsPerElement: m / n, pReal };
}
console.log(design(1e6, 0.01));
// → m ≈ 9,585,059 bit（约 1.14 MB），k = 7，pReal ≈ 0.01004（略超目标，因 k 向下取整），必要时把 m 上浮 1%
```

### 4. 常见误区与进阶思考
**误区 1：认为 k 越多越准，或把最优 k 当作常数。**
k_opt = (m/n)·ln2 是 m/n 的函数，随容量与空间预算漂移（p=1% → k≈7；p=0.1% → k≈10）。更致命的是对超载的敏感性：以 m/n=10、k=7 设计（p≈0.008）后，若实际插入 2n 个元素，p = (1-e^{-1.4})^7 ≈ 0.754^7 ≈ 0.138，劣化 17 倍。误判率对 n 呈指数级而非线性响应，因此工程上必须硬性限制容量（或使用 Scalable Bloom Filter 分层扩容），并且要把「设计容量」写进部署约束而非文档备注。

**误区 2：把误判归因于「两个 key 哈希到了同一个桶」，或坚持必须实现 k 个真正独立的哈希函数。**
误判本质是位数组饱和后的位级巧合：即使查询 key 与任何已插入 key 都不相同（甚至两两哈希值互不相同），只要它命中的 k 个坐标恰好都被其他元素置 1，就误判。这与哈希表的「键冲突」是不同层次的失效。另一方面，k 个哈希无需 k 个独立函数：Kirsch–Mitzenmacher 证明 h_i = h1 + i·h2 (mod m) 在 m 为素数或足够大时，误判率与理想独立哈希几乎一致，把 k 次完整哈希降到 2 次。附带提醒：标准 BF 不可删除（位被多元素共享，清位会制造假阴性），需要删除得换 Counting Bloom Filter（4-bit 计数器在置位次数 >15 时饱和，又会引入额外误判）或 Cuckoo Filter。

**思考题**：严格公式 p = (1 - e^{-kn/m})^k 依赖「k 个坐标独立」。若改用双哈希 h_i = h1 + i·h2 (mod m)，k 个坐标在模 m 上共线，显然不独立。请推导：何时双哈希的实际误判率仍收敛到 (1-e^{-kn/m})^k？即需要 m 与 h2 满足什么条件（m 为素数？h2 与 m 互素？k ≪ m？），以及在什么参数区间（例如 k 接近 m，或 h2 ≡ 0 mod m 使 k 个坐标完全重合）会让误判率显著偏离理论值甚至出现误判率突然升高？提示：从「第 i 个坐标已在位的条件概率」出发，考察当 i 个坐标已知全为 1 时，第 i+1 个坐标的置 1 概率是否仍为 kn/m 的独立估计。
