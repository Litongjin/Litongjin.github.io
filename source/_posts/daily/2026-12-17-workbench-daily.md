---
title: "工作台日报 · 2026-12-17"
date: 2026-12-17 09:33:41
categories: [工作日记]
tags: ["日报", "AI Agent", "大模型", "开源", "网络安全"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-12-17

## 🔥 行业热点

- [Evaluating AI agents on open-ended computer architecture design](https://arxiv.org/abs/2612.21142) — *Hacker News*
  - 📌 **内容**：围绕如何评估 AI 智能体在开放式计算机体系结构设计任务中的表现，涉及智能体评测与工程化设计。
  - 💡 **学习**：可学习面向开放式任务的 Agent 评测设计：如何定义目标、衡量方案质量与失败模式。
  - 🧭 **拓展**：可尝试搭建小规模体系结构设计任务，对比不同 Agent 的规划与迭代策略。
- [Opensky – Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) — *Hacker News*
  - 📌 **内容**：一个面向 OpenAI 相关能力的开源替代项目，体现 AI 工具链的开源化趋势。
  - 💡 **学习**：可关注其接口兼容、部署方式与开源实现思路，作为自建 AI 工具的参考。
  - 🧭 **拓展**：可阅读源码并本地部署，对比闭源服务的 API 设计与功能边界。
- [Allstate has been attacked almost continuously by AI tools](https://www.allstate.com/serviceupdate) — *Hacker News*
  - 📌 **内容**：报道企业持续遭遇由 AI 工具驱动的攻击，反映自动化攻击对安全防护的压力。
  - 💡 **学习**：可学习 AI 时代的安全防护思路：异常流量检测、速率限制与自动化攻击面管理。
  - 🧭 **拓展**：可在测试环境模拟自动化攻击流量，验证 WAF、限流与告警策略。
- [Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) — *Hacker News*
  - 📌 **内容**：一位高龄开发者用 AI 构建个人智慧/问答类应用，展示低门槛 AI 产品实践。
  - 💡 **学习**：可学习如何把 AI 能力封装成面向特定人群的轻量应用与交互体验。
  - 🧭 **拓展**：可复用一个 LLM API 做垂直问答小产品，验证提示词与内容组织方式。
- [LoomNano: Three tiny transformers you can train from scratch](https://github.com/kaicianflone/LoomNano) — *Hacker News*
  - 📌 **内容**：提供可从小规模训练入门的微型 Transformer 项目，适合理解模型训练全流程。
  - 💡 **学习**：可学习 Transformer 的最小实现、训练循环与从零训练小模型的调试方法。
  - 🧭 **拓展**：可克隆项目后调整层数/数据/超参，观察 loss 与生成效果变化。
- [Zap Maintaining stable context size through forgetting](https://timkellogg.me/blog/2026/12/10/zap) — *Hacker News*
  - 📌 **内容**：讨论通过“遗忘”机制维持稳定上下文长度的思路，面向长对话或 Agent 上下文管理。
  - 💡 **学习**：可学习上下文压缩、记忆淘汰与信息保留策略的设计权衡。
  - 🧭 **拓展**：可在长对话应用中实现滑动窗口/摘要淘汰策略，并对比答案质量。
- [Show HN: Arden, open-source, local-first personal agent for Mac](https://github.com/arden-hq/arden) — *Hacker News*
  - 📌 **内容**：一个开源、本地优先的 Mac 个人 Agent，体现本地 AI 助手与隐私优先趋势。
  - 💡 **学习**：可学习本地优先 Agent 的架构：本地模型/工具调用、权限边界与数据存储。
  - 🧭 **拓展**：可本地运行并审查其工具调用与权限模型，评估隐私与可用性。
- [Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g) — *Hacker News*
  - 📌 **内容**：研究者公开 iOS 零日漏洞，涉及移动系统漏洞披露流程与安全风险。
  - 💡 **学习**：可学习零日披露伦理、厂商响应流程以及移动端漏洞防护的重要性。
  - 🧭 **拓展**：可关注漏洞公告与修复时间线，理解负责任披露与公开披露的差异。
- [Volumetric clouds in WebGL 2, rendered in real time in the browser](https://cloud-lab-lovis.vercel.app) — *Hacker News*
  - 📌 **内容**：在浏览器中用 WebGL 2 实时渲染体积云，展示前端图形编程与着色器实践。
  - 💡 **学习**：可学习体积渲染、噪声函数、光线步进与 WebGL 性能优化。
  - 🧭 **拓展**：可在 CodePen/本地复现 demo，调整步进次数与分辨率观察性能/画质权衡。
- [Micron and Apple expand partnership with American-made memory](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) — *Hacker News*
  - 📌 **内容**：存储芯片厂商与终端厂商扩大合作，涉及硬件供应链与本地制造。
  - 💡 **学习**：可了解内存芯片在终端设备中的角色，以及硬件供应链对软件生态的影响。
  - 🧭 **拓展**：可跟踪相关芯片规格与终端产品拆解，理解内存带宽/容量对应用性能的影响。

## 🌟 GitHub 热门开源项目

- [firecrawl/firecrawl（MCP 工具）](https://github.com/firecrawl/firecrawl) — *GitHub · TypeScript · +19.1k/周 · 总 221.1k star*
  - 📌 **是什么**：一个把网页抓取、渲染并转换成干净 Markdown 再交给 LLM 的开源抓取基础设施，同时提供搜索与结构化数据抽取能力。
  - 💡 **学习点**：学习如何把任意网页清洗成 LLM 友好的上下文，这是 RAG 与「Agent 联网」最关键的数据入口环节。
  - 🧭 **上手**：先跑一次抓取示例，把同一个页面的原始 HTML 与返回的 Markdown 并排对比，观察它丢弃了哪些噪声、保留了哪些结构。
- [Ebony-Vinyl/dsh-our-free-model（开发工具）](https://github.com/Ebony-Vinyl/dsh-our-free-model) — *GitHub · JavaScript · 周增量统计中 · 总 99.0k star*
  - 📌 **是什么**：一个给 dsh 代理工具安装的插件，让本地代理无需登录或填 API Key 就能调用多个前沿模型。
  - 💡 **学习点**：观察模型提供方如何被抽象成统一的 OpenAI 兼容接口，理解前端接入多个 LLM 时应有的适配层设计。
  - 🧭 **上手**：先读插件的 provider 配置文件，看它如何把不同模型映射到同一套 OpenAI 兼容端点与调用参数。
- [Panniantong/Agent-Reach（MCP 工具）](https://github.com/Panniantong/Agent-Reach) — *GitHub · Python · +9.4k/周 · 总 121.4k star*
  - 📌 **是什么**：一个 Python 命令行工具，把 Twitter、Reddit、YouTube、GitHub 等平台的内容读取与搜索统一成 Agent 可直接调用的能力。
  - 💡 **学习点**：学习如何把多源外部数据封装成 Agent 可调用的工具接口，而不是在前端里手写各种爬虫。
  - 🧭 **上手**：跑一遍针对单个平台的命令示例，观察它输出的结构化结果如何被整理成可塞进提示词的上下文。
- [paperclipai/paperclip（Agent 框架）](https://github.com/paperclipai/paperclip) — *GitHub · TypeScript · +8.3k/周 · 总 122.4k star*
  - 📌 **是什么**：一个面向团队的 Agent 管理应用，用于在工作场景中编排、治理和监控多个 AI Agent。
  - 💡 **学习点**：看多 Agent 编排与权限治理的产品化设计，理解 Agent 从个人 Demo 走向团队协作还差哪些工程能力。
  - 🧭 **上手**：从它的 Agent 编排配置与权限模型目录读起，对照自己设想的 Agent 工作流画出对应关系。
- [alibaba/open-code-review（开发工具）](https://github.com/alibaba/open-code-review) — *GitHub · Go · +7.5k/周 · 总 59.5k star*
  - 📌 **是什么**：阿里开源的代码评审工具，采用「确定性流水线 + LLM Agent」的混合架构，输出精确到行级的多语言评审意见。
  - 💡 **学习点**：学习规则引擎负责基础判断、LLM 负责语义增强的混合架构，这比纯 LLM 方案更可控，更适合真正落地的 AI 应用。
  - 🧭 **上手**：先读内置规则集与 LLM Agent 之间的职责边界，弄清哪些判断交给规则、哪些交给模型。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue watch 双向同步死循环
- **技能点**：识别并拆解「状态A → 数组 → 状态B → 状态A」的双向 watch 环，掌握在每一跳加值比较守卫的写法
- **坑点**：折叠标志变化触发 watch 写回 localPanelSizes（新数组引用），deep watch 又回写标志；即使最终值没变，新数组引用本身就会再次唤醒对方，直至 Maximum recursive updates exceeded
- **解决方案**：写回前先逐项比较，相等就直接 return，绝不赋新数组；回写标志时也先比 当前值 !== 推导值
```text
const next = [leftWidth, 'auto', rightWidth]
const cur = localPanelSizes.value
if (next[0] === cur[0] && next[2] === cur[2]) return
localPanelSizes.value = next

// 反向
if (isFilePreviewFolded.value !== derivedFolded) isFilePreviewFolded.value = derivedFolded
```
- **拓展**：凡是 watch 做双向同步，一律视为潜在环，先画数据流再决定单向源；可用 computed + 单一来源替代互写
- *来源：admin-workspace-new | 2026-08-11*

### 2. 事件冒泡破坏组件行为
- **技能点**：定位「点了复制却触发展开/收起」这类冒泡型 Bug，并按职责边界选择修复位置
- **坑点**：footer 里 CopyText 的点击冒泡到外层容器的 @click=handleQuestionClick，导致复制同时切换展开态；若顺手在共享 copyText.vue 里加 stopPropagation，会把业务语义污染进通用组件
- **解决方案**：在业务组件调用处加 @click.stop，共享组件回退保持无 event 参数、无 stopPropagation 的通用形态
```text
<CopyText
  :text="`题目编号: ${data.questionId}`"
  :copyText="data.questionId"
  @click.stop
/>
```
- **拓展**：通用组件只暴露能力不承载业务语义；业务侧优先用事件修饰符而非改组件内部
- *来源：admin-workspace-new | 2026-08-11*

### 3. 共享组件的插槽透传扩展
- **技能点**：在不改共享布局组件内部逻辑的前提下，通过条件插槽透传替换官方 UI 元素
- **坑点**：官方折叠图标样式与业务设计不符，直接改组件内部会侵入通用逻辑，且影响其它调用方
- **解决方案**：ResizablePanels 新增 #start-collapsible 透传插槽（$slots 判断存在才渲染），官方图标 display:none；业务侧用 svgIcon + CSS rotate(180deg) 区分收起/展开态，折叠动作仍由组件原生处理
```text
<!-- ResizablePanels/index.vue -->
<slot v-if="$slots['start-collapsible']" name="start-collapsible" />

.ql-splitter-collapsible-icon { display: none; }
```
- **拓展**：同类需求（自定义分页器、自定义空状态）都可按「透传插槽 + 隐藏默认」模式沉淀为组件规范
- *来源：admin-workspace | 2026-08-10*

### 4. 组件能力按需裁剪
- **技能点**：判断通用组件哪些能力该保留、哪些调用方该停用，用最小状态维持功能
- **坑点**：为「记住宽度」引入 storageKey + 折叠标志 + 双向同步，反而成为死循环与状态歧义的源头；需求只要拖拽+折叠+最小宽
- **解决方案**：删掉持久化与两个折叠标志及其 watch，localPanelSizes 退化为纯内部状态；显隐改用 <template v-if="isAiReviewer" #panel-2>；组件 storageKey 能力保留，空 key 时 saveStorage 自动跳过，仅调用方不再传
```text
const saveStorage = () => {
  if (!props.storageKey) return
  // ...
}
```
- **拓展**：删除后 grep 确认 0 处残留引用；通用组件的可选能力应由调用方按需启用，而非默认全开
- *来源：admin-workspace-new | 2026-08-11*

### 5. 工具栏按钮的常量与类型导出
- **技能点**：把「隐式可选项」显式化为常量 + 联合类型，提升组件 API 的可发现性与类型安全
- **坑点**：业务方不知道 :toolbar-order 能传哪些名字，公式/填空还必须额外配 customButtons 才生效，属于隐式契约，容易配错且无类型提示
- **解决方案**：导出 TOOLBAR_BUTTONS 常量与 ToolbarButtonName 类型；补全默认按钮映射，formula/image 无条件注册内置 handler；业务侧用 B.xxx 常量声明工具栏
```text
export const TOOLBAR_BUTTONS = [
  'undo', 'redo', 'divider', 'fillInInsert', 'formula', 'image',
] as const
export type ToolbarButtonName = typeof TOOLBAR_BUTTONS[number]

// 业务侧
const toolbarOrder: ToolbarButtonName[] = [B.undo, B.bold, B.formula]
```
- **拓展**：后续新增按钮只需改常量文件一处，业务侧类型提示与校验自动生效
- *来源：admin-workspace-new | 2026-08-11*

### 6. 编辑未落盘的核查
- **技能点**：建立「改完即核验磁盘真实内容」的习惯，识别会话切换/工具重放导致编辑丢失的风险
- **坑点**：会话前期的部分 edit 实际未落盘，会话切换后磁盘仍是旧版，若按记忆认为已改完就会得出错误结论
- **解决方案**：收口前重读目标文件确认内容与预期一致，必要时重新应用改动，并以 lint 0 错误 + 关键符号存在性作为落地证据
- **拓展**：对关键改动做「写后读」校验，或把改动点整理成可重放的清单，减少对会话上下文的依赖
- *来源：admin-workspace-new | 2026-08-11*

