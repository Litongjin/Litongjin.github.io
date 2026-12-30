---
title: "每日基础技术总结 · 2026-12-31 · MySQL 事务隔离级别下的读已提交 (RC) 与可重复读 (RR) 的 MVCC 实现差异"
date: 2026-12-31 07:02:27
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-31 · MySQL 事务隔离级别下的读已提交 (RC) 与可重复读 (RR) 的 MVCC 实现差异

## 📚 今日主题

> **MySQL 事务隔离级别下的读已提交 (RC) 与可重复读 (RR) 的 MVCC 实现差异**（操作系统基础）

### 1. 核心概念速览
## 核心概念速览

**定义**：InnoDB 的 RC（Read Committed）与 RR（Repeatable Read）都基于同一套 MVCC 机制：以“聚集索引当前记录 + undo log 历史版本链”保存可重建的行版本，再用 **ReadView** 判断哪个版本对当前事务可见。两者最本质的差异不是行格式、undo 结构或是否使用 MVCC，而是 **ReadView 的创建与复用时机**：

- **RC**：事务内每一条一致性非锁定读语句都创建新的 ReadView，因此可读到该语句开始前其他事务已经提交的修改。
- **RR**：通常在事务内第一次一致性读时创建 ReadView，并在事务结束前复用，因此后续一致性读不受其他事务新提交版本影响；自身修改仍然可见。

ReadView 是**事务可见性快照**，不是数据快照，不会复制表或数据库。MVCC 主要解决一致性读与并发写之间的冲突：普通 SELECT 可以读取历史版本而不加行锁、不阻塞普通写；写—写冲突及当前读仍依赖锁。

该机制位于 InnoDB 存储引擎的并发控制层，与 undo log（回滚及历史版本）、redo log（崩溃恢复）、锁和 purge（旧版本回收）协同工作。它是后端接口一致性、连接池长事务、任务调度、缓存与数据库协同、AI 数据管道写入正确性的基础；不理解 ReadView，就无法准确判断一次查询为何读到旧值、为何出现幻读，以及长事务为何导致 undo 膨胀。

### 2. 底层原理剖析
## 底层原理剖析

### 1. 行版本与 ReadView

聚集索引记录包含隐藏的事务信息，核心包括：

- `DB_TRX_ID`：最后修改该版本的事务 ID。
- `DB_ROLL_PTR`：指向 undo 信息，用于逆向重建前一个版本。

更新通常修改聚集索引当前记录，同时把重建旧版本所需的信息写入 undo log；版本链不是预先保存的若干完整行副本。

ReadView 的关键字段为：

- `creator_trx_id`：创建该 ReadView 的事务 ID，自身修改必须可见。
- `m_ids`：创建 ReadView 时仍活跃的读写事务 ID 集合。
- `up_limit_id`：创建时最小活跃事务 ID；无活跃事务时取 `low_limit_id`。
- `low_limit_id`：下一个待分配的事务 ID；大于等于它的修改属于快照之后产生的事务。

可见性判断可精确表示为：

visible(rv, trx_id):
    if trx_id == rv.creator_trx_id:
        return true                         // 本事务自己的修改
    if trx_id < rv.up_limit_id:
        return true                         // 快照创建前已经提交
    if trx_id >= rv.low_limit_id:
        return false                        // 快照创建后才出现的事务
    return trx_id not in rv.m_ids            // 曾活跃则不可见，否则已提交、可见

一次一致性读的抽象流程为：

consistent_select:
    if isolation == RC:
        rv = new_read_view()                // 每条语句重新获取事务提交边界
    else:
        rv = tx.read_view ?? new_read_view() // RR 首次创建，之后复用

    version = clustered_index_current_version
    while version exists:
        if visible(rv, version.trx_id):
            return visible_delete(version) ? NOT_FOUND : version.value
        version = rebuild_previous_version(version.roll_ptr)
    return NOT_FOUND

因此，RC 第二次 SELECT 能看到新提交值，是因为**换了 ReadView**；RR 仍看到旧值，是因为**沿用旧 ReadView 并沿 undo 链找到旧版本**，并非数据库缓存了第一次查询结果。

### 2. MVCC 不等于全部读写语义

`UPDATE`、`DELETE`、`SELECT ... FOR UPDATE`、`SELECT ... FOR SHARE` 属于当前读或基于当前读的写操作：它们面向最新已提交记录并加锁，不会为了服从旧 ReadView 而更新历史版本。

- RC 的普通一致性读在下一条语句可看到新提交的行或插入，因此可能出现同一事务内不同语句结果不同。
- RR 的一致性读通过固定 ReadView 避免其他事务提交造成的快照变化。
- RR 的当前读通常通过 next-key lock 锁定扫描记录及间隙，阻止其他事务向扫描区间插入；RC 通常只加记录锁，不在普通搜索和索引扫描中加间隙锁，但外键检查、重复键检查等存在例外。间隙锁属于锁机制，不是 ReadView 的一部分。

