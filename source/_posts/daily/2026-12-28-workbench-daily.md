---
title: "工作台日报 · 2026-12-28"
date: 2026-12-28 07:02:11
categories: [工作日记]
tags: ["日报", "AI基础设施", "开源", "网络安全", "GPU"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-12-28

## 🔥 行业热点

- [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap) — *Hacker News*
  - 📌 **内容**：前沿 AI 能力大约在 11 个月后出现在可在笔记本运行的开放小模型中，体现模型压缩、蒸馏与开源扩散的趋势。
  - 💡 **学习**：关注小模型、量化与本地推理优化，理解能力下放的时间差。
  - 🧭 **拓展**：用笔记本实测近期开源小模型，对比云端大模型的任务表现。
- [Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023](https://epoch.ai/data-insights/nvidia-euv-capacity-share) — *Hacker News*
  - 📌 **内容**：Nvidia AI 芯片消耗全球 EUV 产能的比例显著上升，反映 AI 加速器对先进制程与光刻资源的拉动。
  - 💡 **学习**：理解半导体制造瓶颈、先进制程与 AI 硬件供应链之间的关系。
  - 🧭 **拓展**：跟踪 EUV 产能分配、先进封装和 AI 芯片供给数据。
- [Proxmox VE flaw lets container console users run commands as root on the host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) — *Hacker News*
  - 📌 **内容**：Proxmox VE 的容器控制台漏洞可让用户以 root 权限在宿主机执行命令，属于虚拟化隔离风险。
  - 💡 **学习**：理解容器与宿主机权限边界，以及虚拟化平台及时打补丁的重要性。
  - 🧭 **拓展**：检查 Proxmox VE 版本并关注官方安全公告与缓解措施。
- [Intel GPU D270: Software Ready for Evolving AI Models](https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html) — *Hacker News*
  - 📌 **内容**：Intel 面向 D270 GPU 的软件栈已为持续演进的 AI 模型做准备，强调驱动、运行时与框架适配。
  - 💡 **学习**：了解 GPU 软件生态如何支撑 AI 模型迭代与推理部署。
  - 🧭 **拓展**：在 Intel GPU 上测试主流推理框架和模型兼容性。
- [Tailremote, a WebRTC desktop streaming that fits on a floppy](https://github.com/LewisOrton/tailremote) — *Hacker News*
  - 📌 **内容**：Tailremote 是一个体积小到可放入软盘的 WebRTC 桌面串流工具，强调轻量远程桌面实现。
  - 💡 **学习**：学习 WebRTC 实时流媒体、桌面捕获与极小二进制体积优化。
  - 🧭 **拓展**：阅读源码并测试其延迟、画质和网络穿透能力。
- [Filling arbitrary shapes with non-overlapping procedural floral patterns](https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/) — *Hacker News*
  - 📌 **内容**：研究如何在任意形状内填充不重叠的程序化花卉图案，涉及计算几何、空间填充与生成式图形。
  - 💡 **学习**：学习程序化生成、碰撞检测和约束布局等图形算法。
  - 🧭 **拓展**：用 Canvas 或 Shader 复现图案填充并可视化调试。
- [New Collision Attacks on SHA-512](https://eprint.iacr.org/2026/3595) — *Hacker News*
  - 📌 **内容**：新的 SHA-512 碰撞攻击研究提示哈希算法的安全边界需要持续评估。
  - 💡 **学习**：理解密码学攻击模型、碰撞攻击原理与哈希安全评估。
  - 🧭 **拓展**：跟踪论文细节并检查所用加密库的更新建议。
- [Asahi Linux Progress Linux 7.4](https://asahilinux.org/2026/12/progress-report-7-4/) — *Hacker News*
  - 📌 **内容**：Asahi Linux 7.4 进展更新，反映 Apple Silicon 上 Linux 支持与驱动适配的持续完善。
  - 💡 **学习**：了解内核驱动开发、硬件逆向与平台适配流程。
  - 🧭 **拓展**：在 M 系列 Mac 上安装测试或阅读相关内核提交。
- [JSON Huang: an algorithm for parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/) — *Hacker News*
  - 📌 **内容**：JSON Huang 是面向 GPU 的 JSON 解析算法，目标是在高吞吐数据处理场景中利用并行计算。
  - 💡 **学习**：学习 GPU 并行解析、内存访问优化与分支控制技巧。
  - 🧭 **拓展**：对其与 CPU JSON 解析器做吞吐和延迟基准测试。
- [Dav1d 1.6.0 Concorde](https://jbkempf.com/blog/2026/dav1d-1.6.0/) — *Hacker News*
  - 📌 **内容**：dav1d 1.6.0 发布，作为 AV1 解码器持续优化解码性能与平台适配。
  - 💡 **学习**：学习视频编解码、汇编优化和多媒体性能工程。
  - 🧭 **拓展**：用不同 AV1 视频样本对比新旧版本解码性能。

## 🌟 GitHub 热门开源项目

> 📈 本周候选 59 个仓库中「Agent 框架」占 21 个，是当前最活跃赛道；周增量破千的仓库：koala73/worldmonitor、Shubhamsaboo/awesome-llm-apps、herdrdev/herdr。

- [koala73/worldmonitor（MCP 工具）](https://github.com/koala73/worldmonitor) — *GitHub · TypeScript · +5.1k/周 · 总 96.3k star*
  - 📌 **是什么**：开源实时全球情报仪表盘，聚合地缘政治、冲突、航运要道、市场与国家风险等数据，并同时提供 REST API 与 MCP server。
  - 💡 **学习点**：学习它如何把实时外部数据源包装成 MCP 工具暴露给 agent，是前端工程师理解“工具层”接口设计的直观样本。
  - 🧭 **上手**：先读仓库里 MCP server 的工具定义与路由部分，再用 MCP Inspector 连上去手动触发一次工具调用看返回结构。
- [Shubhamsaboo/awesome-llm-apps（LLM 应用）](https://github.com/Shubhamsaboo/awesome-llm-apps) — *GitHub · Python · +3.8k/周 · 总 149.7k star*
  - 📌 **是什么**：一个收集了上百个开源 AI Agent、Agent Skills 与 RAG 应用示例的合集仓库。
  - 💡 **学习点**：用现成的小项目快速建立 RAG 与 Agent 的工程直觉，比只读概念更容易迁移前端经验。
  - 🧭 **上手**：挑一个与你前端背景最接近的 RAG 示例本地跑通，然后只改检索参数与 prompt 各一次，对比输出差异。
- [herdrdev/herdr（Agent 框架）](https://github.com/herdrdev/herdr) — *GitHub · Rust · +3.6k/周 · 总 56.6k star*
  - 📌 **是什么**：用 Rust 实现的运行时与多路复用环境，专门承载和编排长时间运行的编码 agent 会话。
  - 💡 **学习点**：看它如何做会话复用、进程隔离与多 agent 并行编排，可以对照浏览器多标签与进程模型来理解。
  - 🧭 **上手**：读 CLI 入口与 multiplexer 模块，跑一次双 agent 并行的示例，观察两者如何共享同一运行时。
- [K-Dense-AI/scientific-agent-skills（Agent Skills）](https://github.com/K-Dense-AI/scientific-agent-skills) — *GitHub · Python · +3.3k/周 · 总 61.9k star*
  - 📌 **是什么**：面向科研场景的 Agent Skills 库，把经过验证的技能包与多个科学数据库接入任意 AI agent。
  - 💡 **学习点**：学习 skill 的封装方式（指令、脚本与领域知识打包成一个可复用能力），这是给 agent 扩展能力的主流模式。
  - 🧭 **上手**：挑一个技能的目录，读它的 skill 描述文件与配套脚本结构，再照这个模板写一个你自己的小技能。
- [garrytan/gstack（Agent Skills）](https://github.com/garrytan/gstack) — *GitHub · TypeScript · +2.9k/周 · 总 146.1k star*
  - 📌 **是什么**：一套给编码 agent 加工程约束的工具集，包含代码评审、QA、危险命令拦截，以及附带证据的 PR 流程。
  - 💡 **学习点**：学习如何用工程化护栏把 agent 生成的“能跑代码”变成“可信任代码”，这是 agent 落地的关键一环。
  - 🧭 **上手**：先读危险命令拦截的规则清单，把它接入你现有的 Claude Code 工作流，用一个删文件的指令验证是否被拦住。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue watch 双向同步防循环
- **技能点**：掌握多状态互相派生的同步设计，能在 watch 链路里加值比较守卫，避免引用变化引发的递归更新
- **坑点**：折叠标志 → 新数组赋值 → deep watch → 回写标志，即使最终值未变也会互相唤醒，最终报 Maximum recursive updates exceeded
- **解决方案**：每一步写入前先做值比较，相等直接 return，不再赋新数组、不再回写标志
```text
const next = [leftWidth, 'auto', rightWidth]
if (next[0] === localPanelSizes.value[0] && next[2] === localPanelSizes.value[2]) return
localPanelSizes.value = next

watch(localPanelSizes, (v) => {
  if (isFilePreviewFolded.value !== v[0] === 0) isFilePreviewFolded.value = v[0] === 0
}, { deep: true })
```
- **拓展**：把「状态 A ↔ 数组 ↔ 状态 B」的双向同步沉淀为通用 composable，或干脆改为单向派生（computed）消除回写
- *来源：admin-workspace-new | 2026-08-11*

### 2. 事件冒泡与共享组件边界
- **技能点**：能定位「点 A 触发 B」类交互 bug 的事件链路，并判断修复应落在业务侧还是共享组件
- **坑点**：footer 中 CopyText 的点击冒泡到外层容器的 @click，导致点复制顺带展开/收起解析
- **解决方案**：在业务组件调用处加 @click.stop 阻断冒泡，共享 copyText 组件回退保持通用，不内嵌 stopPropagation
```text
<CopyText
  :text="`题目编号: ${data.questionId}`"
  :copyText="data.questionId"
  @click.stop
/>
```
- **拓展**：新建通用组件时默认不吞事件，把阻断交给调用方；同步在组件文档写明事件会冒泡
- *来源：admin-workspace-new | 2026-08-11*

### 3. 工具栏按钮常量统一注册
- **技能点**：用常量数组 + 联合类型收敛组件对外配置项，把隐式依赖（必须传 customButtons）改成显式可选项
- **坑点**：业务方不知道 toolbar-order 能传哪些名，公式/填空等按钮必须额外配 customButtons 才生效，接口契约隐晦易漏
- **解决方案**：导出 TOOLBAR_BUTTONS 常量与 ToolbarButtonName 类型，补全默认按钮映射，内置 handler 无条件注册，类型放宽为 ToolbarButtonName | string
```text
export const TOOLBAR_BUTTONS = ['undo', 'redo', 'divider', 'fillInInsert', 'formula', 'image'] as const
export type ToolbarButtonName = (typeof TOOLBAR_BUTTONS)[number]

// type.ts
toolbarOrder?: (ToolbarButtonName | string)[]
```
- **拓展**：其他「字符串枚举式配置」的组件（列配置、筛选项）可复用同款常量+类型导出模式
- *来源：admin-workspace-new | 2026-08-11*

### 4. 需求做减法与状态下放
- **技能点**：识别过度设计（持久化、双向同步）并整块删除，改为最小可用能力 + 单一状态源控制显隐
- **坑点**：拖拽面板同时做了尺寸记忆、持久化、折叠标志双向同步，链路越长越易死循环，维护成本高于收益
- **解决方案**：删掉 storageKey/折叠标志/同步函数，localPanelSizes 只作内部状态；右栏显隐改用 template v-if 而不是 sizes 里的 'hidden' 字符串
```text
const localPanelSizes = ref([760, 'auto', 400])
const panelCollapsible = [true, false, true]

<template v-if="isAiReviewer" #panel-2>...</template>
```
- **拓展**：删除前先 grep 建影响清单，确认 0 处残留引用；通用组件的 storageKey 能力保留但空 key 自动跳过
- *来源：admin-workspace-new | 2026-08-11*

### 5. 共享组件插槽透传
- **技能点**：在封装第三方/内部组件时，用条件 $slots 检测透传内部插槽，让业务侧替换局部 UI 而不改组件本体
- **坑点**：原生折叠图标样式无法满足需求，直接改组件内部会污染通用逻辑
- **解决方案**：ResizablePanels 新增 #start-collapsible 插槽透传并隐藏官方图标，业务侧用 svgIcon + CSS rotate(180deg) 区分展开/收起态
```text
<!-- ResizablePanels -->
<slot v-if="$slots['start-collapsible']" name="start-collapsible" />
<!-- batchInput -->
<template #panel-0-start-collapsible>
  <svgIcon name="arrow-left" :class="['collapse-icon', { folded }]" />
</template>
```
- **拓展**：透传层统一约定「组件名-位置-用途」的插槽命名规范，避免多业务复用时命名冲突
- *来源：admin-workspace | 2026-08-10*

### 6. 编辑落盘与并行写入校验
- **技能点**：建立「改完必验」的习惯：核对磁盘实际内容、按文件逐条顺序编辑，避免静默丢失改动
- **坑点**：会话切换后此前的 edit 实际未落盘（磁盘仍是旧版）；同一文件多个编辑基于同一快照并行执行会互相覆盖
- **解决方案**：改完用 git diff / lint 核对实际文件状态，确认后重新应用；同一文件的多次编辑逐条顺序执行
```text
git diff --stat src/components/toolbar/toolbarConfig.ts
git diff src/components/detailComment.vue
npx eslint src/components/questionCard.vue
```
- **拓展**：把「关键文件改动后 diff 复核 + eslint 0 新增错误」固化为交付前自检清单
- *来源：admin-workspace-new | 2026-08-11*

