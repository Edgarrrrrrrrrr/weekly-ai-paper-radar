# ReFactor: Reflection-Augmented Agentic Video Generation

> 中文标题：ReFactor: Reflection-Augmented Agentic Video Generation

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Agentic AI / Text-to-Video / Text-to-Video + Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-18 |
| 作者 | Hohei Chan, Mingxuan Zhu, Shiyuan Liu, Xin Wu, Jiexin Wang, Yi Cai |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.30972v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.30972v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Narrative video generation requires coordinating multiple tools and adapting subsequent operations to intermediate outputs. Existing approaches typically rely on fixed pipelines or one-shot plans, which often fail when generated outputs deviate from expectations and lack mechanisms for autonomous recovery. We propose ReFactor, a multi-turn agentic framework that formulates narrative video generation as a Markov decision process: At each step, the agent selects a tool call conditioned on the narrative prompt, execution history, and generated artifacts to maximize narrative completeness. Since video generation requires multiple sequential tool calls without informative feedback, the ability to reflection becomes crucial for agents to inspect generated artifacts, diagnose failures, and guide corrective actions. To enhance the agent's reflection ability, we construct 21K reflection-augmented trajectories grounded in actual tool executions and enriched with evaluator-accepted repair demonstrations for SFT. We further develop an agentic RL approach that introduces a reflection-anchored process reward to measure the relative quality improvements from intermediate repairs. This provides denser supervision for learning when and how to reflect across tasks of varying difficulties. On StoryEval, ReFactor achieves an 18.9\% relative improvement in narrative completion over the strongest baseline. Beyond this gain, RL makes the policy learn selective reflection, cutting reflection frequency on easy prompts from 0.32 to 0.13 while raising it on hard prompts from 0.46 to 0.61 relative to the SFT policy, with scorer-defined repair success improving in both groups.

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

Narrative video generation requires coordinating multiple tools and adapting subsequent operations to intermediate outputs. Existing approaches typically rely on fixed pipelines or one-shot plans, which often fail when generated outputs deviate from expectations and lack mechanisms for autonomous recovery. We propose ReFactor, a multi-turn agentic framework that formulates narrative video generation as a Markov decision process: At each step, the agent selects a tool call conditioned on the narrative prompt, execution history, and generated artifacts to maximize narrative completeness. Since video generation requires multiple sequential tool calls without informative feedback, the ability to reflection becomes crucial for agents to inspect generated artifacts, diagnose failures, and guide corrective actions. To enhance the agent's reflection ability, we construct 21K reflection-augmented trajectories grounded in actual tool executions and enriched with evaluator-accepted repair demonstrations for SFT. We further develop an agentic RL approach that introduces a reflection-anchored process reward to measure the relative quality improvements from intermediate repairs. This provides denser supervision for learning when and how to reflect across tasks of varying difficulties. On StoryEval, ReFactor achieves an 18.9\% relative improvement in narrative completion over the strongest baseline. Beyond this gain, RL makes the policy learn selective reflection, cutting reflection frequency on easy prompts from 0.32 to 0.13 while raising it on hard prompts from 0.46 to 0.61 relative to the SFT policy, with scorer-defined repair success improving in both groups.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。
