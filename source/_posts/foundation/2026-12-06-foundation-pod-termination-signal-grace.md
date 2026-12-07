---
title: "每日基础技术总结 · 2026-12-06 · Kubernetes Pod 的 Termination Signal 发送流程与 Grace Period 超时策略"
date: 2026-12-06 08:00:00
categories: [技术分享]
tags: ["技术分享", "架构与设计"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-06 · Kubernetes Pod 的 Termination Signal 发送流程与 Grace Period 超时策略

## 📚 今日主题

> **Kubernetes Pod 的 Termination Signal 发送流程与 Grace Period 超时策略**（架构与设计）

### 1. 核心概念速览
定义：Kubernetes Pod 的 Termination 是由 API Server 写入 deletionTimestamp/deletionGracePeriodSeconds 后，kubelet 驱动的状态迁移过程。其核心机制是：先执行容器 preStop 钩子，再通过 CRI 向每个容器的主进程（PID 1）发送 SIGTERM，并在有效 Grace Period 内等待进程自行退出；超时后由容器运行时发送 SIGKILL 并清理 cgroup、挂载和网络命名空间。
它解决的问题：在分布式系统中把『删除一个 Pod』从不可控的进程杀死，变成可编排、可超时、可观测的优雅停机协议，用于连接排空、文件刷盘、锁释放、GPU/模型上下文清理、避免半完成请求和数据损坏。
体系位置：向下衔接 Linux signal、PID namespace、cgroup、容器运行时；向上衔接声明式 API、控制器调和循环、Service/Endpoint 流量摘除。对后端与 AI 工程师而言，这是理解零停机发布、有状态服务安全下线、推理服务长连接/批任务中断语义的基础。
多容器 Pod 默认拥有独立 PID namespace，SIGTERM 分别投递给各容器主进程；pause/infra container 维持共享网络等命名空间，通常在应用容器终止后清理。

### 2. 底层原理剖析
1. 控制面写入终止意图
kubectl delete、Deployment rollout、节点驱逐或 API 删除会令 API Server 在 Pod 元数据中写入 deletionTimestamp，并根据 DeleteOptions.gracePeriodSeconds 与 PodSpec.terminationGracePeriodSeconds 计算有效宽限期。通常有效值 = min(请求值, PodSpec 上限)；未指定时默认 30s。deletionTimestamp 一旦存在，Pod 进入 Terminating。

2. kubelet 观察并启动终止调和
kubelet watch 到删除标记后，通过 CRI 执行生命周期：
  a. EndpointSlice/Service 摘除是异步并行过程，不保证在 SIGTERM 前完全生效；因此需要 preStop 延迟或应用层关闭新连接。
  b. 对每个运行中容器执行 preStop hook。preStop 耗时计入 Grace Period；若超时或失败，kubelet 继续进入信号阶段。
  c. containerd/CRI-O 经 runc 向容器主进程发送 SIGTERM。信号投递目标是该容器 PID namespace 中的 PID 1，而不是任意子进程。

3. SIGTERM 语义
SIGTERM 是可捕获、可阻塞、可忽略的终止请求。应用必须安装处理器并主动完成：停止接收新请求、关闭监听 socket、排空 in-flight request、刷新缓冲、释放锁/GPU context、exit(0)。若 PID 1 是 shell 且未转发信号，业务子进程可能收不到 SIGTERM；若 PID 1 无 handler，受 Linux 对 namespace init 进程的特殊保护影响，默认终止动作可能不生效，直到超时被 SIGKILL。

4. Grace Period 超时与 SIGKILL
kubelet/运行时维护定时器。有效宽限期到期后仍未退出，则发送 SIGKILL。SIGKILL 不可捕获、不可阻塞，内核直接终止进程并回收资源；容器运行时会杀掉容器 cgroup 内剩余进程，然后卸载 volume、销毁 network namespace、上报容器 Terminated。

伪代码：
terminatePod(pod):
  specGrace = pod.spec.terminationGracePeriodSeconds ?? 30
  reqGrace = deleteRequest.gracePeriodSeconds ?? specGrace
  effectiveGrace = min(reqGrace, specGrace)
  markTerminating(pod)
  removeEndpointsAsync(pod)
  runPreStopHooks(pod.containers, timeout=remaining(effectiveGrace))
  for container in pod.appContainers:
      runtime.Signal(container.pid1, SIGTERM)
  wait(effectiveGrace)
  for container still running:
      runtime.Signal(container.pid1, SIGKILL)
      runtime.DestroyCgroupProcesses(container)
  unmountVolumes(pod)
  reportTerminated(pod)

与前端/Node 体系对比：
- Node 的 process.on('SIGTERM') 是进程内命令式钩子；Kubernetes 的 terminationGracePeriodSeconds 是跨进程、跨节点的声明式超时契约，由 kubelet 和 runtime 强制。
- TS interface 只在编译期存在，运行期被擦除；Java interface 是运行期类型契约。类似地，PodSpec 中的 grace period 不是应用代码里的变量，而是 API Server 持久化、kubelet 执行、runtime 强制的运行期协议。
- Node graceful shutdown 关注 event loop、server.close、pending promise；Kubernetes 只保证『发信号 + 等待 + 强杀』，不会理解你的 HTTP 连接、WebSocket、模型推理队列是否排空。应用必须自己把 SIGTERM 映射为业务层关闭状态机。

### 3. 基础代码与实战验证
```text
基础验证代码（Node 内置模块，不依赖框架）：

// server.js
const http = require('http');
const server = http.createServer((req, res) => {
  // 模拟长请求：收到 SIGTERM 后不再接受新请求，但允许当前请求完成
  setTimeout(() => res.end('ok'), 2000);
});

server.listen(8080, '0.0.0.0');

let shuttingDown = false;
process.on('SIGTERM', () => {
  // SIGTERM 只是通知，必须显式进入关闭状态机
  if (shuttingDown) return;
  shuttingDown = true;
  console.log('SIGTERM received, draining');
  server.close(() => {
    // server.close 停止 accept 新连接，回调在所有已建立连接结束后触发
    console.log('http drained, exit 0');
    process.exit(0);
  });
  // 兜底：若连接卡死，在 Grace Period 内主动退出，避免等待 SIGKILL
  setTimeout(() => process.exit(1), 8000).unref();
});

// Dockerfile 关键行
# ENTRYPOINT ["node", "server.js"] 使用 exec 形式，让 node 成为 PID 1，直接接收 SIGTERM
# 若使用 ENTRYPOINT ["sh", "-c", "node server.js"]，sh 是 PID 1，可能不转发信号给 node

// Pod 关键片段
apiVersion: v1
kind: Pod
metadata:
  name: signal-demo
spec:
  terminationGracePeriodSeconds: 10  # kubelet 最多等待 10s；preStop 也消耗这 10s
  containers:
  - name: app
    image: signal-demo
    lifecycle:
      preStop:
        exec:
          command: ['sleep', '3']  # 给 EndpointSlice 传播和客户端重试留窗口，仍计入 Grace Period

验证步骤：
1. kubectl delete pod signal-demo --grace-period=10
2. 观察日志：应先打印 SIGTERM received, draining；若 10s 内未 exit，kubelet/runtime 会发送 SIGKILL。
3. 将 ENTRYPOINT 改为 sh -c 且不加 exec，重复删除：可能看到 node 子进程收不到 SIGTERM，最终被 SIGKILL。
4. 将 terminationGracePeriodSeconds 改为 2，preStop sleep 3：preStop 超时后进入终止流程，验证宽限期是总预算而非单阶段预算。
```

### 4. 常见误区与进阶思考
常见误区：
1. 认为 SIGTERM 等于优雅停机。SIGTERM 只是可捕获的请求信号；若 PID 1 未处理、shell 包装未转发、应用阻塞在同步 I/O 或未关闭监听器，Pod 只会等到 Grace Period 后被 SIGKILL。真正优雅停机需要应用实现关闭状态机，并使用 exec 形式或 tini/dumb-init 保证信号到达业务进程。
2. 把 terminationGracePeriodSeconds 当成『删除后还能运行多久』的独立缓冲。它是 preStop + 容器退出 + 资源清理的总时间预算；同时 Service/Endpoint 摘除是异步控制面传播，不保证 SIGTERM 前流量已归零。强制 --grace-period=0 或 force delete 会绕过 kubelet 正常终止链路，可能留下未释放的外部锁、挂载或 GPU context。

进阶思考题：
如果一个 AI 推理 Pod 正在处理 30 秒流式生成，持有 GPU KV cache 和数据库事务，terminationGracePeriodSeconds 只能设 15 秒。请从控制面、内核信号、运行时强杀、应用状态机四层设计下线策略：如何让新请求不再进入、in-flight 请求在 SIGKILL 前可恢复或幂等提交、GPU context 不被泄漏、且不会因为 preStop 过长导致 SIGTERM 延迟？
