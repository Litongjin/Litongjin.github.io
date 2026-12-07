---
title: "每日基础技术总结 · 2026-12-07 · 进程地址空间布局：栈区、堆区、数据段与代码段的权限隔离与保护"
date: 2026-12-07 09:38:04
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-07 · 进程地址空间布局：栈区、堆区、数据段与代码段的权限隔离与保护

## 📚 今日主题

> **进程地址空间布局：栈区、堆区、数据段与代码段的权限隔离与保护**（操作系统基础）

### 1. 核心概念速览
进程地址空间是内核为每个进程建立的虚拟地址到物理页框的映射集合，由 mm_struct、vm_area_struct、页表和 CPU MMU 共同维护。典型布局按用途与权限划分为：代码段 .text/.init/.plt（r-x）、只读数据段 .rodata（r--）、已初始化数据段 .data 与未初始化数据段 .bss（rw-）、堆区（rw-，由 brk/mmap 扩展）、栈区（rw-，向低地址增长并有 guard page）、内存映射区与 vDSO。权限隔离的本质是把不同生命周期、不同可变性、不同共享范围的内存放入不同 VMA，并在页表项中设置读/写/执行和用户态可访问位，由硬件在每次访存时校验。它解决的核心问题是：控制流完整性、数据完整性、越界访问检测、共享库复用、动态内存管理与安全缓解（ASLR、NX、W^X、stack canary、guard page）的落地。它是操作系统、编译器、链接器、CPU 的交界面，也是后端排查 segfault、coredump、OOM、内存泄漏、native addon 崩溃、AI runtime 主存/显存映射问题的基础；大模型推理中的张量缓冲、mmap 数据集、pinned memory 与 GC 堆外内存，最终都要落到这套 VMA 与页权限机制上。

### 2. 底层原理剖析
底层机制可分为加载期建立 VMA 与运行期 MMU 校验两层。加载期伪代码：execve(path) -> 解析 ELF header 与 program headers -> 创建 mm_struct -> 遍历 PT_LOAD 段 -> 依据 p_flags 的 PF_R/PF_W/PF_X 生成 vm_area_struct 的 VM_READ/VM_WRITE/VM_EXEC -> 对文件映像建立 file-backed mapping，对 .bss 建立 anonymous zero-page mapping -> 映射初始栈、auxv、vDSO 与共享库 -> 跳转到 _start。链接器负责把符号归入 .text/.rodata/.data/.bss，编译器负责把局部变量放入栈帧、把动态对象请求交给 malloc。运行期伪代码：CPU 发出虚拟地址 -> MMU 遍历页表得到 PTE -> 检查 PRESENT、USER/SUPERVISOR、READ/WRITE、EXECUTE/NX -> 若页缺失则进入缺页处理分配物理页框并回填 PTE -> 若权限违规则触发 fault，内核向进程投递 SIGSEGV/SIGBUS。各段职责与保护边界：.text 承载指令，通常 r-x，可跨进程共享同一物理页；.rodata 承载字符串字面量、只读常量、部分元数据，r--，写之即 fault；.data/.bss 承载全局与静态状态，rw-，进程私有；heap 由分配器管理，生命周期显式，错误常表现为元数据破坏与延迟崩溃；stack 由编译器帧协议管理，线程私有，向下增长，受 RLIMIT_STACK 与 guard page 保护。对比前端：TS interface 是编译期结构约束，运行时擦除；进程段权限是运行时硬件契约，每次访存都校验。V8/JSC 的 JS 调用栈溢出抛 RangeError，native stack 溢出触碰 guard page 产生 SIGSEGV。JS 对象主要位于 GC heap，Node Buffer/ArrayBuffer/WASM linear memory 属于受控堆外内存；native addon 越界不是 TypeError，而是 MMU 异常。Java interface 与 TS interface 的区别也体现同一模式：前者保留运行时类型与调度信息，后者多为编译期形状标注；而 OS 内存段既不是语言标注也不是运行时约定，是内核页表与 CPU 特权级共同强制的边界。

### 3. 基础代码与实战验证
```text
// 编译：gcc -no-pie -o addr_layout addr_layout.c
// -no-pie 仅为了稳定观察布局；生产默认 PIE/ASLR 会随机化映射基址
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/mman.h>

int initialized_global = 1;       // 位于 .data：进程启动时可写
int uninitialized_global[4096];   // 位于 .bss：按需零页映射，可写
const char *literal_ptr = "ro";   // 指针本身在 .data，字符串字面量在 .rodata
void code_symbol(void) {}         // 位于 .text：可执行、不可写

int main(void) {
    int stack_var = 0;            // 位于当前线程栈
    void *heap_ptr = malloc(64);  // 位于堆，由分配器管理
    long page_size = sysconf(_SC_PAGESIZE);

    printf("text     %p\n", (void *)code_symbol);
    printf("rodata   %p\n", (void *)literal_ptr);
    printf("data     %p\n", (void *)&initialized_global);
    printf("bss      %p\n", (void *)&uninitialized_global);
    printf("heap     %p\n", heap_ptr);
    printf("stack    %p\n", (void *)&stack_var);

    char *page = mmap(NULL, page_size * 2, PROT_READ | PROT_WRITE,
                      MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (page == MAP_FAILED) return 1;

    // mprotect 修改该地址范围对应 VMA 与页表项权限：第一页变为只读
    if (mprotect(page, page_size, PROT_READ) != 0) return 1;

    // volatile 防止编译器删除这次写入；写入只读页触发 page fault 并投递 SIGSEGV
    volatile char *vpage = (volatile char *)page;
    vpage[0] = 1;

    free(heap_ptr);
    munmap(page, page_size * 2);
    return 0;
}
```

### 4. 常见误区与进阶思考
常见误区一：把栈与堆的差异简化为栈快堆慢或栈小堆大。二者在页权限上通常都是可读写，根本差异是生命周期协议与防护边界：栈由编译器生成帧、线程私有、连续向下增长，越界常由 guard page 或 canary 捕获；堆由分配器维护 chunk 元数据与空闲链表，越界写常破坏相邻块、free list 或 arena 结构，症状可能延后到下一次 malloc 或 free 才爆发。常见误区二：把 SIGSEGV 等同于数组越界。段错误还可能来自写只读 .rodata 或 .text、执行被 NX 标记的数据页、访问未映射或已 munmap 地址、栈溢出触碰 guard page、native addon 解引用空指针或悬垂指针。前端 JS 访问 undefined 属性是运行时类型错误，native 内存权限违规是 CPU 与 MMU 异常，二者抽象层级不同。进阶思考题：JIT 必须生成可执行机器码，但现代安全要求 W^X；V8 或 JavaScriptCore 如何在代码空间分配、写入、执行权限切换之间维持正确性？若直接使用 RWX 映射会带来哪些利用面？若采用先写后 mprotect 为 RX、跳板表或双缓冲，会引入怎样的 TLB shootdown、icache 一致性、并发可见性与性能成本？
