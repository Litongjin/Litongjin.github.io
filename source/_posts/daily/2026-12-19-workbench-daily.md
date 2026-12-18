---
title: "工作台日报 · 2026-12-19"
date: 2026-12-19 07:00:43
categories: [工作日记]
tags: ["日报", "大模型", "AI", "AI工具", "AI评测"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-12-19

## 🔥 行业热点

- [Gmail "Send as" for third-party accounts is staying](https://support.google.com/mail/answer/17101213?hl=en) — *Hacker News*
  - 📌 **内容**：说明 Gmail 仍支持为第三方账号配置“以他人身份发送”，涉及邮件客户端与账号委派功能。
  - 💡 **学习**：可了解 SMTP、邮件身份验证与多账号发信配置的兼容性。
  - 🧭 **拓展**：在自有邮件流程中测试 Send as 与 SPF/DKIM/DMARC 的配合。
- [Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/) — *Hacker News*
  - 📌 **内容**：讨论 AI 基准测试的统计误用与局限，提醒排行榜可能掩盖真实能力差异。
  - 💡 **学习**：学习关注评测集污染、指标定义、置信区间和任务代表性。
  - 🧭 **拓展**：用公开评测脚本在业务样本上复现并对比模型表现。
- [Open-source ~30 MB Go alternative to OpenAI Skydive](https://github.com/web-casa/divemakeup) — *Hacker News*
  - 📌 **内容**：介绍一个约 30 MB 的 Go 开源项目，可作为某类 OpenAI/云工具的轻量替代。
  - 💡 **学习**：学习用 Go 构建小体积自托管服务并减少外部依赖。
  - 🧭 **拓展**：本地部署并用真实请求对比功能与资源占用。
- [Ask HN: What is the point of LICENCE in the AI age?](https://news.ycombinator.com/item?id=50954030) — *Hacker News*
  - 📌 **内容**：讨论 AI 时代开源许可证和代码使用边界是否仍然有效。
  - 💡 **学习**：理解许可证、训练数据与模型输出合规之间的差异。
  - 🧭 **拓展**：选一个开源项目检查其许可证与 AI 使用条款。
- [Faster Monte Carlo with Rust's Algebraic Floats](https://manualmeida.dev/articles/faster-monte-carlo-rust-algebraic/) — *Hacker News*
  - 📌 **内容**：介绍用 Rust 的代数浮点与优化技巧加速蒙特卡洛计算。
  - 💡 **学习**：学习 Rust 数值计算性能优化与类型设计。
  - 🧭 **拓展**：用相同算法在 Rust/C++ 中做基准对比。
- [Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) — *Hacker News*
  - 📌 **内容**：介绍 Mistral 新发布的 Nano/Flash 模型，面向更轻量或更快推理的场景。
  - 💡 **学习**：关注小模型/快速模型在延迟、成本和效果间的取舍。
  - 🧭 **拓展**：用本地推理框架跑通并和现有模型做任务评测。
- [NoModem – LTE on a $5 ESP32-S3: no modem chip, no SIM card](https://github.com/jonathanmuller/NoModem) — *Hacker News*
  - 📌 **内容**：展示在低成本 ESP32-S3 上实现 LTE 通信且不依赖传统 modem/SIM 的硬件项目。
  - 💡 **学习**：学习嵌入式通信、射频/协议栈限制与低成本硬件实验。
  - 🧭 **拓展**：查阅项目原理图复现并测试覆盖与功耗。
- [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — *Hacker News*
  - 📌 **内容**：Gemini Helium 指向 Google Gemini 相关的新模型或产品能力。
  - 💡 **学习**：关注多模态模型在应用集成和推理效率上的更新。
  - 🧭 **拓展**：查官方文档做 API 对比测试。
- [Magnolia, a free post-quantum CA operated in Europe](https://blog.magnolia-ca.eu/hello/) — *Hacker News*
  - 📌 **内容**：介绍在欧洲运营的免费后量子 CA，提供抗量子证书签发服务。
  - 💡 **学习**：了解后量子密码学与 TLS 证书体系迁移。
  - 🧭 **拓展**：用测试证书在本地服务验证兼容性。
- [Anthropic's Rattle Language](https://github.com/anthropics/rattle) — *Hacker News*
  - 📌 **内容**：介绍 Anthropic 的 Rattle Language，可能面向 AI/编程的新语言或工具。
  - 💡 **学习**：关注 AI 公司如何设计编程语言或 DSL 来支持模型开发。
  - 🧭 **拓展**：阅读语言规范并用小样例试用。

## 🌟 GitHub 热门开源项目

- [mvanhorn/last30days-skill（Agent Skills）](https://github.com/mvanhorn/last30days-skill) — *GitHub · Python · +13.0k/周 · 总 85.6k star*
  - 📌 **是什么**：一个以“技能”形式分发给 AI Agent 的社交媒体检索能力，能在 Reddit、X、YouTube、HN 等十余个平台按主题做跨源调研并汇总。本质是把多源搜索封装成可被编码代理直接调用的工具。
  - 💡 **学习点**：学它如何把外部 API 与网页抓取包装成 Agent 可调用的技能描述（输入、输出、失败处理），这是前端转 AI 时最直接的“工具设计”训练。
  - 🧭 **上手**：先读技能定义文件（SKILL.md 或 manifest）看它如何描述参数与返回结构，再跑一个单源查询示例，对比多源聚合后的输出格式。
- [JuliusBrussee/caveman（Agent Skills）](https://github.com/JuliusBrussee/caveman) — *GitHub · Go · +6.4k/周 · 总 127.5k star*
  - 📌 **是什么**：一个用 Go 编写的本地代理加技能，把发给编码代理的上下文与工具输出做压缩，让回答更短、token 更少，同时保留原始内容可还原。
  - 💡 **学习点**：理解代理场景下 token 成本的来源，以及“压缩但可回溯”的工程取舍，这对做 LLM 应用的成本优化很有参考价值。
  - 🧭 **上手**：先看代理转发与压缩映射的入口代码，再开代理跑一次同样的提问，对比压缩前后的请求体积与答案一致性。
- [coreyhaines31/marketingskills（Agent Skills）](https://github.com/coreyhaines31/marketingskills) — *GitHub · JavaScript · +6.0k/周 · 总 67.1k star*
  - 📌 **是什么**：面向 Claude Code 等编码代理的营销技能集合，覆盖转化率优化、文案、SEO 与分析等增长工作流。演示了如何把非技术领域的 SOP 写成代理可执行的技能。
  - 💡 **学习点**：学它的技能组织方式与提示词结构，可以把前端熟悉的业务流程拆成“可复用技能包”，这是转型后做垂直 Agent 的常见形态。
  - 🧭 **上手**：挑一个 SEO 或文案技能，读它的提示模板与示例输入输出，再照着写一个自己前端领域（如组件文档生成）的技能。
- [career-ops-hq/career-ops（LLM 应用）](https://github.com/career-ops-hq/career-ops) — *GitHub · JavaScript · +6.0k/周 · 总 89.4k star*
  - 📌 **是什么**：开源的 AI 求职代理，汇总大量公司岗位，按简历给岗位打分并生成适配 ATS 的求职材料。属于把 LLM 能力落到具体业务闭环的应用。
  - 💡 **学习点**：学它如何设计“打分提示 + 结构化输出 + 结果持久化”的链路，以及如何把用户资料注入到每次推理中。
  - 🧭 **上手**：先看岗位打分那一环的提示与 JSON 输出解析代码，再用自己的简历跑一次单岗位评分，观察分数理由是否可解释。
- [harry0703/MoneyPrinterTurbo（LLM 应用）](https://github.com/harry0703/MoneyPrinterTurbo) — *GitHub · Python · +5.5k/周 · 总 149.7k star*
  - 📌 **是什么**：输入主题或关键词即可自动生成竖屏短视频的流水线，串起文案生成、配音、字幕、素材与 FFmpeg 合成等环节，属于典型的 LLM 编排型应用。
  - 💡 **学习点**：学它如何把 LLM 只当作流程中的一个节点，其余交给确定性的媒体处理步骤，这种“LLM + 传统工程”的分工是转型最实用的范式。
  - 🧭 **上手**：先读任务编排入口，看各步骤如何串成流水线，再用最短的默认配置跑一次生成，重点看失败重试与中间产物目录。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue watch 双向同步死循环
- **技能点**：能识别「状态A→数组→状态B→状态A」这类双向同步链路的递归风险，并在每次写入前加值比较守卫，把无限更新收敛为幂等赋值。
- **坑点**：两个 watch 互相回写：折叠标志变化 → 写入新数组引用 → deep watch 触发 → 回写标志。即使最终值没变，新引用和回写仍会互相唤醒，直到报出 “Maximum recursive updates exceeded”。
- **解决方案**：在同步函数里先算出 next，与当前三项逐项比较，相等就直接 return；deep watch 回写标志时，也先判断当前值是否等于推导值，只有不同才赋值。
```text
function syncSizesFromFlags() {
  const next = [leftWidth(), 'auto', rightWidth()];
  if (next[0] === localPanelSizes.value[0] && next[2] === localPanelSizes.value[2]) return;
  localPanelSizes.value = next;
}
watch(localPanelSizes, ([l, , r]) => {
  const foldedL = l === 0;
  if (isFilePreviewFolded.value !== foldedL) isFilePreviewFolded.value = foldedL;
  const foldedR = r === 0;
  if (isAiCheckContentFolded.value !== foldedR) isAiCheckContentFolded.value = foldedR;
}, { deep: true });
```
- **拓展**：抽取通用的双向绑定辅助函数（带相等性比较），或改用 computed + 单向数据流避免双写。
- *来源：admin-workspace-new / 2026-08-11*

### 2. 事件冒泡与共享组件边界
- **技能点**：能从事件传播链定位“点A却触发B”的根因，并在“共享组件保持通用、业务组件就地修复”之间做正确取舍。
- **坑点**：卡片 footer 里复制按钮的 click 冒泡到外层容器的 @click（展开/收起），导致复制同时切换了展开态；一开始想在共享 copyText.vue 里加 stopPropagation，会污染所有调用方。
- **解决方案**：在业务侧 questionCard.vue 的 CopyText 上加 @click.stop；共享组件回退为无 event 参数、无 stopPropagation 的通用实现；用 copyText prop 单独控制复制内容，显示文本不受影响。
```text
<CopyText
  :text="`题目编号: ${data.questionId}`"
  :copyText="data.questionId"
  @click.stop
/>
```
- **拓展**：在共享组件文档中写明“阻止冒泡由调用方负责”，或提供可选 prop 而非默认改行为。
- *来源：admin-workspace-new / 2026-08-11*

### 3. 工具栏按钮常量与类型注册
- **技能点**：掌握用 as const 常量数组 + 联合类型对外暴露能力清单，让配置项自解释、可枚举、可校验，并把内置 handler 与外部 customButtons 解耦。
- **坑点**：业务组件不知道 :toolbar-order 能传哪些名字；公式、填空等按钮必须额外配 customButtons 才能用，配置分散且易漏。
- **解决方案**：导出 TOOLBAR_BUTTONS 常量与 ToolbarButtonName 类型，toolbarOrder 类型改为 ToolbarButtonName | string；内置 handler 无条件注册，业务侧统一用 B.xxx 常量声明工具栏。
```text
export const TOOLBAR_BUTTONS = ['undo', 'redo', 'divider', 'bold', 'formula'] as const;
export type ToolbarButtonName = (typeof TOOLBAR_BUTTONS)[number];
// type.ts
toolbarOrder?: (ToolbarButtonName | string)[];
// buildToolbarHandlers：无条件注册，不再依赖 customButtons
handlers.formula = () => insertFormula(this.quill);
```
- **拓展**：由常量自动生成文档表格与默认图标映射，新增按钮只改一处。
- *来源：admin-workspace-new / 2026-08-11*

### 4. 显隐交给 v-if 而非尺寸状态
- **技能点**：学会用「删多于加」的思路给复杂交互降维：显隐用条件渲染、尺寸用内部状态，砍掉持久化与双向同步后组件更稳。
- **坑点**：面板显隐靠 sizes 里的 \"hidden\" 字符串 + 折叠标志 + storageKey 三方联动，状态源过多，是前面 watch 死循环的温床。
- **解决方案**：删除 storageKey 传参、折叠标志 ref、同步函数与两个 watch，只保留 localPanelSizes 作为拖拽/折叠内部状态；右栏显隐改用 <template v-if=\"isAiReviewer\" #panel-2>。
```text
<template v-if="isAiReviewer" #panel-2> ... </template>
<!-- 移除 <ResizablePanels storageKey="PANEL_SIZES"> -->
```
- **拓展**：把“状态源唯一”写成组件评审清单：凡是一个显隐可由两个变量推导，就删掉一个。
- *来源：admin-workspace-new / 2026-08-11*

### 5. 编辑落盘与会话状态校验
- **技能点**：建立“声称已改 vs 磁盘实际内容”的核对习惯，交付前用 grep/读取源码验证改动确实写入磁盘，而不是只凭会话记忆。
- **坑点**：会话切换后磁盘仍为旧版，前期对 toolbarConfig.ts / detailComment.vue 的部分 edit 实际未写入磁盘，若不复查就会漏改且误以为已完成。
- **解决方案**：收口时重新读取目标文件、grep 关键符号确认无残留旧实现，必要时重新应用改动，再跑 lint 验证。
- **拓展**：把“改动后 grep 关键符号 + 读取确认”固化为交付自检步骤，配合同一文件的多次编辑逐条顺序执行。
- *来源：admin-workspace-new / 2026-08-11*

### 6. 合并主干别做镜像格式化分支
- **技能点**：掌握重构分支与主干合并的冲突控制策略：在主干基线上重做语义成果，而不是用全量格式化对齐两侧代码。
- **坑点**：把主干也 prettier 一遍再 merge（镜像分支法）反而放大冲突——合并 base 是未格式化版本，两侧格式化基于不同代码、行布局错位，还把“仅我方改”的文件变成双方都改。
- **解决方案**：直接 git merge <主干>，冲突处整体采纳主干版，再跑 npm run format 统一排版，最后按清单 grep 驱动地在主干基线上重做语义改动。
- **拓展**：把该流程写成合并 SOP，附冲突块数量对比数据，供后续大分支合并复用。
- *来源：admin-workspace-hr / 2026-10-14*

