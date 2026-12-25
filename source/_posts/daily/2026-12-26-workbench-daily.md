---
title: "工作台日报 · 2026-12-26"
date: 2026-12-26 07:01:26
categories: [工作日记]
tags: ["日报", "AI Agent", "AI基础设施", "AI安全", "MCP"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-12-26

## 🔥 行业热点

- [The Grug Brained Developer (2022)](https://grugbrain.dev/) — *Hacker News*
  - 📌 **内容**：一篇在开发者社区长期流传的软件工程随笔，用自嘲和夸张的语气讲简单、直接和可维护的工程原则，批评过度设计和过度抽象。
  - 💡 **学习**：可以借它反思自己项目里的抽象层次、复杂度控制和“够用就好”的工程取舍，是很好的代码评审与设计讨论素材。
  - 🧭 **拓展**：挑一个自己项目中过度设计的地方，按“最笨但清晰”的方案重写一版，对比可读性和维护成本。
- [Anthropic employee confirms Opus 5.6's paranoia about rules and guardrails](https://twitter.com/_sholtodouglas/status/2136543791209455758) — *Hacker News*
  - 📌 **内容**：围绕某模型对规则和安全护栏表现出过度保守行为的讨论，反映大模型在对齐与可用性之间的张力。
  - 💡 **学习**：可了解模型“过度对齐”现象：指令层级冲突、拒答、过度谨慎提示词的成因，以及在产品中如何调参与提示设计缓解。
  - 🧭 **拓展**：在自己的提示词或 Agent 流程中构造边界用例，记录拒答和误判的模式，形成一份护栏调优清单。
- [Astronauts conduct Christmas Eve spacewalk to repair ISS](https://www.washingtonpost.com/world/2026/12/24/astronauts-conduct-christmas-eve-spacewalk-repair-iss/) — *Hacker News*
- [Daedlock/hyperbox: Hyper fast email client. Linux, macOS and Windows](https://github.com/daedlock/hyperbox) — *Hacker News*
  - 📌 **内容**：一个主打高速度、跨 Linux/macOS/Windows 三平台的开源邮件客户端项目。
  - 💡 **学习**：可学习桌面端跨平台应用的性能优化思路，以及邮件协议（IMAP/SMTP）同步与索引的工程实现。
  - 🧭 **拓展**：拉下源码在本地构建，用大邮箱数据集测其同步与搜索延迟，对比现有客户端。
- [How Google builds a data center supply chain AI platform with ADK and MCP](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/) — *Hacker News*
  - 📌 **内容**：介绍如何用 Google 的 Agent 开发套件 ADK 与 MCP 协议搭建面向数据中心供应链的 AI 平台，属于企业级 Agent 集成案例。
  - 💡 **学习**：可了解 MCP 作为工具与数据接入标准在真实企业系统中的用法，以及多 Agent 编排与工具调用的架构模式。
  - 🧭 **拓展**：用 ADK 或同类框架加 MCP server 搭一个最小可用的内部数据查询 Agent，验证工具注册与调用链路。
- [Shellvetica](https://eieio.games/shellvetica/) — *Hacker News*
- [Getting Started with Open Models](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0) — *Hacker News*
  - 📌 **内容**：关于如何上手使用开源模型的入门向内容，覆盖选型、部署与调用等常见路径。
  - 💡 **学习**：可系统了解开源权重模型的本地推理与托管方案选择，以及微调、量化等实践入口。
  - 🧭 **拓展**：按文中路径用本地推理框架跑通一个开源模型，并做一次量化前后效果与性能对比。
- [Freenet 1.0](https://freenet.org/about/news/freenet-1-0/) — *Hacker News*
  - 📌 **内容**：去中心化、抗审查的分布式网络项目 Freenet 发布 1.0，标志着这一老牌 P2P 项目进入稳定版本阶段。
  - 💡 **学习**：可了解 P2P 网络的分布式存储、路由与匿名性设计，是分布式系统与隐私网络的典型案例。
  - 🧭 **拓展**：本地部署节点体验其内容发布与检索流程，观察 DHT 路由与数据复制行为。
- [Found a backdoor on my NixOS laptop](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) — *Hacker News*
  - 📌 **内容**：一位用户讲述在 NixOS 笔记本上发现后门的排查经历，涉及系统完整性与供应链信任问题。
  - 💡 **学习**：可学习 Linux 主机侧的入侵排查方法：进程与自启动项检查、包来源与哈希校验、日志审计。
  - 🧭 **拓展**：在自己的机器上做一次基线检查（对比包哈希、检查启动项与网络连接），形成可复用的排查清单。
- [Inference Cooperative](https://docs.inference.coop/) — *Hacker News*
  - 📌 **内容**：围绕“推理合作社”概念的项目或讨论，探索以协作、共享方式提供大模型推理算力的组织形态。
  - 💡 **学习**：可了解分布式推理与算力共享的调度、计费与信任机制，以及低成本推理基础设施的思路。
  - 🧭 **拓展**：用现有开源推理框架搭一个小型共享推理服务，测量吞吐、延迟与成本分摊。

## 🌟 GitHub 热门开源项目

- [NousResearch/hermes-agent（Agent 框架）](https://github.com/NousResearch/hermes-agent) — *GitHub · Python · +9.8k/周 · 总 276.2k star*
  - 📌 **是什么**：Nous Research 开源的个人化 AI agent 项目，主打随使用不断积累与成长的 agent 体验，可接入 Claude、Codex 等主流编码助手生态。
  - 💡 **学习点**：看一个 Python agent 如何组织工具调用、会话状态与多模型适配层，理解"agent 主循环"的工程骨架。
  - 🧭 **上手**：先按 README 跑通最小对话示例，再顺着入口脚本读一遍工具注册与模型适配的代码。
- [OpenMontageInc/OpenMontage（LLM 应用）](https://github.com/OpenMontageInc/OpenMontage) — *GitHub · Python · +7.4k/周 · 总 91.1k star*
  - 📌 **是什么**：把一句自然语言需求变成完整视频的开源生产系统，用 agent 串联脚本、动画、配音与剪辑等环节。
  - 💡 **学习点**：学如何把复杂的创作流程拆成多个可编排的 agent 步骤，再用 FFmpeg/Remotion 这类渲染工具收尾。
  - 🧭 **上手**：用 README 里的示例 prompt 跑一遍最短流程，重点看"脚本→素材→渲染"各阶段之间如何传递中间产物。
- [addyosmani/agent-skills（Agent Skills）](https://github.com/addyosmani/agent-skills) — *GitHub · JavaScript · +6.1k/周 · 总 126.8k star*
  - 📌 **是什么**：一份"生产级"的工程技能集，把代码评审、测试等实践写成 AI 编码 agent 可加载的技能文件。
  - 💡 **学习点**：学技能文件的写法：如何用结构化指令把工程规范教给 agent，这对有前端工程习惯的人是最短迁移路径。
  - 🧭 **上手**：挑一个与前端最相关的技能文件通读，再对照自己平时的 code review 清单改写出一版。
- [cheaper-inference/OmniRoute（Agent Skills）](https://github.com/cheaper-inference/OmniRoute) — *GitHub · TypeScript · +5.8k/周 · 总 96.4k star*
  - 📌 **是什么**：~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.
- [thedotmack/claude-mem（Agent Skills）](https://github.com/thedotmack/claude-mem) — *GitHub · TypeScript · +4.1k/周 · 总 124.1k star*
  - 📌 **是什么**：给各类编码 agent 加"跨会话记忆"的插件，把会话过程中的动作压缩成摘要，在未来会话中注入相关上下文。
  - 💡 **学习点**：学 AI 记忆的典型链路：采集→压缩→检索→注入，以及如何在上下文窗口里做取舍。
  - 🧭 **上手**：装上插件跑一次真实任务，然后去看它存储的记忆数据长什么样，理解压缩策略。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue 双向 watch 的递归守卫
- **技能点**：掌握了识别并阻断「状态 A → ref 数组 → 状态 B → 状态 A」双向同步环路的能力，并为每一处回写都加上值比较，避免无意义的更新
- **坑点**：折叠状态标志与面板尺寸数组通过两个 watch 互相回写；数组每次都被赋成新引用，deep watch 因此必然触发，即使标志的最终值没有变化也会互相唤醒，最终报出 Maximum recursive updates exceeded
- **解决方案**：在回写函数中先算出 next 并逐项比对，相同就直接 return；反向 watch 也先比较当前值与推导值，只有不同才赋值
```text
const next = [leftWidth, 'auto', rightWidth] as const
if (next[0] === sizes.value[0] && next[2] === sizes.value[2]) return
sizes.value = [...next]

watch(sizes, (s) => {
  const folded = s[0] === 0
  if (isLeftFolded.value !== folded) isLeftFolded.value = folded   // 只在不同才写
}, { deep: true })
```
- **拓展**：这类「两层状态镜像」可以提前收敛成单一数据源（只保留 sizes，折叠状态由它派生），改动时优先检查是否存在这种可删除的同步代码
- *来源：admin-workspace-new 2026-08-11*

### 2. 事件冒泡的修复归属
- **技能点**：学会区分「组件缺陷」与「调用点上下文不匹配」：共享组件的点击语义保持中性，由业务侧按自身 DOM 层级决定是否阻止冒泡
- **坑点**：footer 里的复制按钮没有阻止冒泡，点击后冒泡到外层卡片的 @click，误触发了题目的展开与收起；第一反应是去共享组件 copyText.vue 里加 stopPropagation，但那样会污染所有调用方
- **解决方案**：在业务组件中就地加 @click.stop，共享组件的 handleCopy 保持无 event 参数、不做阻止冒泡（已回退），仅通过 copyText prop 区分「展示文本」与「实际复制的值」
```text
<CopyText
  :text="`题目编号: ${data.questionId}`"
  :copyText="data.questionId"
  @click.stop
/>
```
- **拓展**：对于所有可点击的原子组件，都可以考虑约定 onCopy 或 disabled 之类的扩展点，而不是在内部吞掉事件
- *来源：admin-workspace-new 2026-08-11*

### 3. 共享组件的扩展边界
- **技能点**：掌握了以最小侵入方式增强通用组件的能力：用条件插槽透传定制 UI，用常量加上字面量联合类型收敛可选值，并让新参数为空时自动退化为原有行为
- **坑点**：业务方不知道 :toolbar-order 可以传哪些名字，公式、填空等按钮必须额外配 customButtons 才能用；折叠图标也只能改组件源码才能替换，定制成本被转嫁给了每个调用方
- **解决方案**：导出 TOOLBAR_BUTTONS 常量与 ToolbarButtonName 类型，并在内部 handler 中无条件注册内置按钮；折叠 UI 新增 #start-collapsible 插槽（用 $slots 检测后透传），官方图标则 display:none；storageKey 传空时 saveStorage 自动跳过，不影响旧调用
```text
export const TOOLBAR_BUTTONS = ['undo','redo','clean','formula','fillInInsert','image'] as const
export type ToolbarButtonName = typeof TOOLBAR_BUTTONS[number]

// 透传定制插槽，未传则不渲染
<template v-if="$slots['start-collapsible']" #start-collapsible="scope">
  <slot name="start-collapsible" v-bind="scope" />
</template>
```
- **拓展**：这类「能力下放、配置外置」的模式可以沉淀为团队的组件扩展约定：先提供插槽，再提供常量枚举，最后才允许新增 props
- *来源：admin-workspace-new 2026-08-11*

### 4. 编辑结果写入磁盘后的回读校验
- **技能点**：养成了「改完必须看到磁盘内容再确认」的习惯，能够识别会话切换、工具静默失败导致的内存与磁盘不一致
- **坑点**：会话前期对 toolbarConfig.ts 和 detailComment.vue 的部分 edit 实际没有写入磁盘，切换会话后磁盘上仍是旧版本，如果只凭「已修改成功」的印象继续往下做，就会出现改动丢失却毫无察觉的情况
- **解决方案**：任务收尾时逐个文件回读磁盘内容，或跑 lint 和编译验证，确认改动真实生效；发现丢失就重新应用
- **拓展**：可固化为交付前的一步「改动清单 ↔ 磁盘 diff 核对」，对多文件批量编辑尤其必要
- *来源：admin-workspace-new 2026-08-11*

### 5. 多副本代码版本差异
- **技能点**：掌握了跨 clone、跨分支协作时的取证方法：引用历史结论前，先确认目标副本里对应的文件与分支是否存在
- **坑点**：同一项目的多个 clone 停在不同分支或 commit，按目录路径假设副本存在就会误判为文件缺失；线上异常也可能是测试环境跑的是旧分支代码，排查时容易走错方向
- **解决方案**：先 git show master:<文件> 对比部署分支，用 grep 建立文件影响清单确认现状，再决定方案；对「主库专属」这类旧结论，只作参考、以当前实际代码为准
```text
git show master:src/service/file.ts
# 现场核实分支与文件是否存在，再决定是否沿用记忆中的排坑结论
```
- **拓展**：长期方案是把「副本 → 分支 → 关键文件」对照写进仓库索引，减少每次临时核实
- *来源：admin-workspace-hr 2026-09-24 / 2026-10-29*

### 6. 排坑经验的分层沉淀
- **技能点**：建立了「硬约束、场景索引、领域文档、当日日报」四层记忆结构，能区分稳定结论与过程流水账，做到结论复用而不膨胀
- **坑点**：把试错过程、已被覆盖的旧方案和稳定结论混写在一起，文档越写越长、检索成本上升，而且过时结论会被反复引用（如「主库专属」标注失效）
- **解决方案**：MEMORY.md 只保留每次必须遵守的硬约束和场景到文档的索引；每天随手写日报；任务结束时把稳定结论汇总进对应领域文档，并更新索引一行
- **拓展**：对失效结论要显式标注过时，并写明修正日期与出处，避免历史条目继续误导后续会话
- *来源：admin-workspace-new / admin-workspace-hr / admin-workspace-test MEMORY.md*

