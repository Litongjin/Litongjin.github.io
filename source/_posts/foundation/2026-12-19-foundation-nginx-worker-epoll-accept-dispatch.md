---
title: "每日基础技术总结 · 2026-12-19 · Nginx Worker 进程的多路复用架构与事件驱动的 accept() 延迟分发"
date: 2026-12-19 07:00:43
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-19 · Nginx Worker 进程的多路复用架构与事件驱动的 accept() 延迟分发

## 📚 今日主题

> **Nginx Worker 进程的多路复用架构与事件驱动的 accept() 延迟分发**（操作系统基础）

### 1. 核心概念速览
Nginx 的运行期模型可以归结为四个原语的组合：一个 master 进程、N 个 worker 进程、每个 worker 内一个单线程事件循环、每个 worker 内一个独立的 epoll 实例。master 在 fork 之前完成 `socket()/bind()/listen()`，fork 只复制 fd 表项，父子进程指向同一个 `struct file` → 同一个 inode → 同一个内核 listen socket，因此所有 worker 共享同一份 accept 队列（`icsk_accept_queue`）。

该架构解决的问题：以「一连接一线程/进程」模型（Apache prefork）为参照，每连接的内核栈（默认 8MB 虚拟区）、上下文切换、调度器压力在万级并发时不可接受。用 epoll 把「等待哪些 fd 就绪」下沉到内核的红黑树 + 就绪链表，用户态只需一次 `epoll_wait` 拿回就绪集合，使单线程可服务数万连接（C10K 的工程解法）。

「accept() 延迟分发」包含两个正交维度，都必须掌握：
1) 空间维度——谁去 accept：`accept_mutex`（共享内存 trylock，动态把 listen fd 挂载/摘除出自己的 epoll）、`EPOLLEXCLUSIVE`（内核 4.5+，唤醒时只挑一个等待者）、`SO_REUSEPORT`（每 worker 独立 listen socket + 内核四元组 hash 分发）。目的是消除惊群（thundering herd）。
2) 时间维度——何时 accept：`listen ... deferred` → `TCP_DEFER_ACCEPT`，内核把「三次握手完成」与「该连接收到首个数据报文」解耦，握手完成不再唤醒等待者，只有真正会说话的连接才进入事件循环。

在整个体系中的位置：这是 OS 网络栈（socket 结构、等待队列 wake_up 语义）→ 网络编程（非阻塞 IO + IO 多路复用）→ 服务器架构（进程模型、负载分发、背压）三层的交汇点。Redis 单线程事件循环、Node/libuv、Envoy、Kafka 网络层复用的是同一组原语；不理解 accept 队列与唤醒语义，就无法解释「连接建立成功但请求超时」「backlog 溢出丢包」「reuseport 负载倾斜」这些线上现象。

### 2. 底层原理剖析
1. 内核侧唯一共享点：accept 队列
listen socket 的 `struct sock` 内含 SYN 队列（半连接）与 accept 队列（已完成三次握手、等待 accept()）。master fork 后所有 worker 通过同一个 fd 指向这一个 socket，因此队列全局只有一份。任何 worker 调 accept()，都是从这个队列头部取走连接——分发争抢必然发生在内核等待队列上。

2. 惊群的成因
三次握手完成时，内核把连接从 SYN 队列移入 accept 队列，并 `wake_up` 该 socket 等待队列上的所有睡眠者。若 N 个 worker 都把 listen fd 注册进各自的 epoll，则 N 个 worker 同时被置为可运行，但只有一个 accept() 成功，其余拿到 EAGAIN 重新睡眠——N-1 次无效上下文切换 + cache 抖动，开销随 worker 数线性放大。

3. 空间分发方案 A：accept_mutex
共享内存中的 `ngx_shmtx_t`（原子变量 + CAS，争抢激烈时退化到 futex）。每轮事件循环开始前 `ngx_trylock_accept_mutex`：
  持锁成功 → 若本 worker epoll 中尚无 listen fd，则 epoll_ctl(ADD)
  持锁失败 → 若本 worker 仍持有，则 epoll_ctl(DEL) 摘除
于是任一时刻内核里只有一个 epoll 实例关心该 listen socket，wake_up 必然只命中一个进程。锁在 epoll_wait 之前获取、事件处理完之后释放；未持锁者不做 CAS 自旋，而是把 epoll_wait 超时压到 `ngx_accept_mutex_delay`（默认 500ms）后重试。
关键认知：这把锁保护的从来不是 accept() 本身，而是「注册/摘除等待者」这一瞬间动作，临界区只有一次 epoll_ctl，粒度极小。

4. 空间分发方案 B/C
EPOLLEXCLUSIVE（内核 4.5+，nginx 1.11.3 起成为默认路径）：epoll_ctl 时带上该标志，内核在 wake_up 时自行只挑一个等待者，把互斥下沉到内核，省掉共享内存锁与 epoll_ctl 抖动。
SO_REUSEPORT：每个 worker 各自 socket/bind/listen 同端口，内核生成 N 个独立 listen socket 与 N 个 accept 队列，按四元组 hash 选定一个投递。完全无锁、无跨进程争抢，但引入 hash 倾斜。

