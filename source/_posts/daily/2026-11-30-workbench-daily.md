---
title: "工作台日报 · 2026-11-30"
date: 2026-11-30 07:02:49
categories: [工作日记]
tags: ["日报", "AI Agent", "AI合规", "PHP", "Rust"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-11-30

## 🔥 行业热点

- [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) — *Hacker News*
  - 📌 **内容**：讨论 Google Antigravity ACP 中自定义 agent 可能导致 token 配额消耗放大的问题，指向 Agent 调用链路的成本与配额管理。
  - 💡 **学习**：程序员可关注 Agent/工具调用中的 token 计费、配额隔离与调用压缩，避免多层封装导致成本失控。
  - 🧭 **拓展**：可在自己的 Agent 网关中加入按调用路径的 token 统计和成本告警。
- [If you want failover to work well, use it often](https://bencane.com/posts/2026-11-25-failover-often/) — *Hacker News*
  - 📌 **内容**：强调故障切换能力需要经常演练和真实使用，否则紧急时刻容易失效。
  - 💡 **学习**：工程师可学习通过定期故障演练、混沌工程和自动化切换验证提升系统韧性。
  - 🧭 **拓展**：可在 staging 环境安排定期 failover 演练并记录恢复时间。
- [Optimizing Rustc's next trait solver](https://donsz.nl/blog/optimizing-rustcs-next-trait-solver) — *Hacker News*
  - 📌 **内容**：关注 Rust 编译器下一代 trait 求解器的性能优化方向。
  - 💡 **学习**：可学习编译器内部数据结构、求解器性能分析以及 Rust trait 系统的实现约束。
  - 🧭 **拓展**：可阅读 rustc 相关 issue/PR，并用 benchmark 复现性能瓶颈。
- [So you want to build a mainstream formally verifiable language](https://danilafe.com/blog/verifiable_language/) — *Hacker News*
  - 📌 **内容**：讨论构建主流可用的形式化验证语言需要面对的语言设计、工具链和开发者体验问题。
  - 💡 **学习**：可学习形式化验证如何融入主流编程语言，以及证明系统在实际工程中的可用性取舍。
  - 🧭 **拓展**：可尝试 Lean/Coq/F* 等验证工具对小程序进行性质证明。
- [Study explains why radiation-triggered failures occur in electronics](https://news.ncsu.edu/2026/11/why-single-event-burnout-happens/) — *Hacker News*
  - 📌 **内容**：解释辐射导致电子设备失效的机理，属于硬件可靠性与芯片故障研究。
  - 💡 **学习**：程序员/硬件工程师可了解位翻转、单粒子效应等硬件故障模式，为高可靠系统设计提供参考。
  - 🧭 **拓展**：可延伸学习 ECC、冗余校验和容错计算在关键系统中的应用。
- [Have You Tried Using Your Agent?](https://blog.jim-nielsen.com/2026/have-you-tried-your-agent/) — *Hacker News*
  - 📌 **内容**：提醒开发者实际使用自己构建的 AI Agent，从真实交互中发现流程、权限和体验问题。
  - 💡 **学习**：可学习以“吃自己的狗粮”方式评估 Agent 的任务完成度、错误恢复和安全边界。
  - 🧭 **拓展**：可给团队建立 Agent 使用清单，记录失败案例并回归测试。
- [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) — *Hacker News*
  - 📌 **内容**：一个小型实时复刻旧金山机场的项目，可能涉及数据可视化、实时状态和前端展示。
  - 💡 **学习**：可学习如何把公开实时数据做成轻量可视化 Demo，以及地图/动画/轮询更新等实现方式。
  - 🧭 **拓展**：可尝试用公开 API 复刻自己感兴趣的实时场景。
- [Your family should have a shared two-factor authentication code](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/) — *Hacker News*
  - 📌 **内容**：建议家庭场景下使用共享的两步验证码，以便紧急情况下恢复账户。
  - 💡 **学习**：程序员可学习 2FA 备份码、账户恢复和密钥管理的安全实践。
  - 🧭 **拓展**：可评估密码管理器中的紧急访问与共享备份方案。
- [Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) — *Hacker News*
  - 📌 **内容**：报道指向 AI 训练数据版权争议中的盗版书籍获取与共享指控，反映大模型数据合规风险。
  - 💡 **学习**：开发者可关注训练语料来源、版权合规和数据审计，避免法律与声誉风险。
  - 🧭 **拓展**：可为自己的模型训练数据建立来源清单和许可证审查流程。
- [Elephant in the Server Room: >50% of WordPress Sites Run PHP That's EOL by Jan](https://adamgreenough.net/blog/wordpress-php-versions/) — *Hacker News*
  - 📌 **内容**：指出大量 WordPress 站点仍运行即将或已经停止支持的 PHP 版本，带来安全与维护风险。
  - 💡 **学习**：可学习 Web 平台升级策略、依赖兼容性测试和安全补丁管理。
  - 🧭 **拓展**：可对存量站点做 PHP 版本扫描并制定升级计划。

## 🌟 GitHub 热门开源项目

> 📈 本周候选 75 个仓库中「Agent 框架」占 25 个，是当前最活跃赛道；周增量破千的仓库：harry0703/MoneyPrinterTurbo、Panniantong/Agent-Reach、addyosmani/agent-skills。

- [harry0703/MoneyPrinterTurbo（LLM 应用）](https://github.com/harry0703/MoneyPrinterTurbo) — *GitHub · Python · +10.3k/周 · 总 146.6k star*
  - 📌 **是什么**：一个把主题或关键词转化为高清短视频的开源 AI 工作流，串联文案、配音、字幕与视频合成。
  - 💡 **学习点**：前端工程师可学习如何把 LLM 输出、媒体资源处理与自动化任务流组合成可交付的 AI 内容应用。
  - 🧭 **上手**：按 README 跑通一次关键词生成视频示例，并观察文案、素材、配音、字幕到合成的流水线衔接。
- [Panniantong/Agent-Reach（Agent Skills）](https://github.com/Panniantong/Agent-Reach) — *GitHub · Python · +9.6k/周 · 总 115.9k star*
  - 📌 **是什么**：为 AI Agent 提供读取与搜索多个平台公开内容能力的工具集，帮助 Agent 获取互联网信息。
  - 💡 **学习点**：学习如何把网页读取、平台搜索与结果清洗封装成 Agent 可调用的技能或工具接口。
  - 🧭 **上手**：用 CLI 对单个平台执行一次读取或搜索，再把返回结果接入一个最小 Agent 提示词流程。
- [addyosmani/agent-skills（Agent Skills）](https://github.com/addyosmani/agent-skills) — *GitHub · JavaScript · +9.6k/周 · 总 121.3k star*
  - 📌 **是什么**：面向 AI 编码代理的生产级工程技能集合，把编码、审查与工程实践沉淀为可复用技能。
  - 💡 **学习点**：学习如何将前端与工程经验抽象成 Agent 可执行的技能描述、约束与工作流程。
  - 🧭 **上手**：选一个与代码审查或组件生成相关的技能文件，按同样格式改写成你自己的前端开发技能。
- [cheaper-inference/OmniRoute（开发工具）](https://github.com/cheaper-inference/OmniRoute) — *GitHub · TypeScript · +8.6k/周 · 总 91.2k star*
  - 📌 **是什么**：一个统一模型访问网关，通过单一端点接入多家模型服务，方便编码助手与 AI 应用调用。
  - 💡 **学习点**：学习如何用路由与兼容层抽象多模型调用，让 Agent 应用更灵活地切换模型与供应商。
  - 🧭 **上手**：本地启动网关并配置一个模型源，然后用同一提示词测试不同模型路由下的返回差异。
- [NousResearch/hermes-agent（Agent 框架）](https://github.com/NousResearch/hermes-agent) — *GitHub · Python · +8.5k/周 · 总 267.0k star*
  - 📌 **是什么**：一个强调长期演进的 AI Agent 项目，围绕持续使用、能力扩展与个性化交互展开。
  - 💡 **学习点**：学习 Agent 如何维护状态、扩展能力并形成可持续迭代的运行闭环。
  - 🧭 **上手**：阅读入口配置并运行最小对话或任务示例，记录它如何加载上下文与能力。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue 双向 watch 防递归
- **技能点**：掌握在 Vue 中做状态双向同步时，通过值比较守卫和单一数据源避免无限更新。
- **坑点**：数组新引用触发 deep watch，回写标志又触发另一侧 watch，即使逻辑值未变也递归更新。
- **解决方案**：写状态前先逐项比较，相等则 return；回写派生标志前先判断当前值与推导值是否不同。
```text
const next = [left, 'auto', right]; if (next.every((v, i) => v === sizes.value[i])) return; sizes.value = next; if (folded.value !== nextFolded) folded.value = nextFolded;
```
- **拓展**：优先改成单向状态或移除不必要的持久化同步，降低状态环。
- *来源：admin-workspace-new / admin-workspace-test 2026-08-11*

### 2. 点击冒泡与共享组件边界
- **技能点**：能在复合交互中定位事件冒泡问题，并保持共享组件通用性。
- **坑点**：复制按钮点击冒泡到外层容器，误触发卡片展开/收起。
- **解决方案**：在业务调用处使用 @click.stop，而不是给共享组件内置 stopPropagation。
```text
<CopyText :copyText='data.questionId' @click.stop />
```
- **拓展**：对可复用组件采用显式事件契约，由业务层决定是否阻断冒泡。
- *来源：admin-workspace-new / admin-workspace-test 2026-08-11*

### 3. 工具栏按钮类型化注册
- **技能点**：巩固组件配置的可发现性设计：用常量和类型约束可选项。
- **坑点**：业务不知道 toolbar-order 可传什么，部分按钮还必须配 customButtons 才能用。
- **解决方案**：集中补全默认按钮映射并导出按钮常量与联合类型，使业务仅通过 toolbarOrder 选用。
```text
export const TOOLBAR_BUTTONS = { bold: 'bold', formula: 'formula' } as const; export type ToolbarButtonName = keyof typeof TOOLBAR_BUTTONS;
```
- **拓展**：可进一步生成文档或运行时校验，避免非法按钮名。
- *来源：admin-workspace-new 2026-08-11*

### 4. 请求实例与路径前缀
- **技能点**：掌握多请求实例下接口路径前缀的选型与校验习惯。
- **坑点**：不同 http 实例 baseURL 不同，漏写或多写 /hrm、/teach、/admin 前缀都会导致请求错误。
- **解决方案**：先看 service 使用的实例，再决定路径是否写全网关前缀，并把约定沉淀为硬约束。
```text
// baseURL /api -> '/hrm/xxx'; baseURL /hrm -> '/xxx'; teach -> '/teach/xxx'
```
- **拓展**：可用 service 层类型或环境检查固化前缀规则。
- *来源：admin-workspace / admin-workspace-hr MEMORY.md*

### 5. 多副本记忆联接校验
- **技能点**：提升多仓库副本下的知识共享、环境校验和结论复用能力。
- **坑点**：目录联接失效或副本代码分支不同，会把旧结论或不存在文件误当作当前环境事实。
- **解决方案**：重建目录联接并运行校验脚本；引用经验前先确认目标副本的文件与分支。
```text
rmdir link && mklink /J link target
```
- **拓展**：把副本差异和联接修复步骤沉淀为可执行体检清单。
- *来源：admin-workspace MEMORY.md 2026-10-30*

### 6. 合并主干避免格式化冲突
- **技能点**：掌握重构分支合并主干时控制格式化冲突的策略。
- **坑点**：先用镜像格式化分支合并主干会改变 base 并放大冲突，把单方改动变成双方改动。
- **解决方案**：直接合并主干，冲突处以主干基线为准，再统一格式化并按清单重做语义改动。
```text
git merge master && npm run format
```
- **拓展**：合并前先梳理语义改动清单，降低重放成本。
- *来源：admin-workspace-hr MEMORY.md 2026-10-14*

