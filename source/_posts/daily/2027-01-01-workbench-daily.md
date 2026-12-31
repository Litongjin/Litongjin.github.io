---
title: "工作台日报 · 2027-01-01"
date: 2027-01-01 07:02:46
categories: [工作日记]
tags: ["日报", "AI工具", "大模型", "浏览器", "AI应用"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2027-01-01

## 🔥 行业热点

- [Ladybird is now available for Windows](https://ladybird.org/posts/windows-alpha/) — *Hacker News*
  - 📌 **内容**：Ladybird 浏览器推出 Windows 版本，显示其跨平台支持继续扩展，也为观察独立浏览器项目在 Windows 上的兼容性与稳定性提供了入口。
  - 💡 **学习**：可关注浏览器移植中的平台抽象、构建系统、渲染流程与系统 API 适配，以及如何通过 Web 平台测试验证兼容性。
  - 🧭 **拓展**：在 Windows 上从源码构建，并用同一组站点和 Web Platform Tests 对比其他浏览器，记录崩溃与渲染差异。
- [ChatGPT Desktop uploads local code with training and analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) — *Hacker News*
  - 📌 **内容**：标题指称 ChatGPT 桌面端在关闭训练和分析后仍会上传本地代码，核心问题是隐私开关是否覆盖所有数据通路；相关指控仍需结合证据核实。
  - 💡 **学习**：可学习审计桌面 AI 工具的网络请求、文件访问和遥测行为，理解“不参与训练”不等于“数据不离开本机”。
  - 🧭 **拓展**：在隔离环境中使用无害示例代码，抓取不同隐私设置下的网络请求，并核对域名、请求内容和服务端说明。
- [Researcher Used an iPhone Camera and AI to Reconstruct Sound from a Vinyl Record](https://petapixel.com/2026/12/28/researcher-used-an-iphone-camera-and-ai-to-reconstruct-sound-from-a-vinyl-record/) — *Hacker News*
  - 📌 **内容**：这项尝试把 iPhone 摄像头与 AI 结合，从黑胶唱片的视觉信息中重建声音，展示了非接触式传感和跨模态信号恢复的思路。
  - 💡 **学习**：可学习从图像序列估计物理变化、再映射为音频信号的建模方法，并重点关注同步、采样、噪声和重建质量评价。
  - 🧭 **拓展**：可用带同步参考音轨的唱片视频做小规模实验，以波形、频谱和实际听感对比重建结果。
- [Nice Plaintext Formats](https://aartaka.me/plaintext-formats.html) — *Hacker News*
  - 📌 **内容**：文章围绕好用的纯文本格式展开，价值在于让数据同时便于人阅读、工具处理和长期保存，而不只是追求短期交换方便。
  - 💡 **学习**：可学习如何从可读性、Git diff、流式解析、模式约束和跨语言支持等维度选择文本格式，避免把复杂结构硬塞进不合适的载体。
  - 🧭 **拓展**：为自己的配置或日志设计一种纯文本方案，实测版本差异、错误恢复、流式处理与跨语言读写。
- [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base) — *Hacker News*
  - 📌 **内容**：标题称 River-1-Base 是 2.66T 参数的开放权重模型，关注点不仅是规模，还包括权重可获得性、部署门槛与可复现评测。
  - 💡 **学习**：可学习区分参数规模、开放权重与完整开源或许可自由之间的差别，并估算量化、存储、显存和分布式推理成本。
  - 🧭 **拓展**：先核对模型卡、许可证、权重完整性与公开评测，再针对目标硬件估算部署成本，避免仅凭参数量判断能力。
- [Chromium, The open-source web browser Google Chrome is built from, is in F-Droid](https://f-droid.org/packages/org.chromium.chrome.fdroid/) — *Hacker News*
  - 📌 **内容**：Chromium 出现在 F-Droid，为用户通过开源应用仓库获取这一浏览器项目提供了新入口，也提醒人们区分 Chromium、Chrome 及不同构建来源。
  - 💡 **学习**：可学习 Chromium 与 Chrome 的关系，以及 Android 软件分发中的源码构建、签名、更新和供应链验证问题。
  - 🧭 **拓展**：在 F-Droid 页面核对源码链接、构建配方、版本、权限和签名信息，再决定是否用于日常浏览。
- ["Good Enough" Local Inference on Mac](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) — *Hacker News*
  - 📌 **内容**：文章以“够用”为标准讨论 Mac 本地推理，重点应是模型质量、速度、内存占用与隐私之间的现实权衡，而非单纯追求最大模型。
  - 💡 **学习**：可学习结合模型规模、量化位宽、上下文长度和 KV cache 估算内存，并用首 token 延迟、生成速度与任务质量综合评测。
  - 🧭 **拓展**：选几档模型和量化版本运行同一组私人任务，记录峰值内存、首 token 延迟、吞吐与答案质量，找到自己的够用点。
- [ARMing Java: digging into an obscure hardware JVM](https://fractalfir.github.io/generated_html/jazelle.html) — *Hacker News*
  - 📌 **内容**：文章挖掘一种冷门硬件 JVM，并把它放到 ARM 与 Java 的语境中，适合了解字节码执行并不只有解释器和 JIT 两条路。
  - 💡 **学习**：可学习硬件执行字节码与软件解释、JIT 编译之间的取舍，以及指令集、运行时和生态兼容性如何共同决定方案成败。
  - 🧭 **拓展**：用几条简单字节码对比解释执行、JIT 与硬件执行的流程；没有对应硬件时可先依据手册或模拟器验证。
- [Show HN: Picgrep – ripgrep for images: cat{2} on sofa -dog, OCR, CLIP](https://github.com/sunmodza/picgrep) — *Hacker News*
  - 📌 **内容**：Picgrep 试图把 ripgrep 式检索体验带到图片，结合 OCR 与 CLIP，并展示“两只猫在沙发上、排除狗”这类组合查询。
  - 💡 **学习**：可学习如何组合 OCR、视觉语义嵌入和查询解析构建图像索引，同时理解语义检索不天然等于精确计数、空间关系或布尔逻辑。
  - 🧭 **拓展**：用一个带人工标注的小图库测试文字、语义、计数和排除条件，分别统计查准率、查全率及失败案例。
- [ARTEX attacks and how to stop them](https://stopartex.com/ttps) — *Hacker News*
  - 📌 **内容**：条目聚焦 ARTEX 攻击及防御；标题未展开攻击面，解读时应先确认其威胁模型、适用组件与前置条件，再讨论防护措施。
  - 💡 **学习**：可按资产、入口、信任边界、攻击路径和影响拆解此类攻击，并将缓解措施映射到预防、检测、日志和恢复环节。
  - 🧭 **拓展**：仅在隔离测试环境复现原文给出的最小攻击链，再验证补丁、权限收紧和告警规则是否真正阻断攻击。

## 🌟 GitHub 热门开源项目

- [tt-a1i/archify（Agent Skills）](https://github.com/tt-a1i/archify) — *GitHub · JavaScript · +14.5k/周 · 总 116.3k star*
  - 📌 **是什么**：将想法、计划或代码库转为交互图、单页解答与代码讲解的 Agent Skill，覆盖架构诊断和 PR 走查等场景。
  - 💡 **学习点**：可学习如何把前端可视化优势与代码分析、技能触发规则结合，交付 Agent 可直接复用的工作流。
  - 🧭 **上手**：按 README 安装技能后，对一个熟悉的前端组件库生成架构图，并逐条核对图中依赖是否能回到源码证据。
- [Graphify-Labs/graphify（Agent Skills）](https://github.com/Graphify-Labs/graphify) — *GitHub · Python · +12.1k/周 · 总 167.6k star*
  - 📌 **是什么**：把代码、文档、数据库结构、配置和 PDF 组织成可查询知识图谱，并以技能形式供编码 Agent 使用，结合本地 AST 解析与 GraphRAG。
  - 💡 **学习点**：重点学习 AST 结构化解析、图关系建模与 GraphRAG 如何互补，避免把代码库检索简化成向量相似度。
  - 🧭 **上手**：在一个小型全栈仓库运行 /graphify，再用同一跨文件问题对比图谱查询与普通文本搜索的结果。
- [blader/humanizer（Agent Skills）](https://github.com/blader/humanizer) — *GitHub ·  · +10.9k/周 · 总 86.3k star*
  - 📌 **是什么**：通过可复用指令改写文本，弱化模板化的 AI 写作痕迹，让语气更自然；它本质上是写作工作流，而非新的检测或生成模型。
  - 💡 **学习点**：可学习如何把模糊的风格要求拆成可执行提示与检查清单，并用事实保持度约束改写质量。
  - 🧭 **上手**：阅读核心技能提示词，对同一段技术文章做改写前后 diff，专门检查术语、事实和链接是否被误改。
- [cathrynlavery/diagram-design（Agent Skills）](https://github.com/cathrynlavery/diagram-design) — *GitHub · HTML · +8.8k/周 · 总 85.0k star*
  - 📌 **是什么**：为编码 Agent 提供编辑式信息图设计规范与生成能力，输出自包含 HTML/SVG，强调克制版式而非默认的 Mermaid 图。
  - 💡 **学习点**：值得借鉴如何用明确的版式与 SVG 约束规范模型输出，让生成结果稳定、可维护且便于前端二次加工。
  - 🧭 **上手**：读技能的版式规范后，用一份组件依赖说明生成单页 HTML/SVG，并直接检查 SVG 结构与移动端可读性。
- [HKUDS/DeepTutor（LLM 应用）](https://github.com/HKUDS/DeepTutor) — *GitHub · Python · +5.6k/周 · 总 70.2k star*
  - 📌 **是什么**：开源的个性化 AI 教学系统，结合多智能体、RAG 与交互式学习，探索持续的学习者支持和深度研究式讲解。
  - 💡 **学习点**：可学习学习者状态、知识检索与多智能体教学流程如何组合成持续交互，而非一次性问答。
  - 🧭 **上手**：按 README 跑通 CLI 或快速开始示例，用一个学习主题跟踪学习者上下文、检索材料与教学回复的调用链。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue 双向 watch 同步守卫
- **技能点**：掌握了定位响应式状态回写环的方法：沿「状态 A → 派生数据 → 状态 B → 状态 A」逐步检查写入，并在每个方向做值比较守卫。
- **坑点**：折叠标志生成新的 sizes 数组，deep watch 又回写标志；即使最终值没变，新数组引用仍会让两个 watch 互相唤醒，最终报 Maximum recursive updates exceeded。
- **解决方案**：写数组前逐项比较，相同则直接 return；回写标志前比较当前值与推导值，只有不同才赋值，切断无变化时的继续传播。
```text
function syncSizesFromFlags(next: Array<number | string>) {
  if (next.every((v, i) => v === localPanelSizes.value[i])) return
  localPanelSizes.value = next
}

watch(localPanelSizes, sizes => {
  const folded = sizes[0] === 0
  if (isFilePreviewFolded.value !== folded) {
    isFilePreviewFolded.value = folded
  }
}, { deep: true })
```
- **拓展**：能单向派生就不做双向同步；正交显隐交给 v-if，通用组件的持久化能力保留、由调用方决定是否启用。
- *来源：admin-workspace-new 2026-08-11*

### 2. 事件冒泡与共享组件边界
- **技能点**：能定位「内部操作触发外层容器行为」的冒泡问题，并把握共享组件与业务组件的修改边界，避免修复一个场景却改变所有调用方行为。
- **坑点**：CopyText 的点击冒泡到卡片容器，导致复制题目编号时同时展开或收起解析；若直接在共享组件内 stopPropagation，会引入不必要的全局行为变化。
- **解决方案**：在业务调用处加 @click.stop，copyText 只负责控制实际复制内容；回退共享 copyText.vue 的侵入式修改，保持其通用。
```text
<CopyText
  :text="`题目编号: ${data.questionId}`"
  :copyText="data.questionId"
  @click.stop
/>
```
- **拓展**：通用组件需要定制 UI 时优先增加插槽或配置透传，业务样式留在调用方，折叠等原生行为仍交给底层组件处理。
- *来源：admin-workspace-new 2026-08-10、2026-08-11*

### 3. 工具栏配置类型化与可发现性
- **技能点**：学会用「常量 + 联合类型 + 默认注册」提升组件 API 的可发现性，让字符串配置既有编辑提示，又保留自定义扩展能力。
- **坑点**：业务方不知道 toolbar-order 可传哪些按钮名；公式、填空等内置能力还隐式依赖 customButtons，只配置工具栏顺序并不会生效。
- **解决方案**：补全默认按钮映射，formula、image 等内置 handler 无条件注册；导出 TOOLBAR_BUTTONS 和 ToolbarButtonName，toolbarOrder 使用 ToolbarButtonName | string，并统一处理图标与 title。
```text
export const TOOLBAR_BUTTONS = {
  undo: 'undo',
  redo: 'redo',
  fillInInsert: 'fillInInsert',
  formula: 'formula'
} as const

export type ToolbarButtonName =
  typeof TOOLBAR_BUTTONS[keyof typeof TOOLBAR_BUTTONS]

export type ToolbarOrder = Array<ToolbarButtonName | string>
```
- **拓展**：让同一常量继续驱动文档、默认映射和示例，避免按钮名、类型与实现多处漂移。
- *来源：admin-workspace-new 2026-08-11*

### 4. 请求路径由实例与网关决定
- **技能点**：能从「请求实例 baseURL + service 路径 + 网关前缀」推导真实 URL，而不是照抄文档或跨模块复制接口常量。
- **坑点**：同一项目的请求实例 baseURL 不同：一个仅为 /api，另一个已含 /hrm；忽略实例差异会造成网关前缀缺失或重复。
- **解决方案**：改 service 前先看顶部 import：默认 http 写全 /hrm/...、/admin/...，baseURL 已含 /hrm 的 { http } 不再重复前缀；网关分发标识不能删。
- **拓展**：把实例选型、真实 URL 示例和 404 排查口径沉淀到请求封装文档，新增接口时按同一清单核对。
- *来源：admin-workspace-hr MEMORY.md*

### 5. 全量格式化后的主干合并
- **技能点**：理解三方合并 base、行布局与冲突面的关系，学会把排版改动和语义改动分离，并用冲突数量验证合并策略。
- **坑点**：己方全量 prettier 后，再把主干格式化做成「镜像分支」合并，因 base 仍未格式化且两侧布局错位，实测冲突由直接合并的 51 文件/118 块放大到 117 文件/414 块。
- **解决方案**：直接 git merge 主干，冲突处整体采纳主干版，再 npm run format 统一排版；最后按清单 grep，在主干基线上重做己方语义成果。
```text
git merge master
npm run format
```
- **拓展**：大重构前约定全仓格式化基线，格式化单独提交，避免与功能改动纠缠。
- *来源：admin-workspace-hr 2026-10-14*

### 6. 先核对磁盘与部署版本
- **技能点**：建立以磁盘文件、部署分支和实际验证结果为事实源的核验习惯，避免把会话记录或本地工作区误认为已经交付、已经部署。
- **坑点**：会话切换后部分 edit 实际未落盘，磁盘仍是旧版；另一案例中 v2 迁移只在未提交工作区，测试环境运行 master 旧码，导致线上现象与本地代码对不上。
- **解决方案**：关键修改后重读文件并验证；现象对不上先对比部署分支，确认提交与部署范围，同时核对已删符号零残留、区分预存 lint 错误与本次新增错误。
```text
git show master:path/to/file.ts
```
- **拓展**：固定收口清单：影响面 grep → 读盘与版本核对 → 最小验证 → 记录未做项，不把过程记忆当成交付事实。
- *来源：admin-workspace-hr 2026-09-24；admin-workspace-new 2026-08-11*

