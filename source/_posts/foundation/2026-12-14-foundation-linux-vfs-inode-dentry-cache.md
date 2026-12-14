---
title: "每日基础技术总结 · 2026-12-14 · Linux VFS (Virtual File System) 层在 inode 查找与 dentry 缓存中的作用"
date: 2026-12-14 09:42:02
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-14 · Linux VFS (Virtual File System) 层在 inode 查找与 dentry 缓存中的作用

## 📚 今日主题

> **Linux VFS (Virtual File System) 层在 inode 查找与 dentry 缓存中的作用**（操作系统基础）

### 1. 核心概念速览
**定义（本质）**：VFS 是 Linux 内核中位于系统调用层与具体文件系统实现之间的一层运行期抽象与元数据缓存层。它以四个核心对象（super_block、inode、dentry、file）加两组操作表（inode_operations、file_operations）把 ext4/xfs/btrfs/tmpfs/overlayfs/nfs/proc/socket 等异构实现归一化为同一套语义，使 open/stat/readlink/rename 等系统调用的签名与实现无关。

**它解决的两个问题**：
1. 接口归一：上层只依赖 VFS 的语义约定，新增文件系统只需实现 super_operations 与 inode_operations，不回改系统调用层与其它子系统（page cache、mmap、fd 表、epoll、inotify 全部建立在 VFS 之上）。
2. 路径解析成本：路径解析是 O(深度) 次“目录项查找”。不做缓存时，每次 open 都要逐级读取父目录的数据块。dentry cache 把 (parent dentry, name) 到 inode 的绑定结果留在内存，使热路径降为一次哈希查找，inode cache 则保证同一 inode 在多个 dentry 指向它时（硬链接、多次挂载）只在内存里存在一份权威元数据。

**在体系中的位置**：syscall 层 -> VFS（路径解析、dcache、inode cache；与 page cache 通过 inode->i_mapping 协作）-> 具体文件系统 -> buffer/block 层 -> 设备。VFS 是“命名空间与文件对象”的唯一权威模型，一切上层语义（动态链接器加载 .so、容器镜像的 overlay 合并、/proc 与 /sys 的伪文件、文件锁、fsync 语义）都在此定型。

**为什么必须掌握**：进程/容器冷启动、构建系统、服务启动时的 I/O 抖动，主要成本常在路径解析与元数据回读；容器安全与隔离（mount namespace、bind mount、overlayfs 的 upper/lower）本质是 dentry/vfsmount 拓扑；诊断 ENOENT / ESTALE / ELOOP / “文件已删除但空间未释放”这类问题，缺少 dcache 模型只能靠猜测。

### 2. 底层原理剖析
## 一、四个对象的职责边界
- **super_block**：一个已挂载的文件系统实例，持 s_op、s_root（根 dentry）、s_dev、s_blocksize。绑定挂载与同一设备的多次挂载会生成多个 super_block 或 vfsmount。
- **inode**：以 (sb, i_ino) 唯一标识一个文件实体，持元数据（i_mode/i_size/i_nlink/i_uid/i_mtime）、i_op（lookup/create/rename/link…）、i_fop（read_iter/write_iter/mmap…）、i_mapping（address_space，接入 page cache）。**inode 不含名字**。
- **dentry**：表示一次“命名绑定”，语义 key 是 (d_parent, d_name) 二元组，value 是 d_inode 指针。它是内存目录树的节点，本身不是路径字符串。
- **file**：一次 open 的实例，fd 表项指向它，持 f_pos/f_flags/f_op/f_path(含 vfsmount+dentry)。多个 file 可指向同一 dentry/inode。

不变量：
1. 一个 inode 可被多个 dentry 引用（硬链接，通过 inode->i_dentry 别名链表串联）；
2. 一个 dentry 至多绑定一个 inode，d_inode == NULL 即 negative dentry（缓存了“此名字不存在”）；
3. 路径不是内核对象，解析是沿 dentry 树的逐段下降，每段都可能跨越挂载点（dentry 上不一定有 vfsmount，需查 mount hash）。

## 二、dcache 的组织
- **哈希表 dentry_hashtable**：hash(d_parent, d_name, len) & mask 定位桶，桶内拉链，比较为长度加 memcmp。查找复杂度 O(1) 加一段字符串比较。
- **树形结构**：d_parent 与 d_subdirs 把已缓存的 dentry 连成部分目录树；未被访问过的分支在内存中完全不存在（不存在“整目录树常驻”这回事）。
- **LRU 与回收**：d_lockref 引用计数归零后挂入 dentry_unused 链表，内存压力下由 shrink_dentry_list 回收；dentry 若仍是 positive 会顺带衰减 inode 引用。
- **状态机**：positive（d_inode != NULL）/ negative / unhashed（被 unlink 或 rename 摘出哈希链但仍被打开或引用，此时路径不可达但对象存活）。

