# Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections

> 中文标题：Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Agentic AI / Text-to-Video + Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-24 |
| 作者 | Jiho Choi, Vijay Kumar BG, Sparsh Garg, Hyunjung Shim, Manmohan Chandraker, Abhishek Aich |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.41273v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.41273v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. We study budgeted agentic verification, where an agent adaptively selects experiments to answer behavioral questions and accumulates experience across sessions. Although failure rates vary across conditions, discrepancies between prior estimates and observations may recur across related maneuvers. Building on this insight, we introduce TestDrive, a self-evolving verification agent that utilizes observed driving outcomes to learn action-level corrections to priors elicited by a language model. Rather than transferring failure rates directly, TestDrive applies these corrections to each condition's own prior. Within each session, the agent selects informative experiments and integrates their outcomes with prior estimates to answer behavioral questions. Across sessions, it updates and reuses learned corrections to improve predictions for previously untested conditions. We further introduce two verification QA benchmarks, B2D-VerQA-192 and CVC-VerQA-50, covering driving failures and traffic-rule-related outcomes, with policy-specific reference answers derived from independent closed-loop simulations. In single-session verification with 144 simulation requests, TestDrive outperforms the strongest baseline by 2.6 to 6.2 percentage points across both benchmarks and two driving VLA policies, SimLingo and ORION. In continual verification, learned corrections improve initial accuracy on new conditions by 9.2 percentage points for SimLingo and 16.8 for ORION compared with a variant without correction memory.

## 技术要点

- 建议先把这篇放回整个方向脉络里看，而不是孤立地看一篇论文。
- 如果你在做路线判断，比起单个指标，更要看它重新定义了什么任务边界。
- 真正的价值通常体现在是否改变了后续研究的默认范式。

## 应用价值

- 适合作为近期方向判断和技术情报输入。
- 适合帮助你发现哪些问题开始被研究社区反复强调。

## 风险与局限

- 当前分析基于论文摘要或配置中的方向摘记，不等价于完整精读。
- 真正的工程价值仍然需要结合实验设计、复现难度和系统成本来判断。

## 推荐谁读

- 需要做方向判断的研究负责人
- 在做生成式产品或 Agent 产品路线规划的人
- 需要追踪交叉方向机会的多模态团队

## 建议继续追问的问题

- 和同方向过去 4 到 8 周的工作做横向比较。
- 重点看实验设置、任务定义和是否真的解决了生产可用性问题。

## 摘要 / 内容摘记

Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. We study budgeted agentic verification, where an agent adaptively selects experiments to answer behavioral questions and accumulates experience across sessions. Although failure rates vary across conditions, discrepancies between prior estimates and observations may recur across related maneuvers. Building on this insight, we introduce TestDrive, a self-evolving verification agent that utilizes observed driving outcomes to learn action-level corrections to priors elicited by a language model. Rather than transferring failure rates directly, TestDrive applies these corrections to each condition's own prior. Within each session, the agent selects informative experiments and integrates their outcomes with prior estimates to answer behavioral questions. Across sessions, it updates and reuses learned corrections to improve predictions for previously untested conditions. We further introduce two verification QA benchmarks, B2D-VerQA-192 and CVC-VerQA-50, covering driving failures and traffic-rule-related outcomes, with policy-specific reference answers derived from independent closed-loop simulations. In single-session verification with 144 simulation requests, TestDrive outperforms the strongest baseline by 2.6 to 6.2 percentage points across both benchmarks and two driving VLA policies, SimLingo and ORION. In continual verification, learned corrections improve initial accuracy on new conditions by 9.2 percentage points for SimLingo and 16.8 for ORION compared with a variant without correction memory.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。
