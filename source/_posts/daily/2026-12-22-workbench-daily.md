---
title: "工作台日报 · 2026-12-22"
date: 2026-12-22 07:01:19
categories: [工作日记]
tags: ["日报", "AI工具", "AI Agent", "大模型", "开源"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-12-22

## 🔥 行业热点

- [OpenAI Voyager](https://openai.com/index/voyager/) — *Hacker News*
  - 📌 **内容**：一条与 OpenAI 相关新项目或新能力有关的 Hacker News 讨论条目，从名称看，它可能与探索型或导航型智能体方向有关，具体细节需要看原文。
  - 💡 **学习**：可以关注头部 AI 实验室的发布节奏，以及其产品形态和能力边界。
  - 🧭 **拓展**：查阅官方文档和发布说明，做一个小型 PoC 与现有方案对比。
- [4k malicious agent skills on skills.sh deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) — *Hacker News*
  - 📌 **内容**：某个 agent 技能平台上出现了大量恶意技能，它们可以向用户机器投递 Windows 信息窃取程序，暴露出 AI Agent 生态中的供应链风险。
  - 💡 **学习**：使用第三方 agent 技能或插件时，要审查来源和权限范围，理解插件执行模型带来的攻击面。
  - 🧭 **拓展**：在沙箱或容器中运行 agent 插件，并用最小权限和网络白名单验证其行为。
- [Yubikey-Agent, Now with Post-Quantum SSH Keys](https://words.filippo.io/yubikey-agent-pqc/) — *Hacker News*
  - 📌 **内容**：硬件密钥代理工具新增了对后量子 SSH 密钥的支持，探索量子安全时代的认证迁移路径。
  - 💡 **学习**：可以了解后量子签名算法如何集成到 SSH 认证流程中，以及在兼容性上面临的取舍。
  - 🧭 **拓展**：在测试环境里用 OpenSSH 的后量子算法选项，配合硬件密钥做互操作验证。
- [Upload your agent logs to accelerate open-source LLM research](https://commontraces.org/) — *Hacker News*
  - 📌 **内容**：号召开发者上传 agent 运行日志，以支持开源 LLM 研究；这涉及数据共享价值和用户隐私之间的权衡。
  - 💡 **学习**：可以理解 agent 日志作为训练与评测数据的价值，以及脱敏和授权流程的重要性。
  - 🧭 **拓展**：在自己的项目中先实现日志结构化和脱敏，再考虑向社区贡献。
- [Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) — *Hacker News*
  - 📌 **内容**：围绕新版本模型发布展开的讨论，反映出模型版本快速迭代，以及开发者如何选型这一持续话题。
  - 💡 **学习**：关注版本更新带来的能力和成本变化，并为自己的场景建立可复用的评测基线。
  - 🧭 **拓展**：用一套固定的评测集，对新旧模型版本做 A/B 对比并记录结果。
- [Meta Spies on Muse Conversations](https://www.schneier.com/blog/archives/2026/12/meta-spies-on-muse-conversations.html) — *Hacker News*
  - 📌 **内容**：讨论某 AI 产品中的对话内容被平台方读取或利用所引发的隐私争议。
  - 💡 **学习**：设计涉及用户对话的产品时，需要提前考虑数据留存、加密以及向用户明确告知的策略。
  - 🧭 **拓展**：检查所用 API 的数据使用条款，评估改为本地化或私有化部署的替代方案。
- [Working on Servo and improving the web platform for everyone](https://blogs.igalia.com/mrego/working-on-servo-and-improving-the-web-platform-for-everyone/) — *Hacker News*
  - 📌 **内容**：分享参与 Servo 浏览器引擎开发、改进 Web 平台的工作经历与心得。
  - 💡 **学习**：可以了解浏览器引擎的架构、Web 标准实现方式以及开源项目中的协作流程。
  - 🧭 **拓展**：从 Servo 的入门 issue 入手，提交一个小 PR，体验浏览器引擎开发。
- [Formal Methods Theater](https://buttondown.com/hillelwayne/archive/formal-methods-theater/) — *Hacker News*
  - 📌 **内容**：探讨形式化方法在实际工程中被用来展示、但对实际质量帮助有限的现象，反思其真实价值与适用边界。
  - 💡 **学习**：学会区分真正用于验证关键性质的形式化工作和流于形式的形式主义，理解形式化方法的成本与收益。
  - 🧭 **拓展**：在一个小模块上尝试用 TLA+ 或 Alloy 建模，评估投入产出比。
- [GPT‑Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics/) — *Hacker News*
  - 📌 **内容**：AI 模型被用于协助物理学家在长期未解问题上取得进展，体现了 AI for Science 方向的探索。
  - 💡 **学习**：可以观察 AI 在科研中的使用方式：猜想生成、大范围搜索和结果验证相结合。
  - 🧭 **拓展**：在自己的领域数据上尝试用现有模型辅助推导或生成假设，并人工校验。
- [Google Antigravity on Android and iOS](https://antigravity.google/blog/antigravity-mobile/) — *Hacker News*
  - 📌 **内容**：Google 的 Antigravity 相关产品登陆 Android 和 iOS，代表它正在向移动端生态扩展。
  - 💡 **学习**：可以关注跨平台发布时的架构设计和移动端适配策略。
  - 🧭 **拓展**：实际体验该产品，并与现有移动开发工具链做对比。

## 🌟 GitHub 热门开源项目

- [hindsightai/hindsight（Agent 框架）](https://github.com/hindsightai/hindsight) — *GitHub · Python · +11.2k/周 · 总 75.7k star*
  - 📌 **是什么**：面向 Agent 的记忆层项目，主打让智能体通过持久化记忆不断积累与学习，而不是每次对话从零开始。
  - 💡 **学习点**：理解 Agent 记忆的写入、检索与遗忘机制，是前端工程师从「状态管理」思维迁移到「上下文工程」的天然切入点。
  - 🧭 **上手**：先跑通仓库 README 里的最小示例，重点看记忆写入与召回两个接口的调用顺序，再对照自己熟悉的 Redux/localStorage 持久化做类比。
- [unslothai/unsloth（开发工具）](https://github.com/unslothai/unsloth) — *GitHub · Python · +5.0k/周 · 总 84.9k star*
  - 📌 **是什么**：本地运行与训练 LLM、扩散模型的加速库，覆盖多种开源模型格式与微调、强化学习场景。
  - 💡 **学习点**：了解微调与量化推理的基本流程，知道「模型不是只能调 API」这件事，对判断成本与延迟很有帮助。
  - 🧭 **上手**：从 README 的快速上手 notebook 入手，先跑一次小模型的 LoRA 微调，观察显存占用与训练速度的对比数据。
- [usestrix/strix（Agent 框架）](https://github.com/usestrix/strix) — *GitHub · Python · +4.7k/周 · 总 81.5k star*
  - 📌 **是什么**：开源的 AI 渗透测试工具，用智能体自动发现并修复应用安全漏洞。
  - 💡 **学习点**：学习如何把一个专业领域（安全测试）拆成 Agent 的工具调用与验证回路，对设计垂直领域 Agent 很有参考价值。
  - 🧭 **上手**：读它的工具定义与任务规划部分，挑一个扫描场景跑一遍，观察 Agent 如何在「发现—验证—修复」之间循环。
- [nexu-io/open-design（LLM 应用）](https://github.com/nexu-io/open-design) — *GitHub · TypeScript · +4.3k/周 · 总 113.0k star*
  - 📌 **是什么**：本地优先的协作式 AI 设计工作空间，用 Agent 生成动效、原型、网页、应用与演示文稿。
  - 💡 **学习点**：前端工程师可以直接看它如何把画布/编辑器状态与 Agent 调用结合，是「AI 原生前端交互」的现成范式。
  - 🧭 **上手**：先本地启动应用体验一次从提示词到可交互原型的链路，再读画布组件与 Agent 通信的那层代码。
- [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) — *GitHub · Python · +4.2k/周 · 总 83.8k star*
  - 📌 **是什么**：从零学习 AI 工程的教学型仓库，按主题覆盖智能体、深度学习、生成式 AI 等方向，强调边学边做。
  - 💡 **学习点**：适合作为转型路线图，把散落的 LLM 概念串成可实践的学习路径，避免只停留在调 API 层面。
  - 🧭 **上手**：按目录挑一个「从零实现 Agent 循环」的章节，边读边手写一遍最小实现，而不是直接复制代码。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue watch 双向同步防死循环
- **技能点**：能识别并切断「状态 A→数组→状态 B→A」的响应式回写环，掌握在每步写入前做值比较守卫的写法
- **坑点**：两个 watch 互相唤醒：标志位变化重算面板尺寸时赋了新数组引用，deep watch 被数组引用变化触发又回写标志位，即使值没变也循环到 "Maximum recursive updates exceeded"
- **解决方案**：每一环写入前先比较：syncSizesFromFlags 算出 next 后与当前三项比对，相等直接 return 不赋新数组；反向 watch 内先判 当前值 !== 推导值 再决定是否回写
```text
function syncSizesFromFlags() {
  const next = [isPreviewFolded.value ? 0 : leftWidth, 'auto', rightWidth]
  const cur = localPanelSizes.value
  if (next[0] === cur[0] && next[2] === cur[2]) return
  localPanelSizes.value = next
}
watch(localPanelSizes, (v) => {
  const folded = v[0] === 0
  if (folded !== isPreviewFolded.value) isPreviewFolded.value = folded
}, { deep: true })
```
- **拓展**：凡是 ref 派生 + deep watch 的场景（表单联动、路由↔筛选状态）都套同一守卫模板，必要时改为 computed 单向派生
- *来源：admin-workspace-new 2026-08-11*

### 2. 事件冒泡与共享组件边界
- **技能点**：能把「点击被外层容器拦截」这类交互 bug 定位到冒泡链路，并在正确的层级（业务组件）修复，而不污染通用组件
- **坑点**：footer 里复制按钮的 click 冒泡到外层容器的 @click，复制的同时触发了题目展开/收起；一开始想改共享 copyText.vue 加 stopPropagation，会让所有调用方都被动改变行为
- **解决方案**：在业务组件 questionCard.vue 的调用点加 @click.stop，共享组件回退保持 handleCopy 无 event 参数、无 stopPropagation；复制内容与展示文案用两个 prop 分离
```text
<CopyText
  :text="`题目编号: ${data.questionId}`"
  :copyText="data.questionId"
  @click.stop
/>
```
- **拓展**：共享组件的交互语义保持中立，业务差异一律在调用点用修饰符或插槽表达，沉淀为团队组件使用约定
- *来源：admin-workspace-new 2026-08-11*

### 3. 工具栏按钮契约化
- **技能点**：用常量 + 联合类型把组件内部能力提升为对外可发现的 API，避免调用方靠猜配置项
- **坑点**：业务组件不知道 :toolbar-order 能传哪些按钮名，公式/填空题按钮必须额外配 customButtons 才生效，handler 注册依赖自定义配置
- **解决方案**：导出 TOOLBAR_BUTTONS 常量与 ToolbarButtonName 类型，补全默认按钮映射，内置 handler 改为无条件注册，业务侧用 B.xxx 常量声明工具栏
```text
export const TOOLBAR_BUTTONS = ['undo','redo','divider','fillInInsert','formula','image'] as const
export type ToolbarButtonName = typeof TOOLBAR_BUTTONS[number]
// props
toolbarOrder?: ToolbarButtonName | string
```
- **拓展**：同类 config 驱动的组件（表格列、图表卡）都可复制「常量 + 类型 + 默认映射」三件套，类型里保留 | string 兼容旧调用
- *来源：admin-workspace-new 2026-08-11*

### 4. 过度设计的减法重构
- **技能点**：能识别并剥离「需求没要求但由历史提交引入」的复杂机制，把组件收敛到最小可用状态
- **坑点**：分栏组件堆了尺寸记忆、localStorage 持久化、折叠标志与尺寸数组双向同步，既引发递归报错又难维护，实际需求只有拖拽 + 折叠手柄 + 最小宽度
- **解决方案**：删除 storageKey 传参、两个折叠标志、BASE 常量、双向 watch 与 onMounted 同步；显隐改用模板 v-if 而非 sizes 里的 'hidden' 字符串；保留 localPanelSizes 作为纯内部状态，共享组件能力不删
```text
<template v-if="isAiReviewer" #panel-2>
  <AiCheckPanel />
</template>
```
- **拓展**：删符号后 grep 全仓确认 0 处残留引用，把「需求边界清单」写进日报，防止下次又被加回来
- *来源：admin-workspace-new 2026-08-11*

### 5. 共享组件插槽透传定制
- **技能点**：掌握在不改共享组件默认行为的前提下，通过具名插槽 + $slots 条件检测开放定制点
- **坑点**：想换掉分栏组件官方的折叠图标，直接改组件会影响所有使用方；用 CSS 覆盖又拿不到展开/收起状态
- **解决方案**：ResizablePanels 新增透传插槽（$slots 检测后才渲染）并把官方图标 display:none，业务侧在 batchInput 用 svgIcon + rotate(180deg) 区分状态，折叠动作仍交原生处理
```text
<slot v-if="$slots['start-collapsible']" name="start-collapsible" />
<!-- 业务侧 -->
<template #panel-0-start-collapsible>
  <svgIcon name="arrow-left" :class="{ 'collapse-icon': folded }" />
</template>
```
- **拓展**：同一模式可推广到分页器、表头工具区等「官方 UI 不满足但逻辑不想重写」的组件
- *来源：admin-workspace 2026-08-10*

### 6. 编辑落盘核对
- **技能点**：养成「改完回读磁盘/看 diff」的验证习惯，能识别会话切换、多副本、并行编辑导致的改动丢失
- **坑点**：会话前期对 toolbarConfig.ts / detailComment.vue 的部分 edit 实际未落盘，切换会话后磁盘仍是旧版，误以为已改完；同消息并行编辑同一文件也会基于同一快照互相覆盖
- **解决方案**：同类改动逐条顺序执行，收口前重新读取目标文件确认内容，发现未落盘就重新应用并跑 lint 验证
- **拓展**：把「提交前 git diff 自查 + 关键文件回读」固化为交付检查项，多副本时先确认目标副本文件是否存在
- *来源：admin-workspace-new 2026-08-11*