## 三、路径解析：RCU-walk 快路径 加 ref-walk 慢路径
```
dentry *path_walk(path):
    parent = (path 绝对 ? fs->root : fs->pwd)      # 起点 dentry
    for name in split(path):                       # 逐段（/ 分隔）
        if name == "." or "..": 处理点与父（.. 受 mount 与 chroot 约束）

        # --- 快路径：无锁读者 ---
        seq = read_seqbegin(&rename_lock)          # 保护 d_parent 链的稳定性
        dentry = __d_lookup_rcu(parent, name)      # 原子读哈希链，不取锁
        if dentry and is_positive(dentry) and not needs_revalidate(dentry):
            if d_seq 校验失败: goto retry_slow      # 期间发生 rename 则重试
            parent = dentry; continue

        # --- 慢路径：取引用并持锁 ---
        retry_slow:
        dentry = d_lookup(parent, name)            # 持 d_lock 重查，成功则 dget 增引用
        if dentry == NULL:
            dentry = d_alloc(parent, name)         # 分配并挂入 parent->d_subdirs；初始 negative
            inode  = parent->d_inode->i_op->lookup(parent->d_inode, dentry, flags)
                                                   # 真正下探到具体文件系统读目录数据块
            d_splice_alias(inode, dentry)          # 双向绑定：dentry->d_inode、inode->i_dentry；
                                                   # 命中已存在 inode 时把别名接入，避免重复 dentry
        if dentry 是 symlink and 未到解析上限(40): 递归解析目标，超限返回 ELOOP
        if dentry 是挂载点: parent = 该 vfsmount 的 s_root，继续
    return parent
```
要点：**慢路径才调用 i_op->lookup 触碰磁盘**；快路径只做哈希表查找与引用计数，这是热路径 ns 级、冷路径 us 级差距的来源；negative dentry 让重复访问不存在路径也不必反复回读父目录。rename 只对受影响的那个 dentry 做 d_rehash（从旧桶摘下挂到新桶），不触碰整表。

## 四、inode cache 的独立职责
inode_hash 以 (sb, i_ino) 为索引，iget5_locked/ilookup 命中即复用。它解决的是“同一文件实体被多个 dentry 指向”（硬链接、NFS 的 filehandle）时的一致性问题：dcache 给出 dentry 到 inode 的直接指针，inode cache 保证该指针背后是唯一对象，避免两份互相矛盾的 i_size、i_nlink。二者是互补的两级缓存，不可互相替代。

## 五、与前端已有知识的结构对应
- **VFS 的操作表并非 TS interface**：TS interface 是纯编译期的结构化类型，运行时完全擦除，零字节、零分派成本；VFS 的 struct inode_operations 是一份实打实存放在内存中的函数指针表，每次 read 都要经 file->f_op->read_iter 的间接调用，可运行期替换（overlayfs 包装下层 fs、FUSE 把调用转发到用户态）。它更接近 Java interface 在 JVM 中的 vtable 分派，但没有类型检查、没有继承层次，纯靠命名约定。
- **dcache 对应前端“解析结果 memoize”**：但 key 是 (父节点, 段名) 而非完整路径串，等价于路由 trie 的逐节点缓存，而非整串 URL 的哈希缓存；这直接决定了 rename 只需重挂一个节点、硬链接天然可表达。
- **symlink 对应 HTTP 302 / 路由 rewrite；mount 对应前缀挂载的子应用；overlayfs 对应洋葱式中间件链**；但注意 dentry 属于具体 vfsmount（bind mount 会复制 dentry 拓扑），因此同一路径在不同 mount namespace 下的语义不同。

