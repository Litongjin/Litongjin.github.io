---
title: "工作台日报 · 2026-12-29"
date: 2026-12-29 07:02:32
categories: [工作日记]
tags: ["日报", "AI安全", "开源", "供应链安全", "网络安全"]
author: Litongjin
disableNunjucks: true
---

# 工作台日报 · 2026-12-29

## 🔥 行业热点

- [Linux man-pages are no longer maintained due to lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) — *Hacker News*
  - 📌 **内容**：Linux 手册页项目因缺乏资金停止维护，反映出开源基础设施长期依赖少数志愿者、持续维护面临困难。
  - 💡 **学习**：理解文档与手册也是需要投入的“基础设施”，以及开源项目资金与维护者可持续性的关系。
  - 🧭 **拓展**：可以查看自己依赖的开源项目文档维护状况，尝试提交文档补丁或通过赞助、基金会渠道支持维护者。
- [Mistral AI discloses breach, asks users to rotate credentials](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/) — *Hacker News*
  - 📌 **内容**：一家 AI 厂商披露安全入侵事件并要求用户轮换凭证，提示 AI 服务同样面临账号与密钥泄露风险。
  - 💡 **学习**：可学习 API Key/Token 的轮换机制、最小权限授权与访问审计的设计思路。
  - 🧭 **拓展**：检查自己项目的 secrets 管理与轮换流程（如使用密钥管理服务并定期轮换）。
