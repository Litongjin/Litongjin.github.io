---
title: "工作台日报 · 2026-12-05"
date: 2026-12-05 16:41:46
categories: [工作日记]
tags: ["日报", "AI安全", "AI科研", "密码学", "AI评测"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-12-05

## 🔥 行业热点

- [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) — *Hacker News*
  - 📌 **内容**：讨论AI是否重新发现了NSA早已掌握的密码攻击，聚焦模型在安全研究中的发现能力与可信度。
  - 💡 **学习**：可学习如何用AI辅助密码分析、验证已知攻击以及评估自动化安全研究的可靠性。
  - 🧭 **拓展**：可复现相关攻击思路或阅读原始密码论文，核对AI结论是否只是重新包装。
- [Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/) — *Hacker News*
  - 📌 **内容**：反映GCP中AI相关用量告警延迟可能造成高额云账单，突出云成本治理风险。
  - 💡 **学习**：可学习云平台预算告警、用量监控、自动熔断和成本异常检测的设计。
  - 🧭 **拓展**：可在GCP/AWS/Azure配置预算告警、限额和自动停止策略做演练。
- [Claude still falls for old jailbreak exploits](https://spectrum.ieee.org/anthropic-ipo-security) — *Hacker News*
  - 📌 **内容**：指出Claude仍可能被旧有越狱提示攻破，说明大模型安全对齐仍存在遗漏。
  - 💡 **学习**：可学习常见jailbreak模式、红队测试方法和模型输入输出防护策略。
  - 🧭 **拓展**：可在授权沙箱中用公开越狱样例测试不同模型，并记录绕过与修复效果。
- [OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf]](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) — *Hacker News*
  - 📌 **内容**：OpenAI相关论文宣称证伪四维光滑庞加莱猜想，体现AI参与形式化数学研究的趋势。
  - 💡 **学习**：可关注AI辅助定理证明、形式化验证和数学发现的工作流与可信度评估。
  - 🧭 **拓展**：可阅读PDF并查找是否已形式化、同行评议或存在争议反驳。
- [OpenAI's matrix multiplication paper solved a harder problem in computer science](https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/) — *Hacker News*
  - 📌 **内容**：OpenAI矩阵乘法论文被认为解决了更困难的计算机科学问题，指向AI辅助算法发现。
  - 💡 **学习**：可学习矩阵乘法复杂度优化、算法构造思路以及AI在理论计算机科学中的作用。
  - 🧭 **拓展**：可实现论文算法并与传统矩阵乘法做基准测试，验证常数因子和适用场景。
- [Make Me a Million-Bench: a benchmark where AIs build companies in the real world](https://andonlabs.com/evals/mmm-bench) — *Hacker News*
  - 📌 **内容**：提出让AI在真实世界中构建公司的评测基准，强调端到端Agent能力考验。
  - 💡 **学习**：可学习如何设计长周期、多约束、真实反馈的Agent评测与商业任务拆解。
  - 🧭 **拓展**：可用模拟市场环境搭建小型评测，衡量规划、执行、资源管理和收益指标。
- [Forms at U.S. banks sending hashed data, including SSNs, to X or Reddit](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) — *Hacker News*
  - 📌 **内容**：报道银行表单将含SSN哈希的数据发往X或Reddit，揭示第三方脚本与隐私外泄风险。
  - 💡 **学习**：可学习网页数据流审计、哈希去标识化局限和第三方追踪防护。
  - 🧭 **拓展**：可用浏览器网络面板抓取表单提交链路，检查是否存在跨域数据发送。
- [I just heard from a reliable source that ECC P-256 was broken](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) — *Hacker News*
  - 📌 **内容**：围绕ECC P-256可能被破解的传闻，提醒关注椭圆曲线算法安全与迁移准备。
  - 💡 **学习**：可学习密码算法漏洞披露流程、曲线强度评估和密钥体系应急迁移。
  - 🧭 **拓展**：可跟踪NIST、OpenSSL、SSH/PGP等官方公告，并盘点系统中P-256使用情况。
- [An OS with no threads: The Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/) — *Hacker News*
  - 📌 **内容**：探讨无线程操作系统与Actor模型，关注以消息传递替代共享内存并发。
  - 💡 **学习**：可学习Actor并发模型、消息调度、状态隔离以及在系统级编程中的取舍。
  - 🧭 **拓展**：可用Erlang/Akka或自写mini actor runtime实现生产者-消费者原型。
- [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) — *Hacker News*
  - 📌 **内容**：Weavon用Rust高度复刻Pandoc，主打小体积、高速度和无需TeX的PDF输出。
  - 💡 **学习**：可学习Rust工具链、文档解析转换管线和替代TeX的排版方案。
  - 🧭 **拓展**：可用典型Markdown/HTML/EPUB样本测试转换保真度、性能与边界格式支持。

## 🌟 GitHub 热门开源项目

- [jeecgboot/JeecgBoot（LLM 应用）](https://github.com/jeecgboot/JeecgBoot) — *GitHub · Java · +368/周 · 总 48.7k star*
  - 📌 **是什么**：一个 Java 低代码平台，强调用 AI 生成业务差异并集成权限、工作流、报表、知识库等能力。它也内置聊天、知识库、流程编排与 MCP 相关应用平台。
  - 💡 **学习点**：前端工程师可学习如何将 LLM、RAG 与 MCP 能力嵌入企业级业务系统。
  - 🧭 **上手**：先跑其 AI 应用平台的聊天或知识库示例，再对比普通低代码生成与 AI 生成业务模块的差异。
- [DietrichGebert/ponytail（Agent Skills）](https://github.com/DietrichGebert/ponytail) — *GitHub · JavaScript · +21.3k/周 · 总 205.0k star*
  - 📌 **是什么**：一组面向编码代理的提示与规则技能，倡导 YAGNI 和少写代码。它把资深工程师的克制判断转成代理可执行的约束。
  - 💡 **学习点**：学会用约束型提示减少过度工程，提升代码审查与最小改动意识。
  - 🧭 **上手**：将其规则接入 Claude/Cursor 类代理后，用一个重构任务对比启用前后的 diff 规模与复杂度。
- [obra/superpowers（Agent 框架）](https://github.com/obra/superpowers) — *GitHub · Shell · +21.2k/周 · 总 333.0k star*
  - 📌 **是什么**：一套以技能为核心的代理开发框架与方法论，用于组织子代理和软件开发流程。它关注如何让代理按可复用能力稳定完成任务。
  - 💡 **学习点**：理解如何把复杂开发任务拆成可复用技能与子代理协作。
  - 🧭 **上手**：先阅读项目文档中的技能定义与调用方式，再用一个小功能尝试编写自己的 skill 描述。
- [pbakaus/impeccable（Agent Skills）](https://github.com/pbakaus/impeccable) — *GitHub · Rust · +20.7k/周 · 总 122.2k star*
  - 📌 **是什么**：为编码代理提供设计词汇与评审标准，帮助识别和抑制低质量 AI 代码。它更像一套让代理做设计审查的语言协议。
  - 💡 **学习点**：学习用明确的设计语言引导代理做更克制、可维护的前端与系统设计。
  - 🧭 **上手**：在代理生成组件后，用它提供的术语做一次 review，对比修改意见是否更具体可执行。
- [affaan-m/ECC（Agent 框架）](https://github.com/affaan-m/ECC) — *GitHub · JavaScript · +20.2k/周 · 总 316.7k star*
  - 📌 **是什么**：面向多种编码代理的性能优化 harness，整合技能、直觉、记忆、安全与研究优先开发。它试图把单次提示增强成可持续的工程系统。
  - 💡 **学习点**：了解如何为代理增加记忆、安全边界和研究式上下文，而不是只靠单次提示。
  - 🧭 **上手**：按文档配置一个 Claude/Codex/Cursor 适配场景，对比加入记忆与安全规则前后的任务稳定性。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue 双向 watch 防循环
- **技能点**：巩固 Vue 响应式双向同步的幂等设计：任何派生写入都要先比较值，再决定是否赋值。
- **坑点**：折叠标志与面板尺寸互相 watch，且每次都创建新数组；即使最终值没变，deep watch 也会因引用变化继续触发，形成 Maximum recursive updates。
- **解决方案**：在 syncSizesFromFlags 中计算 next 后逐项比较，相等直接 return；回写标志时也先判断当前值 !== 推导值，避免无变化赋值。
```text
const next = [left, 'auto', right];
if (next[0] === sizes.value[0] && next[1] === sizes.value[1] && next[2] === sizes.value[2]) return;
sizes.value = next;

watch(sizes, (val) => {
  const derived = getDerived(val);
  if (derived.left !== leftFlag.value) leftFlag.value = derived.left;
}, { deep: true });
```
- **拓展**：可沉淀为 useTwoWaySync 或代码审查清单：双向 watch 必须两端都有值守卫。
- *来源：admin-workspace-new | 2026-08-11.md*

### 2. 通用组件冒泡隔离
- **技能点**：掌握事件边界治理：通用组件保持纯粹，业务容器负责阻止冒泡带来的误触发。
- **坑点**：卡片内 CopyText 点击冒泡到外层 handleQuestionClick，导致复制同时触发解析展开/收起；若在共享组件里 stopPropagation，会影响所有调用方。
- **解决方案**：在业务组件调用处加 @click.stop，并让 copyText 只复制编号、text 负责展示，共享组件不携带业务事件修饰。
```text
<CopyText :text='title' :copy-text='id' @click.stop />
```
- **拓展**：可延伸到按钮、链接、复制图标嵌在可点击卡片或列表项时的交互冲突检查。
- *来源：admin-workspace-new | 2026-08-11.md*

### 3. 面板显隐状态收敛
- **技能点**：巩固组件状态收敛能力：把显隐、尺寸、持久化拆成单一职责，避免魔法字符串和多重同步。
- **坑点**：右栏显隐藏在 sizes 的 hidden 字符串里，又叠加折叠标志、storageKey 和双向 watch，导致状态源混乱且容易递归更新。
- **解决方案**：删除尺寸持久化和双向同步，localPanelSizes 只保留拖拽内部状态；右栏直接用 v-if 控制插槽，不再用字符串标记 hidden。
```text
<template v-if='isAiReviewer' #panel-2>...</template>
const localPanelSizes = ref([760, 'auto', 400]);
// 不传 storageKey，也不再 watch flags <-> sizes
```
- **拓展**：可推广到 splitter/resizable 组件设计：显隐走 slot/v-if，尺寸走受控数组，持久化作为可选能力。
- *来源：admin-workspace-new | 2026-08-11.md*

### 4. 编辑器工具栏类型化
- **技能点**：掌握组件 API 的类型化设计：用常量与联合类型暴露合法选项，降低业务配置成本。
- **坑点**：业务不知道 toolbar-order 支持哪些按钮名，公式/填空还要额外配置 customButtons，导致注册分散、易漏且难以校验。
- **解决方案**：导出 TOOLBAR_BUTTONS 常量和 ToolbarButtonName 类型，内置 handler 无条件注册，样式层自动补图标，业务侧用常量声明工具栏。
```text
export const TOOLBAR_BUTTONS = { undo: 'undo', formula: 'formula' } as const;
export type ToolbarButtonName = typeof TOOLBAR_BUTTONS[keyof typeof TOOLBAR_BUTTONS];
<QuillEditorNew :toolbar-order='[B.undo, B.formula]' />
```
- **拓展**：可延伸到表格列、菜单项、表单控件等插件式配置：枚举即文档，类型即约束。
- *来源：admin-workspace-new | 2026-08-11.md*

### 5. 插槽透传定制图标
- **技能点**：掌握通过插槽透传做 UI 定制：扩展视觉表现但不侵入原生交互逻辑。
- **坑点**：直接改基础组件内部折叠图标或用全局 CSS 强行覆盖，容易破坏组件通用行为、状态同步和后续升级。
- **解决方案**：ResizablePanels 新增 start-collapsible 插槽并用 $slots 检测；业务传入 svgIcon 与 rotate 状态，官方图标隐藏，原生折叠仍由组件处理。
```text
<template v-if="$slots['start-collapsible']">
  <slot name="start-collapsible" :collapsed="collapsed" />
</template>
<style>.official-collapse-icon { display: none; }</style>
```
- **拓展**：可沉淀为基础组件扩展原则：优先 slot/props/emit，其次样式类，最后才改内部实现。
- *来源：admin-workspace | 2026-08-10.md*

### 6. 线上代码差异排查
- **技能点**：掌握版本差异排查：先确认线上实际运行代码，再判断是逻辑缺陷还是发布/分支不一致。
- **坑点**：本地工作区已有未提交改动，测试环境却运行 master 旧代码，按本地文件排查会误判接口或资源不存在的原因。
- **解决方案**：遇到线上现象与本地代码不一致时，先用 git show master:<file>、部署 commit 或远端分支对比真实基线，再定位问题。
```text
git show master:src/service/upload.ts
git log -1 --format=%H origin/master
```
- **拓展**：可延伸到发布流程：启动日志打印版本、错误上报带 commit、PR 合并前校验部署分支。
- *来源：admin-workspace-hr | MEMORY.md*

