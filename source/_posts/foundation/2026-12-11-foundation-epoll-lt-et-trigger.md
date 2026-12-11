---
title: "每日基础技术总结 · 2026-12-11 · epoll 的 LT (Level Triggered) 与 ET (Edge Triggered) 模式下的就绪通知差异"
date: 2026-12-11 09:44:20
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-11 · epoll 的 LT (Level Triggered) 与 ET (Edge Triggered) 模式下的就绪通知差异

## 📚 今日主题

> **epoll 的 LT (Level Triggered) 与 ET (Edge Triggered) 模式下的就绪通知差异**（操作系统基础）

### 1. 核心概念速览
epoll 的 LT 与 ET 是 Linux I/O 多路复用中就绪通知的两种契约。LT（Level Triggered）按当前电平通知：只要 fd 的可读、可写或异常条件仍然成立，epoll_wait 就会持续返回该事件，直到用户把对应状态消费掉。ET（Edge Triggered）按状态跳变通知：只在 fd 从不可就绪变为可就绪的边沿返回一次；若用户未将 fd 推进到 would-block 的非就绪电平，后续同类就绪状态不保证再次通知。它解决的核心问题是：内核如何在不为每个 fd 创建线程的前提下，向用户态事件循环高效、正确地报告大量 fd 的就绪变化，并在重复唤醒成本与漏唤醒风险之间取得可控平衡。它位于内核网络协议栈、VFS/poll 回调、epoll 就绪链表与用户态事件循环之间，是 Nginx、Envoy、Node/libuv、Netty、Go netpoll 以及 AI 推理网关、参数服务器、分布式训练控制面的基础机制。专业工程师必须掌握，因为 LT/ET 选择直接决定非阻塞 I/O 循环是否会丢事件、饿死连接、产生多余 syscall，以及背压与流量控制能否正确落地。

### 2. 底层原理剖析
一、内核机制
1. epoll_ctl(ADD) 将 fd 包装成 epitem，插入 epoll 红黑树，并通过 poll_wait 注册 ep_poll_callback。
2. 网卡中断、TCP 协议栈或文件系统状态变化时，底层调用 wake_up，触发 ep_poll_callback，将 epitem 挂入 epoll 就绪链表 rdllist，并唤醒阻塞在 epoll_wait 的线程。
3. epoll_wait 扫描就绪链表。LT 语义下，每次返回前会结合 fd 当前 poll mask 判断事件是否仍成立；只要电平为真，事件可反复投递。ET 语义下，已投递的 EPOLLET 项会从就绪链表摘除，只有后续状态跳变再次触发回调并把它重新挂入链表，才会再次投递。因此 ET 把持续就绪压缩成跳变通知，但要求用户主动把 fd 消费到非就绪。

二、用户态契约
LT 伪代码：
n = epoll_wait(...)
for ev in events:
    if ev.ready_read:
        read once
        // 若仍有数据，下一次 epoll_wait 仍会返回 EPOLLIN

ET 伪代码：
n = epoll_wait(...)
for ev in events:
    if ev.ready_read:
        loop:
            r = read nonblocking
            if r > 0: process
            else if r == 0: close
            else if errno == EAGAIN: break // 制造下一次可读边沿
            else: error

三、与前端体系的对照
1. 浏览器 WebSocket/DOM 事件是应用层离散事件，一次 dispatch 对应一个消息或交互；epoll 的 EPOLLIN 是字节流/套接字缓冲区就绪状态，一次通知不对应一个完整业务报文。
2. Node.js Stream 的 data/readable 事件看起来像事件驱动，但 libuv 内部仍要处理内核就绪通知、用户态缓冲和背压。LT 更接近只要内部或内核缓冲仍有数据就可持续获得通知；ET 更接近只订阅状态跳变，消费者必须清空到 would-block，否则无法可靠期待下一次通知。
3. 如同 TS 接口按结构匹配、Java 接口按声明匹配，LT 与 ET 的上层 API 形态相似，但底层契约不同：LT 是状态查询型合同，ET 是跳变订阅型合同。