### 3. 基础代码与实战验证
```text
/* ===== 1. 观测 dcache 命中与未命中的成本差 ===== */
/* gcc -O2 -o dcache_probe dcache_probe.c */
#define _GNU_SOURCE
#include <stdio.h>
#include <fcntl.h>
#include <time.h>
#include <unistd.h>
#include <sys/stat.h>

static double now_ns(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);   /* 单调时钟，排除墙钟调整干扰 */
    return (double)ts.tv_sec * 1e9 + (double)ts.tv_nsec;
}

int main(int argc, char **argv) {
    const char *path = argv[1];
    const int N = 100000;
    struct stat st;
    double t0, t1;

    t0 = now_ns();
    for (int i = 0; i < N; i++)
        stat(path, &st);                   /* 每次都要走 VFS 路径解析：
                                              dcache 命中 -> 哈希链查找 + d_lockref 加解引用；
                                              未命中 -> 进慢路径，调用 i_op->lookup 读目录块 */
    t1 = now_ns();
    printf("stat     %8.1f ns/op\n", (t1 - t0) / N);

    t0 = now_ns();
    for (int i = 0; i < N; i++) {
        int fd = open(path, O_PATH | O_NOFOLLOW); /* O_PATH：只做路径解析并生成 struct file，
                                                     f_path.dentry 即命中的 dentry；
                                                     不调用 f_op->open，把“查找”与“打开”成本分离 */
        if (fd >= 0) close(fd);
    }
    t1 = now_ns();
    printf("O_PATH   %8.1f ns/op\n", (t1 - t0) / N);

    t0 = now_ns();
    for (int i = 0; i < N; i++)
        stat("/tmp/__no_such_file__", &st);  /* 首次失败后留下 negative dentry，
                                              后续仍走 d_lookup 但不再回读父目录数据块 */
    t1 = now_ns();
    printf("ENOENT   %8.1f ns/op (negative dentry)\n", (t1 - t0) / N);
    return 0;
}

/* ===== 2. 在真实内核上验证缓存效果 ===== */
/* 全局 dcache 规模：nr_dentry  nr_unused  age_limit  want_pages */
cat /proc/sys/fs/dentry-state

/* slab 中 dentry / inode 对象数（active_objs / num_objs），可见 dcache 是独立 slab 缓存 */
grep -E '^(dentry|inode_cache)' /proc/slabinfo

/* 热态基线 */
./dcache_probe /usr/lib/x86_64-linux-gnu/libc.so.6

/* 1=page cache  2=dentry+inode  3=两者；清掉元数据缓存后 ns/op 应显著上升 */
echo 2 | sudo tee /proc/sys/vm/drop_caches
./dcache_probe /usr/lib/x86_64-linux-gnu/libc.so.6

/* 追踪一次冷路径解析实际触发的系统调用与解析段数 */
sudo strace -c -e trace=openat,newfstatat,readlink ./dcache_probe /usr/lib/x86_64-linux-gnu/libc.so.6
```

### 4. 常见误区与进阶思考
**误区 1：把 dcache 当成“绝对路径字符串到 inode”的缓存。** 真实 key 是 (d_parent, d_name) 二元组，这不是实现细节而是语义前提：rename 只需对受影响的那个 dentry 做 d_rehash，不必失效整条路径前缀；硬链接下同一 inode 拥有多个 dentry（i_dentry 别名链表），路径多样性是常态；bind mount 与 mount namespace 会复制 dentry 拓扑，同一路径串在不同 namespace 下指向不同对象。推论：不能用路径字符串判定文件身份（用 st_dev + st_ino），不要假设 getcwd() 是常数时间（它要沿 d_parent 回溯，且必须处理并发 rename 的竞态）。

**误区 2：把 dcache 与 page cache 混为一谈，认为 stat 命中 dcache 就意味着数据在内存。** dcache/inode cache 缓存的是元数据与解析结果；文件内容由 inode->i_mapping（address_space + xarray）管理。drop_caches 的 1（page cache）与 2（dentry+inode）是两条独立路径，清 2 不会清内容页，清 1 也不影响路径解析速度。第二个常见变体：认为 VFS 是零成本抽象，实际上每次 read/write 都额外经过 f_op->read_iter 的间接分派，overlayfs/FUSE 这类元数据转发层会让路径解析成本成倍上升，这正是容器内大量小文件操作变慢的机制性原因。

**思考题**：rename(2) 会在持有 rename_lock（seqlock）的情况下把 dentry 从旧哈希链摘下、改写 d_parent 并挂入新链，而 RCU-walk 是完全无锁的读者。请解释：为什么“给每个 dentry 一个 d_seq 序号，并在 rename 期间用 rename_lock 的序号使读者检测到冲突后重试”就足以保证无锁读者不会观察到半更新的状态，而不需要给整张 dentry_hashtable 加锁？进一步：unlink 一个正被打开的文件时，为什么必须把 dentry 置为 unhashed（移出哈希链、路径不可达）而不能直接释放它，磁盘空间又是在什么条件下才真正回收？