### 3. 生命周期与代价

purge 只能删除不再被任何潜在 ReadView 需要的旧版本。长时间持有 RR ReadView 会延长历史版本的生命周期，可能造成 undo history 增长、版本链变长、存储膨胀及维护成本上升。RC 的语句级 ReadView 通常缩短这一约束时间，但不能替代及时提交事务。

与前端不可变数据相比，Redux/Immer 的不可变 state 由 JavaScript 对象引用保留历史值，GC 按可达性回收；InnoDB 则通过事务 ID 和活跃事务集合执行跨事务可见性判定，并由 purge 按所有 ReadView 的需求回收版本。`const`、`Object.freeze` 只约束绑定或对象修改，与 ReadView 固定“事务可见性边界”不是同一机制。

### 3. 基础代码与实战验证
```text
## 基础代码与实战验证

以下实验只需 MySQL/InnoDB 和两个独立连接 A、B，不依赖任何框架。准备测试表，并令 B 保持自动提交：

DROP TABLE IF EXISTS mvcc_t;
CREATE TABLE mvcc_t (
    id BIGINT PRIMARY KEY,
    v   INT NOT NULL
) ENGINE = InnoDB;
INSERT INTO mvcc_t(id, v) VALUES(1, 10);
B> SET autocommit = 1;

### 实验一：RC 的语句级 ReadView

A> SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
A> START TRANSACTION;
A> SELECT v FROM mvcc_t WHERE id = 1;
   -- 返回 10；本语句创建 ReadView RV1

B> UPDATE mvcc_t SET v = 20 WHERE id = 1;
   -- 自动提交；当前记录变为 20，旧值 10 可由 undo 重建

A> SELECT v FROM mvcc_t WHERE id = 1;
   -- 返回 20；本语句创建 RV2，B 已提交，新版本可见
A> COMMIT;

### 实验二：RR 复用 ReadView，但当前读读取最新版本

B> UPDATE mvcc_t SET v = 10 WHERE id = 1;  -- 重置并提交

A> SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
A> START TRANSACTION;
A> SELECT v FROM mvcc_t WHERE id = 1;
   -- 返回 10；第一次一致性读创建 RV，之后事务内复用

B> UPDATE mvcc_t SET v = 30 WHERE id = 1;
   -- 自动提交；A 的 RV 不因此改变

A> SELECT v FROM mvcc_t WHERE id = 1;
   -- 仍返回 10；B 的版本对旧 RV 不可见，沿 undo 链读取旧版本

A> SELECT v FROM mvcc_t WHERE id = 1 FOR UPDATE;
   -- 返回 30；这是当前读，读取并锁定最新已提交记录，不返回历史版本 10
A> COMMIT;

补充验证 RR 的懒创建：A 执行 `START TRANSACTION` 后先不做一致性读，B 提交一次 UPDATE，随后 A 才执行第一条普通 SELECT；A 能看到 B 的修改，因为 ReadView 是在这条 SELECT 时才创建。若需要显式在事务启动时建立快照，应使用 `START TRANSACTION WITH CONSISTENT SNAPSHOT`。
```

### 4. 常见误区与进阶思考
## 常见误区与进阶思考

### 误区 1：RR 是在 BEGIN 时复制一份数据库，并且事务内所有读取都使用旧快照

实际上 ReadView 通常由第一次一致性读懒创建，且只保存事务可见性元数据。RR 中普通 SELECT 与 `FOR UPDATE` 可能分别得到旧版本和最新已提交版本；把二者混为一谈，会错误分析“先查询、再更新”的业务并发问题。

### 误区 2：RC 与 RR 的差异就是锁强弱，或者 RR 长事务没有额外成本

两者的 MVCC 版本链相同，核心分流点是 ReadView 生命周期；锁差异主要影响当前读和写入并发。RR 也不能笼统表述为“彻底消除所有场景下的幻读”：一致性读依靠固定快照，当前读则依靠扫描区间上的 next-key lock。长 RR 事务还可能阻碍 undo purge，问题不只表现为某一次查询变慢。

### 进阶思考题

RR 事务 T1 第一次普通 SELECT 读到 `v=10`；T2 随后将其改为 `20` 并提交；T1 接着执行 `UPDATE mvcc_t SET v = v + 1 WHERE id = 1`，再执行普通 SELECT。结果应是 `11` 还是 `21`，ReadView 是否发生了变化？

**判定要点**：结果应为 `21`。UPDATE 先以当前读取得并锁定最新已提交版本 `20`，再生成属于 T1 的新版本 `21`；之后的普通 SELECT 仍复用原 ReadView，但 `creator_trx_id` 使 T1 自己的修改可见。这里既不是 ReadView 被重建，也不是在旧快照 `10` 上执行了更新。
