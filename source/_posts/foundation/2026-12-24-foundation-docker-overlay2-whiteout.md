---
title: "每日基础技术总结 · 2026-12-24 · Docker Overlay2 存储驱动的分层镜像合并原理与白出文件 (Whiteout) 作用"
date: 2026-12-24 07:02:21
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-24 · Docker Overlay2 存储驱动的分层镜像合并原理与白出文件 (Whiteout) 作用

## 📚 今日主题

> **Docker Overlay2 存储驱动的分层镜像合并原理与白出文件 (Whiteout) 作用**（操作系统基础）

### 1. 核心概念速览
Overlay2 是 Docker/containerd 在 Linux 上基于 OverlayFS 的联合挂载存储驱动。它解决的核心问题是：镜像由只读增量层构成，多个容器共享同一份镜像层，每个容器拥有独立可写层，同时避免启动时复制完整 rootfs。机制本质是 Linux VFS 上的 stacked union mount：把一组只读 lowerdir、一个可写 upperdir 和同文件系统的 workdir 挂载为 merged 视图；路径查找按层优先级合成 dentry/inode，写时复制 copy-up 把被修改文件从 lower 提升到 upper；删除 lower 中的名字必须在上层留下 whiteout，运行时通常表现为 0/0 字符设备，OCI/Docker layer tar 中编码为 .wh.<name>；删除并遮挡下层目录内容使用 opaque 标记，如 trusted.overlay.opaque=y 或 user.overlay.opaque=y。它位于容器运行时、镜像存储和 Linux VFS 的交叉点；AI 镜像中 CUDA/PyTorch/模型依赖常形成大量只读层，理解 whiteout 和 copy-up 直接决定镜像体积、节点磁盘、构建缓存、安全扫描和容器 rootfs 排障是否正确。

### 2. 底层原理剖析
1. 磁盘布局与镜像层关系
/var/lib/docker/overlay2/<id>/diff 是该层相对父层的 rootfs 增量，不是完整文件系统；镜像的每个只读层解包为一个 diff。
/var/lib/docker/overlay2/<id>/link 保存短链接名，l/<short> 符号链接到对应 diff，用于缩短 mount 选项。
/var/lib/docker/overlay2/<id>/lower 记录父层 short link 链，用于拼出 lowerdir=...。
容器的 upperdir 是新的可写层，workdir 供 OverlayFS 做原子操作，merged 只是挂载点，不是磁盘上复制出来的合并目录。
挂载形如 mount -t overlay overlay -o lowerdir=TopLower:...:BaseLower,upperdir=Upper,workdir=Work Merged。lowerdir 列表中越靠左优先级越高；同名非目录项由最高优先级层胜出。

2. 路径解析与合并语义（伪代码）
resolve(path):
  for component in path:
    candidates = []
    if upper/component exists: candidates.append(upper/component)
    for d in lowerdirs_top_to_base:
      if d/component exists: candidates.append(d/component)
    if candidates[0] is whiteout(0/0 char device): return ENOENT
    if candidates[0] is non-directory: return candidates[0]   # 最高优先级普通文件/符号链接等直接截断
    if candidates[0] is directory:
      merge directory entries from candidates in precedence order
      if any directory has opaque xattr: 不再向下合并该目录的子项
      for each child name: 同样先查 whiteout，再按层优先级选非目录项或继续目录合并
核心：whiteout 是命名空间墓碑。它让 lookup 在遇到该名字时立即返回 ENOENT，即使更低层存在同名文件；opaque 是目录级墓碑，阻止该目录与更低层同路径目录合并。

3. 镜像层 tar 中的 whiteout
OCI/Docker 镜像层 tar 不能物理删除父层文件，只能记录删除语义：文件 foo 被删除时新增 .wh.foo；目录 dir 被 opaque 时记录 dir/.wh..wh..opq。解包到 overlay2 diff 时，graphdriver/containerd 把该语义落成 OverlayFS 可识别的 whiteout 元数据；运行时常见表现是 upperdir 中同名的字符设备 0/0。layer tar 中的 .wh. 标记和 upperdir 中的 0/0 字符设备是同一删除语义的不同载体，不是普通空文件。

4. Copy-up 与删除
读取命中 lower 时不复制；首次写数据、truncate、chmod/chown、创建硬链接等修改操作前，内核把整个文件从 lower 复制到 upper，再在 upper 上执行修改。因此改大文件的一个字节也可能让容器层增加接近整文件大小。删除仅存在于 lower 的文件时，在 upper 创建 whiteout；删除 upper 中已 copy-up 的文件时，直接删除 upper 项即可；无论哪种，lower 层字节都不会被物理删除，镜像 blob 也不会因容器内 rm 而缩小。