5. 时间分发：TCP_DEFER_ACCEPT
语义：连接完成握手进入 accept 队列后不唤醒等待者，直到该连接收到首个数据报文（或内核内部按 RTO 重试耗尽）才把 listen socket 标记可读。对 HTTP 这类 client-first 协议，客户端紧接着就发请求行，感知延迟≈0；对端口扫描、只做握手的健康检查、慢速半开连接，则完全不消耗 worker 的事件循环。代价：server-first 协议（部分 SMTP/FTP/自研二进制握手）会引入一次 RTO 级延迟，必须显式关闭。

6. 单 worker 事件循环骨架
ngx_process_events_and_timers 一轮：
  取时间缓存 → （启用时）trylock accept_mutex 并动态挂载/摘除 listen fd → epoll_wait（超时取最近定时器与 accept_mutex_delay 的较小者）→ 就绪事件投递到 posted 队列或直接回调 → 释放 accept_mutex → 处理 posted 队列 → 处理定时器（超时连接、upstream 重试）→ 更新连接池水位。
posted 队列是必要设计：遍历就绪事件数组时直接执行回调，可能修改 epoll 监听集合或释放连接结构，破坏遍历；因此持锁期间用 NGX_POST_EVENTS 只缓存事件，等结构稳定（且锁已释放）后再统一执行。

7. accept 的贪心循环与背压
`ngx_event_accept` 内 `for(;;)` 调用 `accept4(SOCK_NONBLOCK)`，直到返回 EAGAIN：一次可读事件代表「accept 队列非空」，不代表「恰好一个连接」，不 drain 会在 LT 模式反复触发、在 ET 模式直接漏连接。同时维护 `ngx_accept_disabled = connection_n/8 - free_connection_n`，当本 worker 连接池占用超过 7/8 时不再 accept 并主动让出 accept_mutex，把新连接留给还有余量的 worker——这是「延迟分发」在过载维度的延伸。

8. 与前端既有知识体系的对照
- Node/libuv：libuv 在 Linux 上同样是 epoll，但只有一个线程持有 listen fd，事件循环是纯用户态队列（timers/poll/check/close）+ 线程池承担 fs/dns；nginx 是 N 个进程 × 各自 epoll，进程间不共享事件循环。
- Node cluster 的 round-robin 调度：master 自己持有 listen fd 并 accept，再经 IPC 把连接句柄交给子进程——这是用户态的 accept 分发；其 SCHED_NONE 模式退化为共享 fd 抢占，正是惊群现场。accept_mutex 则是「内核对唤醒者的筛选」，目标相同、层次不同。
- JS 的 microtask/macrotask 是用户态调度语义，与 epoll 不在一层。nginx 中真正对应 microtask 的是 posted events 队列（延后执行以免破坏遍历），对应 macrotask/定时语义的是红黑树定时器。
- Vite/Webpack dev server 单进程单 epoll，且大量同步 CPU 工作（打包、HMR 转换）会阻塞事件循环——与 nginx 严禁任何阻塞 syscall 的纪律是同一约束的两面。

