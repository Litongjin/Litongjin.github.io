---
title: "每日基础技术总结 · 2026-12-22 · LRU Cache 的 O(1) 实现：双向链表与哈希表联合维护细节"
date: 2026-12-22 07:01:19
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-22 · LRU Cache 的 O(1) 实现：双向链表与哈希表联合维护细节

## 📚 今日主题

> **LRU Cache 的 O(1) 实现：双向链表与哈希表联合维护细节**（算法与数据结构）

### 1. 核心概念速览
**定义**：LRU（Least Recently Used）Cache 是一个容量受限的 key→value 映射，其淘汰决策依赖一个全序：每个条目携带「最近一次被访问的时刻」，容量溢出时淘汰该序上的最小值（最久未访问者）。它不是按时间过期，而是在访问序上做贪心替换。

**本质**：LRU = 哈希表 + 双向链表，两者共享同一份节点对象。哈希表承担「key → 节点」的 O(1) 定址，双向链表承担「访问序」的 O(1) 维护。定位与重排解耦后，二者都成为常数时间操作，整体为 O(1)。单链表不可行：删除任意节点需要前驱，而无索引的单链表求前驱是 O(n)。因此，「双向」是 O(1) 的充分必要条件，不是实现风格问题。

**它解决的问题**：容量受限存储层级中的在线替换决策。Belady 的 MIN 策略需要未来访问序列，物理上不可实现；LRU 只依赖历史，用时间局部性假设近似最优，是在线策略中命中率表现较好的 baseline。

**在整个体系中的位置**：
- 操作系统：页替换（严格 LRU 因需硬件维护访问序而多被 CLOCK/二次机会近似替代）、TLB、CPU cache 的伪 LRU。
- 数据库：InnoDB buffer pool 的改良 LRU（midpoint insertion，新页插入 5/8 处而非头部）、PostgreSQL 的 clock-sweep。
- 中间件：Redis 的 maxmemory-policy allkeys-lru / volatile-lru（采样近似 LRU，非精确）、Memcached 的 slab LRU。
- 网络与前端：CDN 边缘缓存淘汰、浏览器 HTTP 缓存启发式淘汰、构建工具与 Babel/webpack 的模块解析缓存。
- AI 推理：KV Cache 的块级驱逐（vLLM 的 PagedAttention 用块表 + 引用计数 + LRU 类回收）、prompt cache、embedding 缓存。

**为什么必须掌握**：它是「用数据结构组合换取时间复杂度」的范式样板；是检验指针/引用语义是否真正掌握的标尺（悬挂引用、边界节点、节点自持 key 等细节）；其「读操作带写副作用」的性质，直接决定了它在并发与函数式场景下的不可用性，是理解严格 LRU 与工业级近似策略（LRU-K / 2Q / SLRU / W-TinyLFU / CLOCK）分野的起点。

### 2. 底层原理剖析
**一、结构定义与不变量**

节点 node = { key, value, prev, next }
索引 map: key → node 引用（Map/哈希表，均摊 O(1)）
哨兵 head、tail（dummy 节点，永不删除）；head.next 为 MRU，tail.prev 为 LRU

三条必须恒成立的不变量：
1. map.size == 链表中真实节点数（哨兵不计）。
2. 链表的物理顺序 == 访问时刻的降序（MRU → LRU）。
3. 任一节点都能仅凭自身引用被摘除，并仅凭 node.key 从 map 中删除。不变量 3 强制节点必须同时持有 key 和 value。

**二、原子操作（全部 O(1)）**

unlink(n):   n.prev.next = n.next;  n.next.prev = n.prev
   —— 只改两条指针，不触碰 map，不依赖任何查找。

pushFront(n):
   n.prev = head; n.next = head.next;
   head.next.prev = n; head.next = n;
   —— 顺序敏感：必须先写后继的 prev，再写前驱的 next，否则 head.next 被覆盖后原后继引用丢失。

get(k):
   n = map.get(k); if (n == null) return MISS;
   unlink(n); pushFront(n); return n.value
   —— 命中即是写操作，改写全局顺序。这是 LRU 与普通 Map 的根本语义分歧。

put(k, v):
   n = map.get(k)
   if (n != null): n.value = v; unlink(n); pushFront(n); return
   n = new Node(k, v); map.set(k, n); pushFront(n)
   if (map.size > capacity):
       victim = tail.prev; unlink(victim); map.delete(victim.key)

**三、为什么必须用哨兵**

