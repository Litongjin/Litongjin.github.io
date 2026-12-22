---
title: "工作台日报 · 2026-12-23"
date: 2026-12-23 07:02:39
categories: [工作日记]
tags: ["日报", "AI工具", "AI基础设施", "AI安全", "AI编程"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-12-23

## 🔥 行业热点

- [Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/) — *Hacker News*
  - 📌 **内容**：介绍面向科研场景的前沿 AI 能力或平台，强调让科学家直接使用先进模型。
  - 💡 **学习**：关注科研型 AI 工具的 API 与工作流，以及如何把模型能力接入实验和数据分析。
  - 🧭 **拓展**：查看其文档与示例任务，尝试在自有科研数据上做小规模验证。
- [You probably want to train your own decision model](https://www.gradiated.com/library/train-your-own-decision-model/) — *Hacker News*
  - 📌 **内容**：讨论在特定业务中训练自有决策模型，而不是直接依赖通用模型或简单规则。
  - 💡 **学习**：学习如何定义决策任务、构造标注数据并评估自训练模型的收益。
  - 🧭 **拓展**：用公开数据集或业务日志训练基线模型，与规则和通用模型做对比。
- [Making AI represent knowledge more accurately using less space](https://arxiv.org/abs/2612.32595) — *Hacker News*
  - 📌 **内容**：探讨让 AI 更准确、更紧凑地表示知识的方法，可能涉及知识表示与模型压缩。
  - 💡 **学习**：关注知识表示、嵌入压缩和检索增强中的空间与精度权衡。
  - 🧭 **拓展**：在小型知识库上比较不同表示方案的检索准确率与存储占用。
- [An update on OpenAI's approach to safety cases](https://openai.com/index/openai-safety-cases-update/) — *Hacker News*
  - 📌 **内容**：介绍 OpenAI 对安全案例方法的更新，涉及模型风险评估与部署前安全论证。
  - 💡 **学习**：了解安全案例的论证结构、风险分类和发布门禁思路。
  - 🧭 **拓展**：阅读其安全案例框架，并与公开的 AI 风险管理框架对照。
- [“I can't give you that tokenizer”](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) — *Hacker News*
  - 📌 **内容**：围绕 tokenizer 的开放与授权问题展开，涉及大模型分词器的可获取性与兼容性。
  - 💡 **学习**：理解 tokenizer 对模型复现、微调和推理一致性的重要性。
  - 🧭 **拓展**：检查常用开源模型的 tokenizer 许可与实现差异，做一次分词一致性测试。
- [Claude won't finish an XSS audit on my own website without “Defense Access”](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) — *Hacker News*
  - 📌 **内容**：讨论用 AI 助手做网站 XSS 安全审计时遇到的能力或权限限制。
  - 💡 **学习**：学习如何设计分段审计提示、验证 AI 发现并避免盲信自动化安全结论。
  - 🧭 **拓展**：在本地靶场用 SAST/DAST 工具与 AI 辅助交叉验证 XSS 漏洞。
- [Ask HN: Where did you move to from Claude Code](https://news.ycombinator.com/item?id=51002896) — *Hacker News*
  - 📌 **内容**：开发者交流从 Claude Code 迁移到其他 AI 编程工具的经验。
  - 💡 **学习**：对比不同 AI 编程助手的上下文管理、终端集成与成本。
  - 🧭 **拓展**：选一个真实小任务在两类工具中并行完成，记录效率与代码质量。
- [Linux on Apple Silicon M1-M6](https://aurorasilicon.org/) — *Hacker News*
  - 📌 **内容**：介绍在 Apple Silicon 设备上运行 Linux 的进展与适配情况。
  - 💡 **学习**：了解 ARM 平台启动链、驱动适配以及虚拟化与裸机安装的差异。
  - 🧭 **拓展**：在虚拟机或备用设备上按文档尝试安装，记录硬件兼容性。
- [Claude Opus 5.6 requires data retention by default](https://claude.com/changelog/claude-opus-5-6-data-retention) — *Hacker News*
  - 📌 **内容**：讨论某 Claude 新版本默认要求数据保留所引发的隐私与企业合规关注。
  - 💡 **学习**：关注 AI 服务的数据保留策略、零保留选项与企业部署合规差异。
  - 🧭 **拓展**：查阅服务条款和隐私设置，评估团队使用时的数据分级方案。
- [OpenRouter Introduces "Verified ZDR"](https://openrouter.ai/blog/announcements/verified-zdr/) — *Hacker News*
  - 📌 **内容**：介绍 AI 路由平台推出的“已验证零数据保留”类机制，面向隐私敏感调用。
  - 💡 **学习**：理解模型网关中的零保留验证、供应商声明与审计思路。
  - 🧭 **拓展**：对比不同模型 API 的保留政策，设计不含敏感数据的测试调用。

## 🌟 GitHub 热门开源项目

- [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide) — *GitHub · JavaScript · +308/周 · 总 159.9k star*
  - 📌 **是什么**：面向前后端与 AI 全栈的面试与学习知识库，覆盖 Java、Go、计算机基础、数据库、分布式、高并发、系统设计以及 AI 应用开发与 AI 编程。
  - 💡 **学习点**：可系统补齐后端与 AI 应用工程知识，理解 LLM 应用落地所需的架构、数据库与并发基础。
  - 🧭 **上手**：先读其中 AI 应用开发与系统设计相关章节，对照自己现有的前端知识列一张待补清单。
- [pingdotgg/t3code（开发工具）](https://github.com/pingdotgg/t3code) — *GitHub · TypeScript · +39.3k/周 · 总 108.8k star*
  - 📌 **是什么**：用任意电脑或手机远程控制 Claude Code、Codex 等编码 agent 的工具，偏客户端与控制台形态。
  - 💡 **学习点**：观察它如何封装 agent 的会话与流式输出，前端在 agent 交互界面上的经验可直接迁移。
  - 🧭 **上手**：本地跑通后，读它封装 Claude Code/Codex 进程与会话状态的那层代码，对照自己写一个最小远程调用 demo。
- [morluto/rea（Agent Skills）](https://github.com/morluto/rea) — *GitHub · TypeScript · +35.1k/周 · 总 507.8k star*
  - 📌 **是什么**：通用逆向工程工具集，从应用行为分析一直深入到原生二进制，并提供 CLI、MCP 与 agent skills 等接入方式。
  - 💡 **学习点**：看它如何把逆向这类专业能力打包成 agent 可调用的 skill 与工具接口，理解能力产品化的思路。
  - 🧭 **上手**：先读 README 中 CLI 与 MCP 两种接入方式，选其中一个最小示例跑通。
- [heygen-com/hyperframes（LLM 应用）](https://github.com/heygen-com/hyperframes) — *GitHub · TypeScript · +24.3k/周 · 总 112.2k star*
  - 📌 **是什么**：开源 AI 视频编辑器，用 Claude Code、Codex 或配套 Studio 写 HTML 并渲染成 MP4，主打 HTML 到视频的管线。
  - 💡 **学习点**：学习 HTML/CSS 动画如何成为 AI 可生成的视频表达形式，前端技能可几乎原样复用。
  - 🧭 **上手**：跑一个把简单 HTML 动画渲染成 MP4 的示例，再顺着读渲染管线的入口文件。
- [Leonxlnx/taste-skill（Agent Skills）](https://github.com/Leonxlnx/taste-skill) — *GitHub · JavaScript · +12.7k/周 · 总 132.4k star*
  - 📌 **是什么**：给编码 agent 补上“审美”的 agent skills 集合，包含艺术方向、参考图与浏览器端视觉检查，目标是避免千篇一律的 AI 页面。
  - 💡 **学习点**：把设计系统与视觉验收写成 agent skill，是前端转型 AI 开发最顺手的切入点。
  - 🧭 **上手**：读它的 skill 定义文件，看设计原则与浏览器校验步骤如何被描述，再接入自己的项目跑一次生成、截图、检查的循环。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue watch 双向同步加值守卫
- **技能点**：能识别并阻断「状态A→数组→状态B→状态A」这类 watch 互相唤醒的递归环，并在每一步写入前做值比较，从而消除 "Maximum recursive updates exceeded"
- **坑点**：折叠标志与 panelSizes 双向 watch：每次分配新数组引用，deep watch 便触发回写，即使值没变也互相唤醒，直到递归上限
- **解决方案**：写回前先比较：派生数组与当前值相等则 return；回写标志前判断 `当前值 !== 推导值`；更进一步，评估是否根本不需要双向同步
```text
const next = [leftWidth, 'auto', rightWidth]
if (next[0] === localPanelSizes.value[0] && next[2] === localPanelSizes.value[2]) return
localPanelSizes.value = next

watch(localPanelSizes, (val) => {
  const folded = val[0] === 0
  if (isFilePreviewFolded.value !== folded) isFilePreviewFolded.value = folded
}, { deep: true })
```
- **拓展**：凡「视图状态 ↔ 布局/尺寸状态」互转，一律只保留单向推导，另一方作为只读派生 computed，从源头消灭环
- *来源：admin-workspace-new 2026-08-11（batchInput.vue）*

### 2. 事件冒泡在业务侧止血
- **技能点**：能沿 DOM/组件事件链定位「点了按钮却触发了外层行点击」的冒泡根因，并判断修复应落在调用方而非共享组件
- **坑点**：footer 里 CopyText 的点击冒泡到外层容器的 @click 折叠处理函数，复制时意外展开/收起题目卡片
- **解决方案**：在业务组件上直接 `@click.stop`；共享 copyText.vue 保持通用（不塞 stopPropagation），避免污染全局行为
```text
<CopyText
  :text="`题目编号: ${data.questionId}`"
  :copyText="data.questionId"
  @click.stop
/>
```
- **拓展**：为共享组件补充「事件不拦截冒泡」的使用约定，或在业务侧统一用 `@click.stop` 包一层代理方法
- *来源：admin-workspace-new 2026-08-11（questionCard.vue）*

### 3. 共享组件插槽透传扩展
- **技能点**：掌握在不破坏组件通用契约的前提下，用条件插槽透传 + 隐藏原生控件的方式让业务方自定义内部 UI
- **坑点**：组件自带的折叠图标样式无法满足业务，直接改组件会污染所有使用方；不透传则业务只能改源码
- **解决方案**：组件内 `v-if="$slots['start-collapsible']"` 透传具名插槽，并把官方图标 `display:none`；业务侧用 svgIcon + CSS rotate 区分展开/收起态，折叠动作仍由原生逻辑处理
```text
<slot v-if="$slots['start-collapsible']" name="start-collapsible" />

.ql-splitter-trigger-collapsible { display: none; }
```
- **拓展**：把「可透传插槽清单」写进组件文档，按此模式批量补齐 panel 头/尾、空状态等扩展点
- *来源：admin-workspace 2026-08-10（ResizablePanels + batchInput.vue）*

### 4. 能力注册表：常量+联合类型
- **技能点**：能用「常量数组 + 派生联合类型」把组件的可选配置项变成可发现、可校验的 API，替代口口相传的字符串魔法值
- **坑点**：业务方不知道 :toolbar-order 支持哪些按钮名；公式/填空必须额外配 customButtons 才能生效，能力等于藏起来的
- **解决方案**：新增 toolbarButtons.ts 导出 `TOOLBAR_BUTTONS as const` 与 `ToolbarButtonName`，配置里补全默认映射、内置 handler 无条件注册，并在样式层自动写图标与 title；调用方用 `B.xxx` 声明
```text
export const TOOLBAR_BUTTONS = ['undo','redo','divider','fillInInsert','formula','image'] as const
export type ToolbarButtonName = typeof TOOLBAR_BUTTONS[number]

export interface EditorProps {
  toolbarOrder?: ToolbarButtonName | (string & {})
}
```
- **拓展**：同模式复用到图标/筛选字段/列 key 等一切「字符串枚举型配置」，配合 IDE 补全降低接入成本
- *来源：admin-workspace-new 2026-08-11（QuillEditorNew）*

### 5. 删多于加：砍掉过度能力
- **技能点**：能识别「功能叠加产生的复杂度」并主动做减法，把双向同步、持久化等非必要能力整体删除，只保留最小可用集
- **坑点**：拖拽分栏同时做了尺寸记忆/持久化/折叠标志双向同步，多套状态互为镜像，是死循环和后续维护成本的温床
- **解决方案**：明确需求边界后删除 storageKey 传参、两个 folded ref、syncSizesFromFlags 及相关 watch，只留 localPanelSizes 作内部状态；右栏显隐改用 `<template v-if>`，不再用 "hidden" 字符串
```text
<template v-if="isAiReviewer" #panel-2>
  <AiCheckPanel />
</template>

const localPanelSizes = ref([760, 'auto', 400])
const panelCollapsible = [true, false, true]
```
- **拓展**：组件通用能力（如 storageKey）保留在组件层，调用方不传即失效，避免为了删功能去改公共代码
- *来源：admin-workspace-new 2026-08-11（batchInput.vue 精简）*

### 6. 改动落盘与副本版本核对
- **技能点**：养成「改完回读磁盘 + 跨副本先核对文件/分支存在性」的交付习惯，避免汇报了实际未生效的修改
- **坑点**：会话切换后磁盘仍是旧版，前期部分 edit 未落盘；多副本是同项目不同 clone，可能停在不同分支/commit，引用旧结论前不核对就会踩空
- **解决方案**：收尾时回读关键文件确认改动在位（必要时重放未落盘的 edit）；排查「线上现象≠本地代码」先 `git show master:<文件>` 对比部署分支；同文件多处编辑逐条顺序执行
```text
git show master:src/page/upload/index.vue | Select-String 'getStsToken'
git status --short
grep -rn "syncSizesFromFlags" src/   # 确认已删符号 0 处残留
```
- **拓展**：把「回读校验 + 分支/文件存在性确认」固化为交付前检查清单，纳入日报的验证结果栏
- *来源：admin-workspace-new 2026-08-11；admin-workspace-hr MEMORY.md*

### 7. 排坑沉淀为领域文档索引
- **技能点**：掌握「日报记过程、领域文档存结论、索引一行定位」的知识管理分层，把一次性排坑转成可复用资产
- **坑点**：排坑结论散落在日报流水账里，下次遇到同样问题仍要翻记录；纯试错过程混进领域文档又让文档膨胀失真
- **解决方案**：日常随手写当天日报（需求/根因/落地文件/验证结果/未做项），收口时把稳定结论写进对应领域文档，MEMORY.md 只增改一行索引；多副本用 NTFS 目录联接共享同一份记忆
- **拓展**：按触发场景（布局/接口/编辑器/权限）建索引表，让「遇到 X 查 Y」成为条件反射，减少重复排查
- *来源：admin-workspace-hr / -new / -test MEMORY.md*

