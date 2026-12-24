---
title: "每日基础技术总结 · 2026-12-25 · Rust 所有权系统中的借用检查器如何防止悬垂指针与数据竞争"
date: 2026-12-25 07:01:59
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-25 · Rust 所有权系统中的借用检查器如何防止悬垂指针与数据竞争

## 📚 今日主题

> **Rust 所有权系统中的借用检查器如何防止悬垂指针与数据竞争**（操作系统基础）

### 1. 核心概念速览
**定义**：借用检查器（borrow checker）是 rustc 在 MIR（Mid-level IR，带控制流图的无类型化中间表示）上执行的一遍 **静态约束求解**，属于类型检查的一部分，编译期完成，零运行时开销。它检查的对象是「借用」（loan，即 `&T` / `&mut T` 以及由它派生的重借用），检查的目标是两条不变量：

1. **别名 XOR 可变**（aliasing XOR mutability）：在任一 program point，对同一 place 要么存在任意多个共享借用 `&T`，要么存在唯一的可变借用 `&mut T`，互斥。
2. **引用始终有效**：对 `&'a T` 的每一次使用点都必须落在 region `'a` 内，且 `'a` 不得超出被借用 place 的存活区间。

**它解决什么问题**：
- 不变量 2 ⇒ 编译期排除**悬垂指针**（use-after-free / return-of-local / iterator invalidation），即时间维度的空间安全。
- 不变量 1 ⇒ 编译期排除 safe 代码中的**数据竞争**（data race）——因为写权限是唯一的，不可能出现「两个线程同时持有指向同一 place 的写引用」。配合 `Send`/`Sync` 两个 auto trait，单线程内的别名规则被提升为跨线程的并发安全证明，这就是 Rust「fearless concurrency」的实现机制。

**在体系中的位置**：它处在「源码 → HIR → MIR（借用检查、drop check）→ LLVM IR」这条流水线的中段，与 MIR 上的其他数据流分析（活跃变量、常量传播）同构。从谱系上看，它是所有权类型系统（ownership type / alias type，思想源自线性逻辑、Cyclone、分离逻辑）的工程化落地，是介于「运行时追踪式 GC（Java/Go/JS）」与「完全人工 free（C）」之间的第三条路径：**把内存与并发的正确性证明前移到编译期，运行时只剩确定性的 RAII 析构**。

**为什么专业工程师必须掌握**：Rust 已成为 AI 基础设施的主流系统层语言（tokenizers、arrow-rs、polars、candle、推理/向量检索引擎），这些场景共同的特征是**零拷贝的 buffer/tensor view** —— 而 view 的本质就是借用。不能精确推理 region 与别名约束，就无法写出正确的零拷贝接口（例如返回切片、跨线程共享权重、自引用结构），只能退化为 `clone()` + `Arc<Mutex<_>>` 全局加锁，性能模型直接崩塌。

### 2. 底层原理剖析
### 一、类型层面的两个维度

- **所有权**：每个值有唯一 owner，owner 离开作用域触发 `drop`。类型层面值为 **affine**（可移动、可选消费），而非 linear（强制消费）。移动 = 按位拷贝 + 源失效，是无运行时开销的语义标记。
- **借用**：`&'a T` / `&'a mut T` 中的 `'a` 是**生命周期参数，即 region 变量**，不是运行时值，不占内存。它在类型检查期被求解为「program point 的集合」。

### 二、region 与约束生成（核心机制）

借用检查器可归结为一个包含约束系统，输入是 MIR 的 CFG：

```text
输入：MIR（基本块 + 语句 + 终止子）
1) 变量生成：每个引用类型 &'a T 引入 region 变量 ρ；每个 place 有 live_range(place)
2) 约束生成（按语句/终止子遍历）：
   use(r) @ point p            ⇒  p ∈ ρ_r                    // loan liveness（借用必须在其所有使用点存活）
   &ρ (place) @ point p        ⇒  live_range(place) ⊇ ρ       // 引用不得悬垂（outlives）
   &'a T 的 well-formedness    ⇒  T : 'a                      // 被借用者必须活得比借用长
   子类型 &'a T <: &'b T       ⇒  ρ_a ⊇ ρ_b                    // 协变 ⇒ 方向反转
   调用 f(x: &'a mut T)        ⇒  实参 region ⊇ 'a 且 loan 在调用点 live
   drop(place)                 ⇒  该 place 上不得有 live loan   // 与 drop check 联动
3) 求解：在 CFG 上做包含关系的不动点迭代，取最小解（这就是 NLL 的 region 推断）
4) 校验：对每个 program point p，收集此刻 live 的 loan；
   若某 place 同时存在 mutable loan 与其他 loan ⇒ E0499 / E0502
   若 p ∈ ρ_r 但 p ∉ live_range(place)          ⇒ E0515 / E0597
```