若 head/tail 用 null 表示空，则 unlink 与 pushFront 必须对「删除首元」「删除尾元」「插入空表」分别判空，产生 4~6 条代码路径。哨兵把链表首尾变成永不变化的实体节点，所有节点（含边界）的指针重连路径完全一致，分支数降为 0，错误面同步收敛。代价是 2 个节点的常数额外开销。

**四、与前端已有概念的对照**

1) JS Map 与手写 LRU 是同构的。ES2015 规范要求 Map 按插入顺序迭代（[[MapData]] 是 entry 列表 + 哈希索引）。因此 `map.delete(k); map.set(k, v)` 等价于「把节点移到最新端」，即规范层面已经保证了一条插入序链表。V8 的 OrderedHashMap 内部就是「桶数组（哈希索引）+ 有序条目数组」，条目数组的下标 reloc 就是链表的 next 指针。手写双向链表只是把这层结构显式化。差异在于：V8 的 delete 只把条目置为 hole，需等到条目数达到容量阈值才触发 rehash 压缩，因此 delete 是均摊 O(1) 而偶发 O(n)，且删除的内存不即时回收；手写链表删除是严格 O(1) 且无重建尖峰。这正是生产级实现（lru-cache 库、Redis、Caffeine）不用宿主 Map 的核心原因：尾延迟可预测性。

2) 与 React Fiber 的对照。Fiber 的 child/sibling/return 三指针本质也是「用冗余反向指针换取 O(1) 回溯」：return 指针让「从子节点回到父节点」从 O(depth) 降为 O(1)，与 LRU 用 prev 指针把「求前驱」从 O(n) 降为 O(1) 是同一设计动机。区别在于 Fiber 是树化链表（多分支），LRU 是纯线性表（单分支）。

3) 与浏览器 HTTP 缓存的对照。HTTP 缓存是「key = URL + Vary 头组合」的映射，其淘汰策略由浏览器自行实现（Chrome 基于条目数与体积的启发式），语义上并不等价于严格 LRU；Cache-Control 管的是新鲜度（TTL/校验），不是替换序。二者正交：TTL 决定「能不能用」，LRU 决定「装不下时丢谁」。工程上常见错误是把二者混为一谈。

4) 单线程 ≠ 原子性。Node 中跨 await 的一次 get/put 不是原子的，事件循环会在 await 点插入其他任务，可能观察到中间态（例如 map 已删、链表未摘）。LRU 的每个操作必须是同步临界区。

### 3. 基础代码与实战验证
```text
极简实现（无依赖），关键行标注底层机制：

class Node {
  constructor(key, value) {
    this.key = key;      // 必须持有 key：淘汰时手上只有 tail.prev 这个节点引用，map.delete 需要 key 才能 O(1) 反查
    this.value = value;
    this.prev = null;
    this.next = null;
  }
}

class LRUCache {
  constructor(capacity) {
    this.capacity = capacity;
    this.map = new Map();               // 定址层：key -> Node
    this.head = new Node(null, null);   // 哨兵：head.next 指向 MRU
    this.tail = new Node(null, null);   // 哨兵：tail.prev 指向 LRU
    this.head.next = this.tail;         // 空表也把指针闭合，使 unlink/pushFront 无需判空分支
    this.tail.prev = this.head;
  }

  _unlink(n) {
    n.prev.next = n.next;               // 前驱直接绕过 n，n 的后继被接管
    n.next.prev = n.prev;               // 后继直接绕过 n，n 的前驱被接管
    // 此处不清空 n.prev/n.next：不影响结构正确性，但残留引用会延长对象存活期，生产实现应置 null
  }

  _pushFront(n) {
    n.prev = this.head;                 // ① n 的前驱定为首哨兵
    n.next = this.head.next;            // ② n 的后继定为原 MRU
    this.head.next.prev = n;            // ③ 必须先写后继的 prev：此时 head.next 尚未被覆盖
    this.head.next = n;                 // ④ 再写前驱的 next；若 ③④ 顺序颠倒，原 MRU 引用将永久丢失
  }

  get(key) {
    const n = this.map.get(key);        // 哈希定址，均摊 O(1)
    if (n === undefined) return -1;     // 未命中不改变任何顺序
    this._unlink(n);                    // 读操作改写全局顺序——LRU 与普通映射的语义分歧点
    this._pushFront(n);
    return n.value;
  }

  put(key, value) {
    const exist = this.map.get(key);
    if (exist !== undefined) {
      exist.value = value;              // 原地改值并提升，避免 delete+set 触发哈希表扰动与重新分配
      this._unlink(exist);
      this._pushFront(exist);
      return;
    }
    const n = new Node(key, value);
    this.map.set(key, n);               // 先入 map 再入链表：保证「map 中的节点必在链表中」的不变量不被破坏
    this._pushFront(n);
    if (this.map.size > this.capacity) {
      const victim = this.tail.prev;    // 取最旧节点，O(1)，无需扫描
      this._unlink(victim);
      this.map.delete(victim.key);      // 依赖节点自持 key，否则此处只能 O(n) 反查或维护 value->key 反向索引
    }
  }
}

验证：
const c = new LRUCache(2);
c.put(1, 1); c.put(2, 2);
c.get(1);          // 1 被提升为 MRU，此时序：1 -> 2
c.put(3, 3);       // 超容，淘汰 tail.prev = 2
console.assert(c.get(2) === -1);
console.assert(c.get(1) === 1 && c.get(3) === 3);   // 序：3 -> 1，再 get(3) 后仍是头部

等价实现（依赖 ES 规范的插入序，用于对照）：
get(k) { if (!this.m.has(k)) return -1; const v = this.m.get(k); this.m.delete(k); this.m.set(k, v); return v; }
// 与手写链表的操作序列逐条对应：delete = unlink，set = pushFront。差异在 V8 的 delete 留 hole、需 rehash 压缩。
```