### 3. 基础代码与实战验证
```text
#include <sys/epoll.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <unistd.h>
#include <errno.h>
#include <fcntl.h>

static void set_nonblock(int fd) {
    int fl = fcntl(fd, F_GETFL, 0);
    fcntl(fd, F_SETFL, fl | O_NONBLOCK); // ET 正确工作前提：read/write 可返回 EAGAIN，而不是阻塞事件循环
}

static int add_fd(int ep, int fd, unsigned int events) {
    struct epoll_event ev;
    ev.events = events;       // 传入 EPOLLIN 表示 LT；传入 EPOLLIN | EPOLLET 表示 ET
    ev.data.fd = fd;
    return epoll_ctl(ep, EPOLL_CTL_ADD, fd, &ev); // 注册 epitem，并挂载内核 poll 唤醒回调
}

static void drain_et_readable(int fd) {
    char buf[4096];
    for (;;) {
        ssize_t n = read(fd, buf, sizeof(buf));
        if (n > 0) {
            // 处理 n 字节；ET 下不能只处理一次，否则剩余数据可能不再可靠触发
        } else if (n == 0) {
            close(fd); // 对端正常关闭，应从 epoll 删除并释放 fd
            return;
        } else if (errno == EAGAIN || errno == EWOULDBLOCK) {
            return;   // 读到 would-block，fd 回到不可读电平，下一次数据到达才形成新边沿
        } else {
            close(fd); // 真正错误，按应用策略处理
            return;
        }
    }
}

static void handle_lt_readable(int fd) {
    char buf[4096];
    ssize_t n = read(fd, buf, sizeof(buf));
    if (n > 0) {
        // LT 下只读一部分也安全：只要接收缓冲仍有数据，下一次 epoll_wait 仍会返回 EPOLLIN
    } else if (n == 0) {
        close(fd);
    } else if (errno == EAGAIN || errno == EWOULDBLOCK) {
        // 当前瞬时不可读，等待下一次水平通知
    } else {
        close(fd);
    }
}

int main(void) {
    int lfd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK, 0);
    // 省略 bind/listen；SOCK_NONBLOCK 使 accept 在无连接时返回 EAGAIN
    int ep = epoll_create1(0);

    add_fd(ep, lfd, EPOLLIN); // LT 监听套接字：backlog 非空期间会反复通知

    struct epoll_event events[64];
    for (;;) {
        int n = epoll_wait(ep, events, 64, -1); // 睡眠在内核就绪链表上，被 ep_poll_callback 唤醒
        for (int i = 0; i < n; i++) {
            int fd = events[i].data.fd;
            if (fd == lfd) {
                int cfd = accept(lfd, 0, 0);
                if (cfd >= 0) {
                    set_nonblock(cfd);
                    add_fd(ep, cfd, EPOLLIN | EPOLLET); // ET 客户端：必须循环读取到 EAGAIN
                }
            } else {
                if (events[i].events & EPOLLIN) {
                    drain_et_readable(fd);
                }
                if (events[i].events & (EPOLLHUP | EPOLLERR)) {
                    epoll_ctl(ep, EPOLL_CTL_DEL, fd, 0);
                    close(fd);
                }
            }
        }
    }
    return 0;
}

验证要点：
1. 对 LT 监听 fd，若 backlog 中有多个连接，一次 epoll_wait 返回后可只 accept 一个；只要 backlog 仍非空，下一次 epoll_wait 仍会返回 EPOLLIN。
2. 对 ET 客户端 fd，若一次 epoll_wait 返回 EPOLLIN 且 read 返回正数但未到 EAGAIN，仅依赖下一次通知是不正确的；必须 drain_et_readable 循环到 EAGAIN。
3. 若把 ET fd 设为阻塞，read 可能在事件循环内阻塞，导致整个 epoll 线程停摆；这是 ET 使用中最典型的底层约束。
```

### 4. 常见误区与进阶思考
误区一：把 ET 的一次通知误解为一个数据包、一条 HTTP 请求或一个 TCP 连接。EPOLLIN 只表示内核接收缓冲区内存在可读电平或发生了可读跳变，边界由协议解析器决定，不由 epoll 决定。ET 下若只 read/accept 一次，未推进到 EAGAIN，就可能让剩余数据或剩余 backlog 失去可靠的下一次通知，表现为偶发卡死、连接饿死或吞吐下降。

误区二：把 LT 的重复通知视为缺陷，或把 ET 视为无条件高性能。LT 的重复通知是状态语义，不是错误；它允许部分读写，编程更安全。ET 减少的是用户态无需反复收到同一电平的唤醒，但把消费完整状态的责任交给应用，并强制非阻塞、循环 drain、正确处理 EINTR/EAGAIN/EPOLLHUP/EPOLLERR。EPOLLONESHOT 与 ET 也不同：ONESHOT 需用户显式 epoll_ctl MOD 重新武装，ET 依靠状态跳变自动重新进入就绪链表。

思考题：某 ET 客户端 epoll_wait 返回 EPOLLIN，read 成功返回 100 字节，但内核接收缓冲区仍残留 50 字节；此后对端不再发送任何数据。请从 epitem 是否仍在就绪链表、fd 当前 poll 电平、下一次 ep_poll_callback 的触发条件三个层面解释为什么该 fd 可能不再返回 EPOLLIN。若改为 LT，同样代码会有什么不同？在 ET 正确实现中应如何修复，并说明为什么修复点必须是读到 EAGAIN 而不是信任下一次通知。