关键点：**NLL（non-lexical lifetimes）把 region 定义为「使用点的活跃区间 liveness」，而非词法作用域**。因此借用在其最后一次使用处即结束，`let r = &v[0]; ... ; v.push(1);` 只要 `r` 不再被使用就合法。`two-phase borrow` 进一步放宽了 `v.push(v.len())` 这类「先取 `&mut` 再取 `&`」的自引用调用。

### 三、为什么这两条不变量足以排除数据竞争

数据竞争的形式定义：两个内存访问 a1、a2 作用于同一位置，至少一个是写，未被 happens-before 排序，且至少一个非原子。

Rust 的推导链：

```text
safe 代码中，同一 place 在同一时刻只可能有一个写者（&mut 唯一）或全是读者（&）
↓ 跨线程传递该引用需要
&T : Send  ⟸ T : Sync      （共享引用可跨线程 ⇔ 被指类型线程安全）
&mut T : Send ⟸ T : Send   （独占引用可跨线程 ⇔ 被指类型可移动）
↓ 而 T : Sync 是 auto trait，由字段类型归纳推导，遇到 UnsafeCell 即被打破
Cell/RefCell/Cell 家族 ⇒ !Sync ⇒ Rc ⇒ !Send ⇒ 编译期拒绝跨线程共享可变
```

因此 safe Rust 中「无同步的共享可变」在类型层面不可表达，数据竞争被静态排除。`RefCell` 把「别名 XOR 可变」下移到运行时：违反时 **panic**，而不是 UB；`Mutex` 则用运行时互斥重新提供唯一的 `&mut`，从而重新满足不变量 1。unsafe / `UnsafeCell` / 裸指针是显式退出该证明系统的口子，此时不变量由程序员用文档与 `SAFETY` 注释承担。

### 四、与前端已有概念的差异

- **TS 的 `interface` vs Rust 的 trait**：TS 是**结构化 + 类型擦除**，接口只描述运行时对象的 shape，编译后完全消失；不携带所有权、生命周期、可变性任何信息，因此永远无法回答「这个引用是否还指向活着的内存」。JS 靠 GC 保证 no dangling，代价是析构不确定 + 共享可变状态无约束。Rust 的 trait 参与单态化与代码生成（编译期真实存在），而借用检查本质是**把「类型」扩展成「带 region 与可变性标注的类型」**，这在 TS/Java 的类型系统里没有对应物。
- **与 JS 并发模型**：JS 单线程 + 事件循环，无并行共享内存，因此**没有 data race，但完全存在 race condition**（`await` 边界处的交错）。Rust 消除的恰恰是 data race，同样不消除 race condition——两者是不同层次的概念，这是最常被混淆的一点。
- **与 Java 内存模型**：JMM 用 happens-before + `volatile`/`synchronized` 在**运行时/规范层面**约束可见性与重排序；编译器不做别名约束检查，`a.x` 与 `b.x` 是否同一对象只有运行时知道。Rust 在**编译期就把别名结构证明了**，这是本质差异：Java 是「允许任意别名，靠同步原语救」，Rust 是「禁止危险别名，危险形态需显式构造」。

### 五、边界

借用检查器**不检查**：死锁、逻辑竞态、原子性缺失、内存泄漏（`Box::leak` 合法地产生 `&'static mut T`）、以及 `unsafe` 块内的任何不变量。它也不是健全性（soundness）的全部——`drop check`、variance 检查、`Pin` 的 `!Unpin` 约束共同构成完整的健全性防线。