- [OWASP LLM v2.0 and NIST AI 600-1 vendor procurement kit and CLI](https://github.com/Aligned-Institute/owasp-llm-procurement-checklist) — *Hacker News*
  - 📌 **内容**：围绕 OWASP LLM Top 10 v2.0 与 NIST AI 600-1 提供供应商采购评估套件和命令行工具，把大模型应用安全风险转成可核查清单。
  - 💡 **学习**：可以学习如何用清单化、可自动化方式做 LLM 应用的威胁建模与供应商安全评估。
  - 🧭 **拓展**：把这类 CLI 接入 CI 或采购评审流程，对自己使用的模型服务做一次合规打分。
- [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) — *Hacker News*
  - 📌 **内容**：有关 AI 桌面客户端被植入后门的说法，凸显本地 AI 客户端在依赖链和更新渠道上的供应链风险。
  - 💡 **学习**：理解客户端软件的信任边界、更新签名校验与依赖审计的重要性。
  - 🧭 **拓展**：审查本机 AI 客户端所需权限与更新来源，并关注官方事件说明与验证方法。
- [JSON Huang: an algorithm for parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/) — *Hacker News*
  - 📌 **内容**：提出一种在 GPU 上并行解析 JSON 的算法，把通常由 CPU 承担的解析工作迁移到高并行硬件上。
  - 💡 **学习**：可学习 GPU 通用计算思路、SIMD/并行解析与数据管线加速的权衡。
  - 🧭 **拓展**：用真实 JSON 负载复现并与 simdjson 等 CPU 方案做基准对比。
- [Claymation with Three.js](https://github.com/fournarin/claymation) — *Hacker News*
  - 📌 **内容**：用 Three.js 在浏览器中实现黏土定格动画风格效果，展示 Web 3D 渲染的表现力。
  - 💡 **学习**：可学习 Three.js 的材质、光照与渲染管线，以及用着色器做风格化视觉。
  - 🧭 **拓展**：在 CodePen 上复刻一个小场景，调整材质与光照参数观察差异。
- [OpenSSH 10.7](https://www.openssh.org/releasenotes.html) — *Hacker News*
  - 📌 **内容**：OpenSSH 发布新版本，属于基础安全组件的常规迭代，可能涉及算法与安全相关变更。
  - 💡 **学习**：可养成跟踪关键安全组件 changelog、评估升级影响并安排灰度发布的习惯。
  - 🧭 **拓展**：在测试环境升级该版本，验证现有自动化与认证配置兼容性。
- [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check) — *Hacker News*
  - 📌 **内容**：提供自查手段以判断某客户端后门是否在本机执行过，属于安全事件的应急响应与取证话题。
  - 💡 **学习**：可学习基于 IoC（失陷指标）的本地扫描与主机取证思路。
  - 🧭 **拓展**：尝试写一个简易本地 IoC 自查脚本，扫描可疑进程、网络连接与文件痕迹。
- [Major breach of Ansible's official registry](https://lava.security/blog/ansible-galaxy-compromise) — *Hacker News*
  - 📌 **内容**：Ansible 官方角色仓库出现重大安全事件，再次说明包与角色仓库是供应链攻击的高价值目标。
  - 💡 **学习**：可学习依赖锁定、校验和与签名验证、私有镜像源等缓解手段。
  - 🧭 **拓展**：在 CI 中引入依赖签名或校验和验证（如 sigstore），并审计现有第三方角色来源。
- [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) — *Hacker News*
  - 📌 **内容**：讲述对 Starlink 用户终端进行硬件破解与逆向的探索，属于嵌入式设备安全研究。
  - 💡 **学习**：可了解固件提取、调试接口探测、硬件逆向的常见方法论与安全披露伦理。
  - 🧭 **拓展**：从公开的 IoT 逆向入门路径（UART/JTAG 探测、固件分析）动手练习小设备。

## 🌟 GitHub 热门开源项目

- [jeecgboot/JeecgBoot（开发工具）](https://github.com/jeecgboot/JeecgBoot) — *GitHub · Java · +257/周 · 总 48.9k star*
  - 📌 **是什么**：基于 Java 的开源 AI 低代码平台，把权限、多租户、工作流、报表大屏、知识库等企业通用能力做成开箱即用的底座，让 AI 只生成业务差异部分；内置对话、知识库、流程编排与 MCP 的 AI 应用平台。
  - 💡 **学习点**：看企业级系统如何把“AI 生成代码”嵌进既有低代码体系——模型输出如何落到表结构、菜单权限、流程定义这类结构化产物上，而不是自由文本。
  - 🧭 **上手**：先读 README 的功能矩阵与在线演示入口，再顺着“AI 建表→生成前后端→生成菜单”这条链路，找一个生成出来的模块看它的代码目录结构。
- [DietrichGebert/ponytail（Agent Skills）](https://github.com/DietrichGebert/ponytail) — *GitHub · JavaScript · +21.1k/周 · 总 221.2k star*
  - 📌 **是什么**：一个给编码 agent 安装的“性格技能”，用 YAGNI 思路让 AI 先质疑需求、尽量少写代码，像最懒的资深工程师一样思考。
  - 💡 **学习点**：提示层面的约束（用更少代码解决问题）如何直接影响 agent 的行为质量，是 prompt engineering 的极简范例。
  - 🧭 **上手**：读它的规则/技能定义文件，把条目和你平时给 agent 的指令逐条对比，挑 2–3 条加进自己的项目规则里实跑一次。
- [affaan-m/ECC（Agent Skills）](https://github.com/affaan-m/ECC) — *GitHub · JavaScript · +19.2k/周 · 总 331.0k star*
  - 📌 **是什么**：面向 Claude Code、Codex、Cursor 等编码 agent 的 harness 性能优化系统，把技能、直觉式规则、记忆、安全与调研优先的开发流程打包成可复用配置。
  - 💡 **学习点**：一个真实 agent 工作流如何被拆成 skills、memory、security 等可组合层，理解“上下文工程”在工程上具体长什么样。
  - 🧭 **上手**：先看仓库里 skills 与 rules 的目录划分，再挑一个 skill 装进自己的 Claude Code 或 Cursor 配置，跑一个真实小任务验证效果。
- [obra/superpowers（Agent Skills）](https://github.com/obra/superpowers) — *GitHub · Shell · +16.8k/周 · 总 345.0k star*
  - 📌 **是什么**：一套 agentic 技能框架与软件开发方法论，用技能、子 agent 和头脑风暴流程，把 AI 编码约束进可验证的软件开发生命周期。
  - 💡 **学习点**：如何把“让 agent 写代码”拆成需求澄清、计划、子任务执行、复核等阶段，对从写页面转向设计 agent 流程的人很有参考价值。
  - 🧭 **上手**：从 README 的方法论总览读起，再跑一遍它演示的最小技能示例，重点看子 agent 是如何被派发和汇总结果的。
- [pbakaus/impeccable（Agent Skills）](https://github.com/pbakaus/impeccable) — *GitHub · Rust · +14.1k/周 · 总 132.2k star*
  - 📌 **是什么**：给编码 agent 的一套“设计词汇表”，用 polish、critique、audit 这类指令让 agent 按明确标准产出和评审界面，减少 AI 生成的同质化设计。
  - 💡 **学习点**：把模糊的“做得好看点”翻译成可执行的设计评审指令——这正是前端出身的人转向 AI 应用时最有优势的地方。
  - 🧭 **上手**：拿自己已有的一個页面，用它的 critique/audit 指令让 agent 审一遍，对比它给出的问题清单和你自己的判断。

## 🚀 技能提升点（工作总结汇总）

### 1. Vue watch 双向同步死循环
- **技能点**：能定位并拆解「状态A→数组→状态B→状态A」的双向 watch 环路，用值比较守卫打断递归，避免 Maximum recursive updates
- **坑点**：两个 watch 互相回写：折叠标志变化生成新数组引用，deep watch 又回写标志；即使值没变也照写，导致无限递归
- **解决方案**：两个 watch 都加值比较守卫：算出的 next 与当前数组逐项相等就直接 return 不赋值；回写标志前先比对当前值 !== 推导值
```text
const next = [left, 'auto', right]
if (next[0] === cur[0] && next[1] === cur[1] && next[2] === cur[2]) return
localPanelSizes.value = next
// watch(localPanelSizes)：if (flag.value === derived) return
```
- **拓展**：可沉淀为「响应式双向同步三原则」：单一数据源、写前比较、避免新引用无意义覆盖
- *来源：admin-workspace-new | 2026-08-11*

### 2. 事件冒泡分层修复
- **技能点**：能判断 bug 该修在业务组件还是共享组件，坚持「共享组件保持通用、业务语义留在调用方」的分层原则
- **坑点**：footer 内复制按钮的点击冒泡到卡片外层 @click，误触发解析展开/收起；若在共享组件里统一 stopPropagation，会污染所有调用方
- **解决方案**：在业务组件调用处加 @click.stop，共享 copyText.vue 回退为无 event 参数、无 stopPropagation 的通用实现
```text
<CopyText :text="`题目编号: ${data.questionId}`" :copyText="data.questionId" @click.stop />
```
- **拓展**：共享组件可提供可选的 stopPropagation 开关，但默认关闭，由调用方显式开启
- *来源：admin-workspace-new | 2026-08-11*

### 3. 组件按钮常量+类型导出
- **技能点**：掌握「配置即文档」的组件 API 收敛手法：导出常量数组与联合类型，让业务方靠类型提示即可选用能力
- **坑点**：业务组件不知道 :toolbar-order 可传哪些值；公式/填空等内置按钮还需额外配 customButtons 才能生效，靠隐式约定
- **解决方案**：新增 TOOLBAR_BUTTONS 常量 + ToolbarButtonName 类型，补全默认按钮映射，内置 handler 改为无条件注册不再依赖 customButtons
```text
export const TOOLBAR_BUTTONS = [...] as const
export type ToolbarButtonName = typeof TOOLBAR_BUTTONS[number]
// type.ts
toolbarOrder?: ToolbarButtonName | string
```
- **拓展**：该常量可继续驱动文档表格与单测，保证按钮清单单一来源
- *来源：admin-workspace-new | 2026-08-11*

### 4. 减法式精简与显隐语义
- **技能点**：能按「只保留最小可用能力」反推删除面：去掉持久化/双向同步/冗余标志，并用语义化条件替代魔法字符串控制显隐
- **坑点**：历史实现把尺寸记忆、折叠标志、双向同步、sizes 里写 "hidden" 字符串混在一起，状态来源多、易互相唤醒，还留下大量残留引用
- **解决方案**：只留拖拽+折叠+最小宽；右栏显隐改用 <template v-if="isAiReviewer">；删除 storageKey、折叠 ref、syncSizesFromFlags 及其调用，并 grep 确认已删符号无残留
```text
<template v-if="isAiReviewer" #panel-2>
  ...
</template>
```
- **拓展**：组件通用能力（storageKey）保留在组件层，调用方零传参即自动跳过持久化，属良性默认
- *来源：admin-workspace-new | 2026-08-11*

### 5. 编辑落盘校验
- **技能点**：养成了「改完必须回读磁盘/重新核对」的校验习惯，能识别会话切换导致编辑丢失的工具层风险
- **坑点**：会话前期对 toolbarConfig.ts / detailComment.vue 的部分 edit 实际未落盘，会话切换后磁盘仍是旧版，导致改动看起来生效实则丢失
- **解决方案**：收尾时重新核对文件内容并把缺失改动重新正确应用，再跑 lint 验证
- **拓展**：可在关键改动后立即 grep 关键字确认落地，把「落盘校验」写进交付前自查清单
- *来源：admin-workspace-new | 2026-08-11*

### 6. 合并主干别用格式化镜像
- **技能点**：掌握重构分支合并主干的正确顺序：先 merge → 冲突整体采纳主干 → 统一 format → grep 驱动重做语义成果
- **坑点**：把主干也全量 prettier 后再 merge（镜像分支法）反而放大冲突：117 文件/414 冲突块 vs 直接 merge 的 51/118，且把「仅我方改」的文件变成「双方都改」
- **解决方案**：放弃镜像分支，直接 git merge 主干，冲突处整体采纳主干版，再 npm run format 统一排版，最后按清单在主干基线上重做语义改动
```text
git merge origin/master
# 冲突处整体采纳主干版 → npm run format → 按清单 grep 重做语义成果
```
- **拓展**：可为同类重构分支写合并 checklist，把该结论固化进团队流程
- *来源：admin-workspace-hr-talent | 2026-10-14*

### 7. 验证口径与存量基线
- **技能点**：能区分「本次新增错误」与「预存错误」，用轻量校验（tsc --noEmit / lint 定向检查）替代昂贵的全量 build
- **坑点**：每次跑 npm run build 浪费 13–35s；且存量 any/未使用变量等历史告警混在一起，容易误判为本次引入
- **解决方案**：默认只跑 npx tsc --noEmit 或对改动文件跑 lint，并在日报里明确记录「ERROR 均为预存，与本次无关」
```text
npx tsc --noEmit
npx eslint src/xxx.vue
```
- **拓展**：可维护一份存量告警基线快照，做增量比对，逐步清零后再升级规则级别
- *来源：admin-workspace-hr-talent | MEMORY.md*

