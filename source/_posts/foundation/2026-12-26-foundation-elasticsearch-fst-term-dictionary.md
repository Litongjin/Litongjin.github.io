---
title: "每日基础技术总结 · 2026-12-26 · Elasticsearch 倒排索引中 Term Dictionary 的 FST 结构与内存占用优化"
date: 2026-12-26 07:01:26
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-26 · Elasticsearch 倒排索引中 Term Dictionary 的 FST 结构与内存占用优化

## 📚 今日主题

> **Elasticsearch 倒排索引中 Term Dictionary 的 FST 结构与内存占用优化**（操作系统基础）

### 1. 核心概念速览
**核心概念速览**
Term Dictionary 是 Lucene segment 内所有 term 的有序集合及其到 posting list 元数据的映射。segment 不可变，因此 term dictionary 也是不可变结构。严格说，Elasticsearch/Lucene 中 FST 位于 term index 层：`.tip` 中的 FST 把 term 前缀映射到 `.tim` 中 term block 的文件偏移；完整 term 存放在 BlockTree 的 term block 内，按字典序压缩存储，按需读取。很多资料把 term index 混称为 term dictionary，但二者在内存与 IO 路径上不同。

FST 是 deterministic acyclic finite state transducer：状态机按字节标签转移，每个状态对同一 label 至多一条出边；无环；路径从根到终止状态拼出 term；arc/output 携带值，最终得到 term block 地址或 ordinal。FST 经过最小化后形成 DAG，共享公共前缀与等价后缀，并通过 output pushing 把公共输出前缀上推，减少重复 output 并增加状态合并机会。

它解决的问题是：避免用哈希表或每 term 一个对象保存全量 term，降低内存与指针开销；同时保留字典序，使精确查询为 O(|term|) 字节级转移，并支持 prefix、range、排序遍历。它处在搜索系统的存储与检索交界处：上层 query 解析，下层 posting list、OS page cache、mmap、压缩编码与 segment merge。专业工程师必须掌握它，因为它直接决定 term 查询延迟、索引内存量级、page cache 命中率、merge CPU 成本与 GC 行为。

### 2. 底层原理剖析
**底层原理剖析**
1. 构建：segment 内 term 按 UTF-8 字节序排序，按 block 划分写入 `.tim`；每个 block 内保存 term 前缀压缩数据与 posting 元数据。对 block 的首 term/前缀构建 FST，output 指向 block 文件偏移；写 `.tip`。
2. 最小化：自底向上对状态做 hash-cons，把 `(out, label->child)` 等价的状态合并。前缀共享来自 trie 天然结构；后缀共享来自最小化。output pushing 把多个子状态相同的 output 前缀移到父 arc，使子状态更易等价。
3. 查询：query term 转 UTF-8 字节，从 FST 根逐字节沿唯一出边转移；到达终止状态得到 block 地址；读取对应 `.tim` block，在 block 内顺序/二分比较完整 term，取得 posting metadata；再读 `.doc/.pos`。FST 只负责定位，不保证仅凭输出就完成精确 term 判定。
4. 内存优化：FST 不保存每 term 的 String 与哈希桶，而以紧凑字节/整数数组表示状态与 arc；term index 常驻内存或由 mmap 映射，term block 按需经 page cache 读取；不可变 segment 无并发写锁。block 越大，term index 越小但 block 内扫描成本越高；block 越小，索引越大但局部性更好。

与前端已有概念对比：JS `Map`/对象做字符串键查找平均 O(1)，但每 key 独立存储字符串、哈希桶与指针，且无序；FST 是可构建一次、只读、有序、共享前缀/后缀的字节状态机，查询 O(L)，构建与 merge CPU 成本更高。它类似前端路由前缀树或构建工具 Trie，但多出确定性最小化与 transducer output 语义，因此不是普通 Trie，更不是哈希表。

### 3. 基础代码与实战验证
```text
// Node.js：构建最小化 FST 的简化模型，验证字节标签、状态复用与查找路径
// 真实 Lucene 还会做 output pushing、紧凑数组编码、block 存储；此处只验证结构语义

const terms = ['bat', 'cat', 'car', 'cart', 'do', 'done'];

class TrieNode {
  constructor() { this.next = new Map(); this.out = null; }
}

// 1. 按 UTF-8 字节插入原始 Trie；out 模拟 term block 地址
const root = new TrieNode();
[...terms].sort().forEach((term) => {
  let p = root;
  for (const b of Buffer.from(term, 'utf8')) { // 以字节为 label，不是 JS 字符
    if (!p.next.has(b)) p.next.set(b, new TrieNode());
    p = p.next.get(b);
  }
  p.out = term.length <= 3 ? 0 : 1; // 同一 block 的 term 共享 output
});

// 2. 自底向上 hash-cons：相同(out, 出边 label->子状态) 的状态合并
const pool = new Map();
function minimize(node) {
  const edges = [...node.next.entries()]
    .sort((a, b) => a[0] - b[0])
    .map(([label, child]) => [label, minimize(child)]);
  const sig = `${node.out === null ? 'N' : 'O' + node.out}|` +
    edges.map(([label, child]) => label + ':' + child.id).join(',');
  if (pool.has(sig)) return pool.get(sig); // 等价后缀状态复用
  const canon = { id: pool.size, out: node.out, edges };
  pool.set(sig, canon);
  return canon;
}
const fst = minimize(root);
console.log('canonical states:', pool.size);

// 3. 查找：逐字节沿唯一出边转移，O(|term|)，最后检查终止 output
function lookup(term) {
  let p = fst;
  for (const b of Buffer.from(term, 'utf8')) {
    const e = p.edges.find(([label]) => label === b); // 真实实现用数组/二分/直接寻址
    if (!e) return -1;
    p = e[1];
  }
  return p.out === null ? -1 : p.out; // 返回 block 地址，不是最终 posting
}

console.log(lookup('cat'));  // 0：进入 block 0，仍需 block 内精确比较
console.log(lookup('cart')); // 1
console.log(lookup('ca'));   // -1：路径存在但非终止状态
```

### 4. 常见误区与进阶思考
**常见误区与进阶思考**
误区一：把 FST 当成哈希表或全量 term dictionary。FST 查询不是 O(1)，而是 O(|term|) 字节转移；Lucene 的 FST 主要是 term index，完整 term 在 BlockTree block 中，按需读取。内存也不只是 FST：segment 数、block size、mmap/page cache、merge 并发都会影响实际占用。

误区二：认为最小化总能任意压缩 term 集合，且 wildcard 查询都高效。状态合并取决于公共前缀、等价后缀与 output 分布；高基数随机 term 压缩率有限。leading wildcard 需要枚举大量前缀或全字典扫描，不能简单依赖 FST 变成高效查询。

思考题：如果把 term block 的 size 从较小值调大，FST term index 状态数、`.tim` block 内扫描成本、page cache 局部性、merge CPU 与查询尾延迟分别如何变化？请给出一个包含 block 数、平均 term 数、page 命中率与单次 block 扫描比较次数的量化模型。