### 3. 基础代码与实战验证
```text
// ===== ① 悬垂指针：region 无法构造出满足所有约束的解 =====
fn dangling() -> &i32 {       // E0106: 缺少生命周期参数，outlives 约束无解
    let x = 5;
    &x                        // E0515/E0515: 被借用 place x 的 live_range 止于函数尾，
}                             // 而返回值的 region 必须覆盖调用方使用点 ⇒ 约束冲突

fn no_extension() {
    let r: &i32;
    {
        let x = 5;
        r = &x;               // E0597: 要求 live_range(x) ⊇ ρ_r，但 ρ_r 包含下一个使用点
    }
    println!("{}", r);       // 使用点 p：p ∈ ρ_r 且 p ∉ live_range(x) ⇒ 拒绝
}

// ===== ② 别名 XOR 可变：共享 loan 存活期间冻结 place =====
fn aliasing_rejected() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];        // 对 place v[..] 建立 shared loan L1，ρ_first 起始于此
    v.push(4);                // E0502: push 需要 &mut v（mutable loan L2）；L1 与 L2 在该点并存
    println!("{}", first);   // 正是此行让 L1 在 push 点仍然 live（NLL 按 liveness 而非词法作用域）
}

fn aliasing_ok() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];
    println!("{}", first);   // L1 的最后一次使用点，ρ_first 到此收缩结束
    v.push(4);                // 此处 L1 已不 live，mutable loan 合法 ⇒ 编译通过
}

fn double_mut_rejected() {
    let mut x = 0;
    let a = &mut x;
    let b = &mut x;           // E0499: 同一 place 上不允许两个并存的 mutable loan
    *a += 1;
    *b += 1;
}

// ===== ③ 数据竞争：Send/Sync 是 auto trait，按字段类型归纳推导 =====
use std::cell::RefCell;
use std::rc::Rc;
use std::sync::{Arc, Mutex};
use std::thread;

fn not_send() {
    let rc = Rc::new(0);
    thread::spawn(move || {   // E0277: Rc<i32> 未实现 Send（非原子引用计数，跨线程 clone 即 data race）
        println!("{}", rc);
    });
}

fn safe_concurrency() {
    let shared = Arc::new(Mutex::new(0));
    let s2 = Arc::clone(&shared);
    thread::spawn(move || {   // Arc<Mutex<i32>> : Send + Sync ⇒ 通过（T:Mutex 内部含 UnsafeCell，但手工实现 Sync）
        *s2.lock().unwrap() += 1; // 唯一 &mut 由 Mutex 在运行时颁发，重新满足不变量 1
    })
    .join()
    .unwrap();
}

// ===== ④ RefCell：把编译期检查下移到运行时，违反则 panic（非 UB） =====
fn runtime_checked() {
    let c = RefCell::new(0);
    let a = c.borrow();       // 运行时记录 shared borrow 计数 = 1
    let b = c.borrow_mut();   // 编译通过；运行时 panic: already borrowed
    let _ = (&a, &b);
}

// ===== ⑤ 注意：编译通过 ≠ 无竞态，借用检查器只排除 data race =====
// Mutex 内部的 check-then-act 若跨越两次 lock()，仍是合法编译的 race condition。
```

### 4. 常见误区与进阶思考
**误区 1：把借用检查理解为运行时机制，或把它等同于 GC。**
借用检查完全发生在编译期（MIR 上的约束求解），产物中没有任何检查代码，是真正的零开销。同时 Rust 的回收仍是**确定性的 RAII 析构**，不是追踪式 GC——二者解决的问题层次都不同：GC 解决「何时释放」，借用检查解决「是否还有效 / 是否被非法共享」。由此派生的次生误区是「编译通过 ⇒ 并发正确」：借用检查器只证明 safe 代码中不存在 data race，对**死锁、逻辑竞态（check-then-act、TOCTOU）、跨多次 `lock()` 的原子性缺失、内存泄漏**一概不负责，`Mutex<Vec<_>>` 里做「读长度再 push」依旧可以写出错误程序。

**误区 2：认为生命周期标注会「延长」对象寿命，或认为 region 等于词法作用域。**
`'a` 只是**约束符号**，标注不产生任何运行时代码，也不能延长任何东西——它只是把「谁必须比谁活得久」显式化，供求解器验证。`fn f<'a>(x: &'a i32) -> &'a i32` 并未延长 `x` 的寿命，只是声明返回值与入参共享同一 region，调用方能否使用取决于实参本身。同理，`'static` 的含义是「约束上要求足够长」，而非「在静态区」：`Box::leak` 可以在堆上合法地产生 `&'static mut T`（以泄漏为代价），而 `let r: &'static i32 = &LOCAL;` 依然报错。另一个常见混淆是把 NLL 当作「作用域结束才释放借用」——恰恰相反，region 由 liveness 决定，最后一次使用后立即结束；`v.push(v.len())` 能通过是因为 two-phase borrow，而非 NLL 的放宽。

**思考题（检验是否真正理解约束求解与 variance）：**
`&T` 对 `T` 是**协变**（covariant），而 `&mut T` 对 `T` 是**不变**（invariant）。请从借用检查器约束的方向性（`&'a T <: &'b T ⟺ ρ_a ⊇ ρ_b`）出发，说明为什么 `&mut T` 的不变性是健全性（soundness）的必要条件，并构造一个**若允许 `&mut T` 协变就会产生 use-after-free** 的最小反例。（提示：考虑把 `&'short str` 通过 `&mut &'short str → &mut &'static str` 的协变转换传给某个写 `'static` 数据的函数，随后再从原位置读出该引用。并进一步解释：`fn g<'a, 'b: 'a>(x: &'a mut &'b i32)` 相比 `fn f<'a>(x: &'a mut &'a i32)` 多出的 `'b: 'a` 约束，为什么恰好是写入操作 `*x = ...` 所必需的那条 outlives 约束。）
