---
title: "工作台日报 · 2026-12-01"
date: 2026-12-01 07:03:23
categories: [工作日记]
tags: ["日报", "开源", "算法", "编程语言", "网络安全"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-12-01

## 🔥 行业热点

- [No WiFi on British Airways today: SSL certificate expired](https://twitter.com/andrewjscott/status/2127358922671497266) — *Hacker News*
  - 📌 **内容**：英国航空WiFi因SSL证书过期导致不可用，暴露在线服务证书管理风险。
  - 💡 **学习**：建立证书到期监控、自动续期和故障演练，避免单点配置失误影响业务。
  - 🧭 **拓展**：检查自身域名、内部服务和CI/CD中的证书有效期告警。
- [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) — *Hacker News*
  - 📌 **内容**：可视化讲解Agent harness，帮助理解智能体运行外壳、工具调用与评测环境。
  - 💡 **学习**：掌握Agent系统中提示、工具、状态管理和评测harness的设计方式。
  - 🧭 **拓展**：用最小harness接入一个模型和两个工具，记录轨迹并做回归测试。
- [Compare AI models side by side in a spreadsheet format](https://gentable.ai/) — *Hacker News*
  - 📌 **内容**：提供以电子表格式并排比较AI模型的方法，便于横向评估输出差异。
  - 💡 **学习**：设计统一提示集和评分维度，比较质量、成本、延迟与稳定性。
  - 🧭 **拓展**：选取3个模型跑同一组任务，整理成可复现的对比表。
- [Rail Cube in Prolog](https://chen.cat/prolog/railcube/) — *Hacker News*
  - 📌 **内容**：用Prolog实现Rail Cube谜题，展示逻辑编程在约束求解中的应用。
  - 💡 **学习**：学习用规则、事实和回溯表达组合谜题的约束。
  - 🧭 **拓展**：将另一类谜题改写为Prolog约束模型并比较求解效率。
- [Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver) — *Hacker News*
  - 📌 **内容**：Nvdriver是面向Nvidia GPU的清洁室开源Rust Linux内核驱动项目。
  - 💡 **学习**：了解Rust在内核驱动、GPU接口和内存安全实践中的用法。
  - 🧭 **拓展**：在隔离虚拟机中审查驱动接口、构建流程和权限边界。
- [Post-quantum encryption adoption](https://radar.cloudflare.com/post-quantum) — *Hacker News*
  - 📌 **内容**：讨论后量子加密的落地采用情况，关注从算法标准到实际系统的迁移。
  - 💡 **学习**：识别PQC迁移中的混合加密、密钥管理和兼容性风险。
  - 🧭 **拓展**：盘点现有TLS/SSH依赖库，验证其对主流PQC算法的支持。
- [Roc version 0.1.0, eight years in the making](https://rtfeldman.com/roc-0.1.0) — *Hacker News*
  - 📌 **内容**：Roc语言发布0.1.0，标志这一多年开发的函数式后端语言进入早期可用阶段。
  - 💡 **学习**：关注新一代语言在类型系统、编译体验和后端开发上的取舍。
  - 🧭 **拓展**：用Roc实现一个小HTTP服务，评估依赖、部署和错误处理。
- [Uncovering Hidden TCP Throttling in the Linux Kernel](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) — *Hacker News*
  - 📌 **内容**：文章揭示Linux内核中隐藏的TCP节流机制，解释网络吞吐异常的可能来源。
  - 💡 **学习**：学习通过内核参数、拥塞控制和抓包工具定位网络性能瓶颈。
  - 🧭 **拓展**：在测试环境复现高延迟或低吞吐，并用bpftrace或perf跟踪内核路径。
- [The state of Rust allocators in 2026: stabilised](https://cetra3.github.io/blog/state-of-allocators-2026-finally-stabilised/) — *Hacker News*
  - 📌 **内容**：梳理2026年Rust分配器生态的稳定化进展，涉及自定义分配器与内存性能优化。
  - 💡 **学习**：理解Rust中全局分配器选择、碎片控制和性能调优方法。
  - 🧭 **拓展**：用mimalloc、jemalloc等分配器对内存密集型服务做基准对比。
- [AlexNot is a pure-symbolic ARC-AGI-1/2 solver](https://ncase.me/alexnot-paper/AlexNot2026.pdf) — *Hacker News*
  - 📌 **内容**：AlexNot提出纯符号方法求解ARC-AGI基准，探索不依赖大规模神经网络的抽象推理路径。
  - 💡 **学习**：学习符号程序合成、搜索和领域约束在AGI评测中的作用。
  - 🧭 **拓展**：在ARC公开题集上运行符号求解器并与神经网络基线对比。

## 🌟 GitHub 热门开源项目

- [firecrawl/firecrawl（MCP 工具）](https://github.com/firecrawl/firecrawl) — *GitHub · TypeScript · +16.6k/周 · 总 213.7k star*
  - 📌 **是什么**：面向 AI Agent 的数据接入层，把网页抓取、搜索和结构化内容转换整合成统一 API，便于给模型提供实时外部信息。
  - 💡 **学习点**：前端工程师可以学习如何把浏览器端或服务端的数据获取能力封装成 LLM 可调用的工具接口。
  - 🧭 **上手**：先读 README 的快速开始和 API 概览，再用一个小脚本抓取公开页面并转换为 Markdown，观察输出结构。
- [thedotmack/claude-mem（Agent Skills）](https://github.com/thedotmack/claude-mem) — *GitHub · TypeScript · +14.7k/周 · 总 120.9k star*
  - 📌 **是什么**：为编码 Agent 提供跨会话记忆机制，会记录会话过程、压缩关键信息并在后续任务中注入相关上下文。
  - 💡 **学习点**：可学习长期上下文管理、事件日志压缩和检索增强提示的组织方式。
  - 🧭 **上手**：阅读文档中关于记忆写入、压缩和召回的流程说明，并尝试在一个短对话项目中开启持久记忆后比较前后轮上下文差异。
- [paperclipai/paperclip（Agent 框架）](https://github.com/paperclipai/paperclip) — *GitHub · TypeScript · +9.5k/周 · 总 118.5k star*
  - 📌 **是什么**：面向团队场景的 Agent 管理与编排应用，强调技能组织、治理和协作式自动化工作流。
  - 💡 **学习点**：前端工程师可借鉴 Agent 面板、权限治理和工作流可视化在 Web 产品中的实现思路。
  - 🧭 **上手**：从 README 的功能地图入手，重点查看任务编排、技能注册和审计日志相关模块的接口设计。
- [alibaba/open-code-review（开发工具）](https://github.com/alibaba/open-code-review) — *GitHub · Go · +8.3k/周 · 总 57.5k star*
  - 📌 **是什么**：结合确定性流水线与大模型代理的代码审查工具，用于在仓库上下文中生成行级反馈和多语言规则检查。
  - 💡 **学习点**：可学习如何将静态分析、规则引擎和 LLM 判断分层组合，构建可控的开发工具型 Agent。
  - 🧭 **上手**：阅读架构说明中 pipeline 与 agent 的边界，并用一个小型 PR 试跑其审查流程，对比纯 LLM 评审的输出差异。
- [JuliusBrussee/caveman（Agent Skills）](https://github.com/JuliusBrussee/caveman) — *GitHub · Go · +7.7k/周 · 总 124.0k star*
  - 📌 **是什么**：面向编码 Agent 的技能与本地代理，目标是在保留原始信息可恢复的前提下压缩回答和工具输出以降低 token 消耗。
  - 💡 **学习点**：前端工程师可掌握上下文窗口优化、输出摘要和可逆压缩在 Agent 链路里的落地方法。
  - 🧭 **上手**：先读 README 的安装与代理配置说明，再对同一段长日志分别做原始输入和压缩输入，比较模型回答质量与长度。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue 双向同步防死循环
- **技能点**：巩固响应式状态互写时的收敛判断能力，能识别数组/对象引用变化引发的 watcher 递归。
- **坑点**：折叠标志与面板尺寸双向 watch，sync 每次生成新数组，deep watcher 又回写标志，即使值未变也持续触发。
- **解决方案**：每次写入前做等值比较，派生结果相同就 return；回写单个标志前比较当前值与推导值，避免无意义赋值。
```text
const next = calcSizes(flags)
if (isEqual(next, sizes.value)) return
sizes.value = next

watch(sizes, (val) => {
  const derived = deriveFlags(val)
  if (derived.left !== left.value) left.value = derived.left
  if (derived.right !== right.value) right.value = derived.right
}, { deep: true })
```
- **拓展**：可沉淀为“单向 computed 优先，互写必须加 guard”的响应式同步范式。
- *来源：admin-workspace-new | 2026-08-11*

### 2. 事件冒泡与组件边界
- **技能点**：提升从 DOM 事件链定位 UI 误触发的能力，并能在业务层修复而不污染通用组件。
- **坑点**：复制按钮点击冒泡到题目卡片容器，触发解析展开/收起；若直接在共享 CopyText 内 stopPropagation，会影响所有调用方。
- **解决方案**：在业务调用处加 @click.stop，保留通用组件无业务副作用；复制文本与显示文本分离，copyText 只复制编号。
```text
<CopyText
  :text="`题目编号: ${data.questionId}`"
  :copy-text="data.questionId"
  @click.stop
/>
```
- **拓展**：通用组件只负责能力和事件透出，行为组合交给业务组件；排障优先检查事件冒泡路径。
- *来源：admin-workspace-new | 2026-08-11*

### 3. 组件扩展点设计
- **技能点**：掌握用插槽、常量、可选 prop 设计组件扩展点，使通用能力与业务配置解耦。
- **坑点**：工具栏按钮名靠口口相传、折叠图标想改只能侵入通用组件、持久化开关被业务硬编码，导致配置分散和组件职责混乱。
- **解决方案**：导出按钮常量与联合类型；用 $slots 条件透传自定义插槽；storageKey 为空时组件跳过持久化，业务用 v-if 控制显隐。
```text
export const TOOLBAR_BUTTONS = { FORMULA: 'formula', IMAGE: 'image' } as const
export type ToolbarButtonName = typeof TOOLBAR_BUTTONS[keyof typeof TOOLBAR_BUTTONS]

<template v-if="$slots['start-collapsible']" #start-collapsible>
  <slot name="start-collapsible" />
</template>

if (!props.storageKey) return
```
- **拓展**：可沉淀组件 API 检查表：有限集合常量化、视觉扩展走插槽、策略开关走 props/业务层。
- *来源：admin-workspace-new | 2026-08-11*

### 4. 多副本代码一致性校验
- **技能点**：养成跨副本/跨分支引用经验前核对代码基线的习惯，能快速定位“本地有、线上无”的版本差异。
- **坑点**：同项目多个 clone 停在不同分支，某些组件只在部分副本存在；测试环境跑 master 旧码，导致按本地新码排查无效。
- **解决方案**：引用记忆前确认目标文件存在；线上现象与本地不一致时先用 git show master:<file> 对比部署分支。
```text
test -f src/components/quillEditorNew/index.vue
git rev-parse --short HEAD
git show master:src/page/upload/index.vue
```
- **拓展**：可固化为排障清单：副本路径、当前分支、commit、目标文件、部署版本。
- *来源：admin-workspace-hr | 2026-09-24*

### 5. 重构合并控制格式化冲突
- **技能点**：掌握大型重构分支合并主干时的冲突控制策略，避免自动格式化扩大 diff 面。
- **坑点**：先把主干也格式化再 merge 的镜像分支法，使合并 base 与两侧行布局错位，原本仅我方改的文件变成双方都改，冲突暴增。
- **解决方案**：直接 merge 主干，冲突处整体采纳主干基线，随后统一 format，再按 grep 清单在干净基线上重做语义改动。
```text
git merge origin/master
git checkout --theirs -- src
npm run format
rg "新增类型|旧关键函数|迁移标记" src
```
- **拓展**：适用于 Prettier/ESLint 大规模调整；合并前明确“格式化”和“语义变更”分两轮。
- *来源：admin-workspace-hr-talent | 2026-10-14*

### 6. 批量修改落盘校验
- **技能点**：强化多文件/多会话修改后的落盘与引用一致性验证，防止“看起来改了、磁盘没改”。
- **坑点**：会话切换或同消息并行编辑基于同一快照，部分 edit 未落盘或互相覆盖，后续仍按旧代码判断。
- **解决方案**：关键修改逐条顺序执行，完成后用 grep/diff/lint 验证目标符号、调用点和类型已更新。
```text
rg "TOOLBAR_BUTTONS|toolbarOrder" src/components/quillEditorNew
git diff --name-only
npx eslint --ext .ts,.vue src/components/quillEditorNew
```
- **拓展**：可沉淀 AI 协作安全流程：编辑 -> 断言引用 -> 静态检查 -> 记录日报。
- *来源：admin-workspace-new | 2026-08-11*

