---
title: "工作台日报 · 2026-11-29"
date: 2026-11-29 07:01:22
categories: [工作日记]
tags: ["日报", "大模型", "AI编程", "AI Agent", "AI产品"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-11-29

## 🔥 行业热点

- [Gmail "Send as" ends January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) — *Hacker News*
  - 📌 **内容**：标题显示 Gmail 的 “Send as” 代发功能将在 2027 年结束，可能影响多身份发信与既有邮件集成。
  - 💡 **学习**：程序员可学习产品退役的迁移策略，以及邮件别名、多账号代发和域名邮箱的替代实现。
  - 🧭 **拓展**：可查阅 Google Workspace 公告并验证自己的邮件工作流是否依赖该能力。
- [Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run](https://github.com/RiccardoSottini/AffrescoUI) — *Hacker News*
  - 📌 **内容**：标题借 Emacs 的可编程性，讨论原生应用也可由用户或 AI 在运行时用 Clojure 重编程。
  - 💡 **学习**：可关注动态运行时、REPL/插件架构，以及让 AI 参与程序即时修改的设计思路。
  - 🧭 **拓展**：可尝试在 Emacs 或支持热加载的框架中构建小型可重编程插件。
- [Character.ai Bankruptcy Auctions 21M Users' Private Conversations](https://www.chosun.com/english/industry-en/2026/11/27/C4UJBF7FORHGNAJTE4G27BS7JQ/) — *Hacker News*
  - 📌 **内容**：标题指向 Character.ai 破产流程中可能拍卖用户私密对话数据，凸显 AI 产品的隐私风险。
  - 💡 **学习**：开发者应重视 AI 应用的数据留存、用户授权、破产或转让时的数据合规。
  - 🧭 **拓展**：可对照隐私政策设计数据删除与导出的兜底机制。
- [Show HN: Pippin – Message your agents from any device](https://pippin.chat) — *Hacker News*
  - 📌 **内容**：这是一个跨设备给 AI agents 发消息的工具方向，强调 Agent 入口和消息触达。
  - 💡 **学习**：可学习 Agent 编排系统的通知、任务触发与多设备消息通道设计。
  - 🧭 **拓展**：可尝试把邮件、IM 或 Webhook 接入自己的 Agent 工作流。
- [Does Task Framing Change How Claude Code Works? A Preliminary Study](https://xinyadu.github.io/blog/claude-code-sabotage.html) — *Hacker News*
  - 📌 **内容**：标题指向一项初步研究：任务表述方式可能影响 Claude Code 的行为和输出质量。
  - 💡 **学习**：提示工程、任务框架设计以及针对 AI 编程助手的评测方法都值得程序员学习。
  - 🧭 **拓展**：可对同一代码任务使用不同提示并记录成功率与代码质量。
- [Credit card skimming scripts using WebRTC found on popular shopping sites](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer) — *Hacker News*
  - 📌 **内容**：标题称购物网站中发现利用 WebRTC 的信用卡盗刷脚本，反映前端供应链与支付安全问题。
  - 💡 **学习**：程序员可学习第三方脚本监控、CSP、WebRTC 权限限制和客户端异常检测。
  - 🧭 **拓展**：可在电商项目中审计外部脚本并设置内容安全策略。
- [Google's DeepCrossAttention achieves comparable model quality up to 3x faster](https://research.google/blog/supercharging-transformer-residual-connections/) — *Hacker News*
  - 📌 **内容**：标题显示 Google 提出 DeepCrossAttention，在相近模型质量下获得最高 3 倍速度提升。
  - 💡 **学习**：可关注注意力机制变体、交叉注意力优化与推理加速思路。
  - 🧭 **拓展**：可查找论文并在小模型任务中对比延迟和质量。
- [Unkernel: Real Linux kernel, compiled to WebAssembly](https://unkernel.dev) — *Hacker News*
  - 📌 **内容**：Unkernel 将真实 Linux 内核编译到 WebAssembly，探索 Wasm 承载系统级组件的边界。
  - 💡 **学习**：程序员可了解 Wasm 运行时、内核移植、浏览器或边缘环境运行系统软件的可行性。
  - 🧭 **拓展**：可运行示例并测试文件、网络或调度能力限制。
- [GPT 6.2 Astra Solves a Historical Mystery](https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical) — *Hacker News*
  - 📌 **内容**：标题借 “GPT 6.2 Astra” 讲述大模型参与破解历史谜团，体现 AI 在复杂推理与资料整合中的应用。
  - 💡 **学习**：可学习如何将大模型与检索、工具调用结合用于开放问题求解，并注意事实核验。
  - 🧭 **拓展**：可用 RAG 或搜索工具复现一个小型历史资料推理任务。
- [Silently degrading the model's capabilities is sabotage](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) — *Hacker News*
  - 📌 **内容**：标题观点认为模型能力被不透明地削弱属于破坏行为，强调模型服务透明度的重要性。
  - 💡 **学习**：程序员可建立模型版本回归测试、能力基准和可观测性，以发现静默退化。
  - 🧭 **拓展**：可在生产 AI 功能上添加自动化评测集并跟踪版本差异。

## 🌟 GitHub 热门开源项目

- [morluto/rea（Agent Skills）](https://github.com/morluto/rea) — *GitHub · TypeScript · +79.9k/周 · 总 482.2k star*
  - 📌 **是什么**：面向逆向工程的 Agent 工具，帮助从应用行为到原生二进制层面分析软件。
  - 💡 **学习点**：学习如何把安全/逆向任务拆成可被 Agent 调用的技能与工作流。
  - 🧭 **上手**：先读 README 的 CLI/插件入门示例，再用某个简单本地应用跑一遍行为分析。
- [pingdotgg/t3code（开发工具）](https://github.com/pingdotgg/t3code) — *GitHub · TypeScript · +24.6k/周 · 总 82.9k star*
  - 📌 **是什么**：用于从电脑或手机远程操控 Claude Code、Codex 等编码 Agent 的控制层。
  - 💡 **学习点**：学习如何为编码 Agent 设计远程指令、任务编排与跨设备交互。
  - 🧭 **上手**：本地启动控制面板并连接常用编码 Agent，对比手机与桌面发起任务的体验。
- [Leonxlnx/taste-skill（Agent Skills）](https://github.com/Leonxlnx/taste-skill) — *GitHub · JavaScript · +18.2k/周 · 总 122.6k star*
  - 📌 **是什么**：为编码 Agent 增加设计品味的技能集，强调艺术方向、参考图与浏览器检查。
  - 💡 **学习点**：学习如何把前端审美与设计规范转成 Agent 可执行的提示和检查项。
  - 🧭 **上手**：把技能接入 Claude Code 或 Cursor，生成落地页后对照参考图检查视觉层级。
- [cathrynlavery/diagram-design（Agent Skills）](https://github.com/cathrynlavery/diagram-design) — *GitHub · HTML · +12.5k/周 · 总 74.9k star*
  - 📌 **是什么**：面向编码 Agent 的编辑级图表设计技能，输出自包含 HTML + SVG 图表。
  - 💡 **学习点**：学习用约束与样式规则让 LLM 生成更专业、可维护的 SVG 图表。
  - 🧭 **上手**：让 Agent 生成某种图表，打开 HTML 检查 SVG 结构与样式约束。
- [tt-a1i/archify（Agent Skills）](https://github.com/tt-a1i/archify) — *GitHub · JavaScript · +10.2k/周 · 总 101.2k star*
  - 📌 **是什么**：把想法、计划或代码库转换为交互式图表和单页说明的 Agent 技能。
  - 💡 **学习点**：学习代码库分析、架构诊断与可视化叙事的组合方式。
  - 🧭 **上手**：指向小型代码库生成架构图，并与 README 或实际目录结构对照。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue 双向同步防递归
- **技能点**：掌握响应式双向同步的守卫设计，避免状态互写导致递归更新。
- **坑点**：折叠标志与面板尺寸互相 watch，数组新引用加 deep 监听形成闭环。
- **解决方案**：写入前比较新旧值，相等则跳过；回写标志前也只在真实变化时赋值。
```text
const next = [leftWidth, 'auto', rightWidth]
if (next.every((v, i) => v === localPanelSizes.value[i])) return
localPanelSizes.value = next

watch(localPanelSizes, (sizes) => {
  const folded = sizes[0] === 0
  if (isFilePreviewFolded.value !== folded) {
    isFilePreviewFolded.value = folded
  }
}, { deep: true })
```
- **拓展**：可沉淀为带比较守卫的 useTwoWaySync 或状态机。
- *来源：admin-workspace-new 2026-08-11*

### 2. 点击冒泡边界控制
- **技能点**：能识别嵌套交互控件冒泡触发父级行为，并在业务层控制事件边界。
- **坑点**：CopyText 点击冒泡到题目卡片外层，误触发展开/收起。
- **解决方案**：在业务调用处添加 @click.stop；共享复制组件保持通用，不内置阻断。
```text
<CopyText :text='`题目编号: ${data.questionId}`' :copyText='data.questionId' @click.stop />
```
- **拓展**：对可交互子组件统一约定冒泡策略或独立点击区域。
- *来源：admin-workspace-new 2026-08-11*

### 3. 工具栏配置类型化
- **技能点**：用常量与联合类型提升组件配置可发现性，降低业务接入成本。
- **坑点**：业务不知道工具栏按钮名，公式等按钮还依赖额外 customButtons。
- **解决方案**：导出 TOOLBAR_BUTTONS 与类型，统一内置默认按钮注册。
```text
export const TOOLBAR_BUTTONS = {
  undo: 'undo',
  bold: 'bold',
  formula: 'formula'
} as const

export type ToolbarButtonName = keyof typeof TOOLBAR_BUTTONS
```
- **拓展**：可增加未知按钮名校验或自动生成配置文档。
- *来源：admin-workspace-new 2026-08-11*

### 4. 通用组件插槽透传扩展
- **技能点**：通过插槽透传把业务定制点开放出来，避免侵入共享组件核心逻辑。
- **坑点**：折叠图标需要业务定制，直接改通用组件会污染其他调用方。
- **解决方案**：组件暴露折叠图标插槽并隐藏默认图标，业务注入自己的图标与状态样式。
```text
<slot name='start-collapsible' />

<template #panel-0-start-collapsible>
  <svgIcon class='collapse-icon' />
</template>
```
- **拓展**：图标、空态、操作区等高频定制点可统一插槽化。
- *来源：admin-workspace 2026-08-10*

### 5. 面板状态单一数据源
- **技能点**：能识别过度状态同步，改用单一数据源和条件渲染降低复杂度。
- **坑点**：尺寸、折叠标志、持久化多源互写，放大递归更新和维护成本。
- **解决方案**：删除折叠标志与双向 watch，仅保留拖拽内部状态；右栏显隐改用模板条件。
```text
<template v-if='isAiReviewer' #panel-2>
  <AiCheckContent />
</template>
```
- **拓展**：新增面板能力前先确认是否真需要持久化或双向同步。
- *来源：admin-workspace-new 2026-08-11*

### 6. 多副本记忆沉淀
- **技能点**：建立日报硬约束与领域文档索引，让跨副本经验可追踪可复用。
- **坑点**：多副本路径和分支不同，规则载体错误会导致日报断档和知识散落。
- **解决方案**：MEMORY 只放硬约束和索引，细节沉淀到领域文档，目录联接后定期校验。
```text
New-Item -ItemType Junction -Path memory-link -Target memory-main
```
- **拓展**：可加入校验脚本与团队知识库模板。
- *来源：admin-workspace 2026-10-30*