### 4. 常见误区与进阶思考
**误区一：把 LRU 当成「带容量上限的 Map」，认为 get 是只读操作。**
标准 LRU 的每次命中都改写全局访问序，get 与 put 同属写操作。由此产生一连串后果：get 不可在只读事务、不可在遍历中安全调用；并发实现中 get 同样需要写权限（Redis 靠单线程模型免费获得这一点，Caffeine 则必须把重排操作放入 ring buffer 异步批处理，并因此放弃严格 LRU 转向 W-TinyLFU）；不可变/持久化数据结构上无法直接实现 LRU，状态必须显式携带。反过来说，若业务确实不需要「读改序」，应显式改用 FIFO 或 LRU-K，而不是误用 LRU 承担无谓的写开销与锁竞争。

**误区二：节点只存 value，或在 map 中只维护 key→value。**
淘汰路径上的唯一输入是 tail.prev 这个节点引用。若节点不自持 key，就无法在 O(1) 内从哈希表中删除对应条目，只能退化为 O(n) 扫描，或额外维护 value→key 反向索引（value 可重复、可原地修改，反向索引不可靠）。这是手写 LRU 最高频的 bug。同源问题还有：更新已有 key 时用 delete+set 而非原地改值，导致哈希表重建；以及 pushFront 中指针赋值顺序颠倒，导致原 MRU 引用丢失、链表断链。

**误区三（工程层面）：认为宿主 Map 足够，忽略尾延迟。**
V8 的 OrderedHashMap 在 delete 时留下 hole，达到阈值才 rehash 压缩，因此单次操作可能触发 O(n) 重建，且删除的内存不即时回收。QPS 高、key 空间大、删除频繁的场景下，这会表现为周期性的 P99 尖刺。生产实现选择手写链表，换的是延迟可预测性，不是渐近复杂度。

**思考题**

顺序扫描污染（sequential flooding）：一次全表扫描或批量冷数据读取，会把只访问一次的数据依次推到链表 MRU 端，把真实热点全部挤出，此后命中率断崖式下跌。这暴露了严格 LRU 的两个结构性缺陷：无频率记忆（一次访问与一千次访问等价）、无抗污染机制。

请在保持均摊 O(1) 的前提下，设计一种抗扫描的替换策略，并回答：
1. 若引入访问计数（LRU-K，需维护两个时间戳、以第 K 次最近访问排序），淘汰路径如何仍然是 O(1)？需要几个辅助结构？
2. 若改为分区（SLRU / 2Q：probation 段 + protected 段，新条目只进 probation 尾部；或 InnoDB 的 midpoint insertion，新页插入到 old 区头部而非链表头），需要额外维护哪些不变量？分区比例如何影响扫描抗性与突发适应性之间的权衡？
3. 若彻底放弃双向链表，改用 CLOCK（环形单链表 + 每节点 1 bit 引用位 + 时钟指针扫描），时间复杂度退化为什么？为什么操作系统普遍选择这个退化？
4. 进一步：Caffeine 的 W-TinyLFU 用 Count-Min Sketch 做频率准入，其空间为 O(width × depth) 且误差有界。它为什么必须在「准入」而非「淘汰」环节使用频率估计？
