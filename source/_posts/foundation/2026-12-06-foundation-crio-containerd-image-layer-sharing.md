---
title: "每日基础技术总结 · 2026-12-06 · CRI-O vs containerd：运行时接口差异与镜像层共享机制"
date: 2026-12-06 08:00:00
categories: [技术分享]
tags: ["技术分享", "DevOps 与云原生"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-06 · CRI-O vs containerd：运行时接口差异与镜像层共享机制

## 📚 今日主题

> **CRI-O vs containerd：运行时接口差异与镜像层共享机制**（DevOps 与云原生）

### 1. 核心概念速览
CRI（Container Runtime Interface）是 kubelet 与容器运行时之间的 gRPC 契约，定义 PodSandbox、Container、Exec、PortForward、ImageService 等 RPC。CRI-O 是直接实现 CRI 的 Kubernetes 专用运行时适配层；containerd 是通用容器运行时平台，通过 CRI 插件对外暴露同一套 CRI 接口。二者最终都调用符合 OCI Runtime Spec 的低层运行时（runc/crun），由 Linux namespace、cgroup、rootfs 完成进程隔离。

它解决的问题是把 K8s 控制面与具体容器实现解耦：kubelet 只需依赖稳定接口，不需要知道镜像存储、快照器、shim、conmon 的差异。镜像层共享则解决重复拉取和磁盘膨胀：OCI 镜像以内容寻址的 layer blob 表示文件系统增量，同一节点同一运行时内相同 digest 的层只保存一份，多个镜像和容器通过 copy-on-write 挂载复用只读层。

在整个体系中，它位于内核系统调用与集群编排之间，是 DevOps、云原生、AI 基础设施的底座。专业工程师必须掌握它，因为节点排障、镜像预热、GPU 容器启动延迟、存储膨胀、运行时迁移、安全隔离与供应链验证都直接依赖 CRI 语义与镜像层机制。

### 2. 底层原理剖析
1. 接口本质：CRI 是跨进程、跨语言的运行时契约，由 protobuf IDL 生成 gRPC stub。它不同于 TypeScript interface 的编译期结构化类型，也不同于 Java interface 的 JVM 内动态分派；CRI 的约束发生在运行时网络边界，调用方与实现方必须对 PodSandbox、ContainerState、ImageRef、错误码、超时与幂等语义达成一致。CRI-O 是面向 K8s 的最小实现，server 直接对接 kubelet；containerd 是更宽泛的容器平台，core 提供 Content、Images、Snapshots、Tasks、Namespaces 等 API，CRI plugin 只是其一个适配器。

2. 启动链路差异：
kubelet -> CRI gRPC -> CRI-O server -> conmon -> runc/crun -> kernel namespace/cgroup/rootfs
kubelet -> CRI gRPC -> containerd CRI plugin -> containerd core -> containerd-shim-runc-v2 -> runc/crun -> kernel namespace/cgroup/rootfs
共同点：Pod 对应一组共享 namespace 的容器，通常先创建 infra/Pause sandbox 固定 network/pid/ipc namespace；Container 是 sandbox 内的进程任务；Exec 进入已存在任务的 namespace；ImageService 负责 pull/status/remove。
差异点：CRI-O 的镜像与存储路径围绕 containers/image + containers/storage 组织，更贴近 Podman 生态；containerd 围绕 content store + metadata DB + snapshotter service 组织，更易被多客户端（ctr、nerdctl、K8s、BuildKit）复用。

3. 镜像层机制：OCI Image Spec 将镜像拆成 manifest、config、layers。manifest.layers[].digest 指向压缩 blob；config.rootfs.diff_ids 指向解包后层摘要。运行时拉取时先校验 digest，再把压缩 blob 写入本地 content store；snapshotter（overlayfs、fuse-overlayfs、devmapper、zfs、btrfs）按层顺序 apply diff，形成一条只读层链。snapshotter 常用 ChainID 标识层链：ChainID(Ln)=sha256(ChainID(Ln-1)+diffIdLn)，因此多个镜像若共享前缀层，就能命中同一组只读快照。容器启动时，snapshotter 以镜像顶层 snapshot 为 parent 创建 writable snapshot，mount 返回 lowerdir/upperdir/workdir。多个容器若基于同一镜像前缀，lowerdir 可完全相同，只有 upperdir/workdir 独立，因此实现节点级层共享。

4. 生命周期与垃圾回收：删除镜像不等于立即删除 blob。containerd 通过 metadata DB、lease 与 snapshot 引用计数决定何时清理 content 与 snapshot；CRI-O 通过 containers/storage 的 layer store 与 image store 引用关系回收。运行中的容器会 pin 住对应 snapshot 与必要 blob，避免 rootfs 在进程存活期间被删除。

5. 共享边界：层共享默认只在同一 runtime、同一存储根、同一 snapshotter/graph driver 内有效。containerd 的 /var/lib/containerd 与 CRI-O 的 /var/lib/containers/storage 是两个元数据与 blob 空间；即使 digest 相同，也不会自动跨运行时复用。这与前端构建缓存不同：webpack/vite 缓存通常是工具私有目录，而 OCI layer 是标准化内容寻址，但共享仍受宿主存储后端约束。也类似 Service Worker Cache Storage：同源、同 scope、同存储配额下可复用，跨 runtime 相当于跨 origin 或跨 storage bucket。

### 3. 基础代码与实战验证
```text
以下验证不依赖 Kubernetes 集群，只用 crictl/ctr 直接观察 CRI 与底层存储。目标是证明三点：CRI 接口与实现解耦、镜像层按 digest 内容寻址、同一 runtime 内层复用但跨 runtime 默认不共享。

# 1. 同一 CRI 客户端连接两个实现，验证接口契约稳定
# crictl 调用 CRI RuntimeService 与 ImageService；endpoint 不同只代表后端实现不同，RPC 形态不变
crictl --runtime-endpoint 'unix:///run/containerd/containerd.sock' version
crictl --runtime-endpoint 'unix:///run/crio/crio.sock' version

# 2. 拉取同一镜像，验证内容寻址与独立存储
# PullImage 返回 image id；底层会拉取 manifest、config、layer blob，并按 digest 写入各自 content/layer store
crictl --runtime-endpoint 'unix:///run/containerd/containerd.sock' pull docker.io/library/alpine:3.20
crictl --runtime-endpoint 'unix:///run/crio/crio.sock' pull docker.io/library/alpine:3.20

# 3. 查看 containerd 的 blob 与 snapshot 元数据
# content ls 展示压缩 layer blob；snapshots ls 展示 snapshotter 已准备的只读层链与可写层父链
ctr --address /run/containerd/containerd.sock content ls
ctr --address /run/containerd/containerd.sock snapshots ls

# 4. 查看 CRI-O 的 containers/storage 层目录
# overlay 目录保存解压后的层、元数据与容器可写层；路径与 containerd 完全隔离
ls -lah /var/lib/containers/storage/overlay
crictl --runtime-endpoint 'unix:///run/crio/crio.sock' images

# 5. 在同一 runtime 内创建两个容器，验证 lowerdir 共享、upperdir 独立
# 伪代码：sandbox = cri.RunPodSandbox(podConfig)
# cid1 = cri.CreateContainer(sandbox, alpineConfig, podConfig)
# cid2 = cri.CreateContainer(sandbox, alpineConfig, podConfig)
# cri.StartContainer(cid1); cri.StartContainer(cid2)
# 对 cid1/cid2 执行 crictl inspect，比较 rootfs mount options：
# lowerdir 应指向同一组只读镜像层；upperdir/workdir 应各自唯一
# 这说明镜像层共享是文件系统 copy-on-write 复用，不是容器进程间内存或文件实时同步

# 6. 验证跨 runtime 不共享
# 若两个 endpoint 都拉取过同一 alpine:3.20，删除 containerd 镜像不会影响 CRI-O 存储，反之亦然
# 原因是 digest 虽相同，但 blob 存放路径、元数据数据库、snapshotter/graph driver 状态机彼此独立
```

### 4. 常见误区与进阶思考
误区一：把 containerd 等同于 Docker，或把 CRI-O 当作完整容器引擎。Docker Engine 是包含 CLI、build、compose、network、volume 管理的产品层；containerd 是运行时与镜像管理内核，可被 Docker、K8s、nerdctl、BuildKit 复用；CRI-O 是 K8s CRI 适配器，不提供 docker build 这类开发工作流。K8s 移除 dockershim 后，kubelet 只认 CRI，不认 Docker API。

误区二：认为同一节点上不同 runtime 会自动共享镜像层，或认为层共享等于容器之间共享可写文件。镜像层共享的前提是同一存储根、同一元数据空间、同一 snapshotter/graph driver。containerd 与 CRI-O 默认使用不同目录和数据库，即使 digest 相同也不会互用。并且共享的是只读 lowerdir，容器写入落在各自 upperdir；一个容器修改 /etc/hosts 或安装软件包不会反映到镜像或其他容器。

进阶思考题：如果一个 AI 训练节点同时运行 containerd 与 CRI-O，且大量 Job 使用同一个 30GB CUDA base image，你会如何设计镜像预热、GC、磁盘配额与运行时策略？请从 content store 去重、snapshotter 层链、lease 引用计数、registry 带宽、overlayfs dentry/inode cache、跨 runtime 存储隔离、Pod 调度亲和性等角度说明为什么简单切换 runtime 可能导致冷启动放大与存储翻倍。