5. 与前端/不可变数据模型的对比
前端构建产物强调不可变发布包，OverlayFS 的 lowerdir 同样不可变，但合并不是构建时把目录覆盖合并，而是 VFS 路径解析时按层优先级动态合成。它类似不可变状态上的 COW，但 copy-up 发生在文件粒度和内核 VFS 路径上，不是 JS 对象引用替换。Whiteout 类似 patch 中的删除墓碑/删除指令，而不是 CSS display:none：display:none 只影响渲染，DOM 节点仍存在；whiteout 直接让 lower 中的 dentry 在 merged 命名空间中不可见。Git 用新 tree 中缺失表示删除；OverlayFS 因 lower 永远存在，必须显式 tombstone，否则删除后更低层内容会重新暴露。

### 3. 基础代码与实战验证
```text
# 需要 Linux 且具备 CAP_SYS_ADMIN；以下命令直接验证 OverlayFS 的合并、copy-up、whiteout、opaque
sudo mkdir -p /tmp/ovl/lower1 /tmp/ovl/lower2 /tmp/ovl/lower2/dir /tmp/ovl/upper /tmp/ovl/work /tmp/ovl/merged
echo lower2 > /tmp/ovl/lower2/a.txt
echo lower1 > /tmp/ovl/lower1/a.txt
echo only-l2 > /tmp/ovl/lower2/only-l2.txt
echo x > /tmp/ovl/lower2/dir/x
sudo mount -t overlay overlay -o lowerdir=/tmp/ovl/lower1:/tmp/ovl/lower2,upperdir=/tmp/ovl/upper,workdir=/tmp/ovl/work /tmp/ovl/merged
# lower1 写在 lowerdir 列表首位，优先级最高；同名文件 a.txt 应显示 lower1
cat /tmp/ovl/merged/a.txt
# 目录项跨层合并，only-l2.txt 只存在于 lower2 仍可见
cat /tmp/ovl/merged/only-l2.txt
# 读取 lower 文件不产生 upper 副本
sudo ls -l /tmp/ovl/upper/a.txt || true
# 首次写触发 copy-up：整个 a.txt 被复制到 upper，然后追加
# 之后 lower1/a.txt 仍是原内容，修改只存在 upper/a.txt
echo append >> /tmp/ovl/merged/a.txt
sudo cat /tmp/ovl/upper/a.txt
sudo cat /tmp/ovl/lower1/a.txt
# 删除仅存在于 lower2 的文件：upper 中生成 whiteout 字符设备 0/0
# 注意 lower2/only-l2.txt 仍物理存在，但 merged 查找被 0/0 墓碑截断
sudo rm /tmp/ovl/merged/only-l2.txt
sudo ls -l /tmp/ovl/upper/only-l2.txt
ls /tmp/ovl/merged/only-l2.txt || true
# 删除并重建同名目录，使 upper/dir 带上 opaque 标记，阻断 lower2/dir 的子项合并
sudo rm -rf /tmp/ovl/merged/dir
sudo mkdir /tmp/ovl/merged/dir
sudo getfattr -d -m - /tmp/ovl/upper/dir 2>/dev/null || true
# 期望看到 trusted.overlay.opaque=y 或 user.overlay.opaque=y，具体取决于内核和 userxattr
ls /tmp/ovl/merged/dir/x || true
# 在 Docker 中验证同样的分层层结构
# LowerDir 是镜像只读层链；UpperDir 是容器可写层；MergedDir 是挂载视图；WorkDir 不是用户数据
docker run -d --name ovdemo alpine sleep 10000
docker inspect -f '{{json .GraphDriver.Data}}' ovdemo
UP=$(docker inspect -f '{{.GraphDriver.Data.UpperDir}}' ovdemo)
# 修改镜像内文件触发 copy-up；删除镜像内文件在 upper 层生成 whiteout
docker exec ovdemo sh -c 'echo x >> /etc/profile; rm -f /etc/alpine-release'
sudo ls -l $UP/etc
# 在 upper/etc 下可见 profile 的完整副本，以及 alpine-release 的 0/0 字符设备
docker rm -f ovdemo
```

### 4. 常见误区与进阶思考
误区一：把容器内 rm 当成物理删除和空间回收。OverlayFS 的 lowerdir 对容器只读，rm 仅在上层创建 whiteout 或删除上层副本；镜像 blob、父层数据、共享该镜像的其他容器都不受影响。只有删除整个容器可写层/清理镜像 blob 才释放对应空间；在镜像构建中删除大文件也不会让旧层消失，反而新增一个 whiteout 层，除非做 squash/重建基础层。
误区二：把 merged 当成启动时复制合并出来的实体目录，或把 whiteout 当成普通空文件。merged 是 VFS 挂载视图；首次写才 copy-up，且会复制整个文件，修改大文件会放大容器层。镜像 layer tar 用 .wh.<name> 和 .wh..wh..opq 表示删除/目录遮挡，overlay2 运行时通常落成 0/0 字符设备或 xattr；它不是内容为空的普通文件，不能用普通文件语义处理。
思考题：镜像层 L0 有 /d/x，L1 删除 /d 并重新创建同名目录，L2 再在 /d 下写入 y；容器 upper 又删除 /d/y。请从 lowerdir 优先级、whiteout、opaque xattr、copy-up 和 dentry 查找角度，推导 merged 中 /d 的最终可见项，并解释为什么 whiteout 不能写到共享 lowerdir。