### 3. 基础代码与实战验证
```text
/* 与 nginx 同构的最小模型：共享 listen fd + 每 worker 独立 epoll + 共享内存 trylock + deferred accept */
#define _GNU_SOURCE
#include <sys/socket.h>
#include <sys/epoll.h>
#include <sys/mman.h>
#include <sys/wait.h>
#include <netinet/in.h>
#include <netinet/tcp.h>
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    int lfd = socket(AF_INET, SOCK_STREAM, 0), one = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);
    setsockopt(lfd, IPPROTO_TCP, TCP_DEFER_ACCEPT, &one, sizeof one);   /* 时间分发：无数据报文则不唤醒任何等待者 */
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_port = htons(9000), .sin_addr.s_addr = htonl(INADDR_ANY) };
    bind(lfd, (struct sockaddr *)&a, sizeof a);
    listen(lfd, 511);              /* 511 = backlog（会被 net.core.somaxconn 截断）即 accept 队列上限 */
    fcntl(lfd, F_SETFL, fcntl(lfd, F_GETFL, 0) | O_NONBLOCK);

    int *mtx = mmap(0, 4096, PROT_READ | PROT_WRITE, MAP_SHARED | MAP_ANONYMOUS, -1, 0); /* ≈ ngx_shmtx_t */
    *mtx = 0;

    for (int i = 0; i < 4; i++) {                  /* ≈ worker_processes 4 */
        if (fork() != 0) continue;                 /* master 侧继续 fork，子进程进入事件循环永不返回 */
        int ep = epoll_create1(0), holding = 0;
        for (;;) {
            if (__sync_lock_test_and_set(mtx, 1) == 0) {          /* trylock：CAS 0→1，成功即持锁 */
                if (!holding) {
                    struct epoll_event e = { .events = EPOLLIN, .data.fd = lfd };
                    epoll_ctl(ep, EPOLL_CTL_ADD, lfd, &e);         /* 只有持锁者才监听共享 listen fd */
                    holding = 1;
                }
            } else if (holding) {
                epoll_ctl(ep, EPOLL_CTL_DEL, lfd, 0);              /* 丢锁者立即摘除，杜绝被内核惊群唤醒 */
                holding = 0;
            }

            struct epoll_event evs[64];
            int n = epoll_wait(ep, evs, 64, holding ? 1000 : 500); /* 未持锁者用超时重试代替 CAS 自旋 */
            for (int k = 0; k < n; k++) {
                if (evs[k].data.fd != lfd) { close(evs[k].data.fd); continue; }  /* 真实 nginx 交给 HTTP 状态机 */
                for (;;) {
                    int c = accept4(lfd, 0, 0, SOCK_NONBLOCK);     /* ≈ ngx_event_accept：贪心 drain */
                    if (c < 0) break;                             /* EAGAIN/EMFILE 退出；一次事件可能带出多条连接 */
                    struct epoll_event ce = { .events = EPOLLIN | EPOLLET, .data.fd = c };
                    epoll_ctl(ep, EPOLL_CTL_ADD, c, &ce);          /* 连接 fd 归本 worker 私有，ET 模式 */
                }
            }
            if (holding) __sync_lock_release(mtx);                 /* 事件处理完才放锁，让权给下一个 worker */
        }
    }
    wait(0); return 0;                             /* master 回收子进程 */
}

验证步骤：
gcc -O2 -o w w.c && ./w &
printf 'GET / HTTP/1.0\r\n\r\n' | nc -q1 127.0.0.1 9000   # 有数据 → listen socket 可读 → 被 accept
nc -z 127.0.0.1 9000                                      # 只握手不发数据 → TCP_DEFER_ACCEPT 下不唤醒任何 worker
ss -lnt 'sport = :9000'                                   # 对 listen socket：Recv-Q = 当前 accept 队列长度，Send-Q = backlog
strace -f -e trace=accept4,epoll_wait ./w                 # 观察 epoll_wait 返回 lfd 的进程在任一时刻只有一个
```

### 4. 常见误区与进阶思考
误区一：把 accept_mutex 当作负载均衡器，或认为 worker_processes 越大吞吐越高。
accept_mutex 只提供互斥（同一时刻只有一个 worker 在 listen fd 上等唤醒），不提供公平性。长连接 + 低频新建连接的场景下，抢到锁的 worker 会 accept 走几乎全部新连接，之后长时间不释放处理权，导致 worker 间连接数严重倾斜。这也正是 nginx 1.11.3 起将 accept_mutex 默认关闭、改走 EPOLLEXCLUSIVE 的原因：把「只唤醒一个」的职责交给内核，省掉跨进程锁与 epoll_ctl 抖动。worker 数应 ≈ CPU 核数（瓶颈实际在 SSL 握手、正则 location 匹配、gzip 这类 CPU 密集路径），纯 IO 等待不会因为加进程而变快。

误区二：认为「一次 epoll 可读事件 = 一个连接」。
listen fd 可读只表示 accept 队列非空，队列里可能已堆积 N 条连接；只 accept 一次会导致 LT 模式反复触发、ET 模式漏连接。但反向的「无脑 drain 到 EAGAIN」同样危险：大量已完成握手的连接（慢速攻击、健康检查风暴）会让单个 worker 长时间占住事件循环。nginx 的折中是 `ngx_accept_disabled`（连接池 7/8 水位）+ 主动释放 accept_mutex，把剩余连接留给有余量的 worker。同理，TCP_DEFER_ACCEPT 也不是万能开关：它不减少三次握手 RTT，只减少无效唤醒，且对 server-first 协议会引入 RTO 级延迟。

思考题：假设持锁 worker 在 accept 之后进入一个未预期的阻塞点（例如 ngx_resolver 之外的同步系统调用、磁盘换页抖动、或 CPU 被其他进程抢占），此时内核的 listen 队列会发生什么？为什么客户端观察到的现象是「TCP 三次握手成功（connect 返回 0），随后请求超时」而不是「连接被拒绝」？请完整推导这条链路：accept 队列被填满 → 内核依据 tcp_abort_on_overflow 决定丢弃 ACK 还是发 RST → 客户端处于 ESTABLISHED 却发不出可被处理的数据 → somaxconn / backlog / netdev_max_backlog 各自在哪一层截断。能把这条链推导清楚，就真正理解了「accept 分发只是入口，事件循环内任何一个阻塞点都是全局瓶颈」，也理解了为什么 nginx 全链路必须无阻塞。

进一步：在 SO_REUSEPORT 下，四元组 hash 在连接建立时即选定 listen socket，若客户端使用长连接且连接建立速率低、单连接请求量大，工作负载为何会随时间在 worker 间持续倾斜？可以用 reuseport 的 BPF 程序（SO_ATTACH_REUSEPORT_EBPF）或退回共享 fd + EPOLLEXCLUSIVE 来缓解——这个取舍的代价分别是什么？
