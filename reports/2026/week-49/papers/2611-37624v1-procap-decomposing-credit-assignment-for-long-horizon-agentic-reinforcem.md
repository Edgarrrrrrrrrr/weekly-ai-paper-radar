# ProCAP: Decomposing Credit Assignment for Long-Horizon Agentic Reinforcement Learning

> 中文标题：ProCAP: Decomposing Credit Assignment for Long-Horizon Agentic Reinforcement Learning

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 + Agentic AI 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Agentic AI / Text-to-Image + Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-11-27 |
| 作者 | Weihong Zhong, Xuan Luo, Mao Zheng, Mingyang Song, Xiaocheng Feng, Bing Qin |
| 原文入口 | [Abstract](http://arxiv.org/abs/2611.37624v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2611.37624v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Long-horizon language-model agents must coordinate dozens of local decisions toward a single delayed outcome. While the recent de facto method, Group Relative Policy Optimization (GRPO), avoids a learned critic, it broadcasts one episode-level advantage uniformly across every turn, obscuring which actions helped or harmed the trajectory. Existing turn-level process rewards offer finer supervision, yet reducing each turn to a single score or label blurs a fundamental distinction: an action can advance a subgoal while simultaneously violating core task requirements. To resolve this tension, we introduce ProCAP, a process reward framework that decomposes turn-level credit assignment into multidimensional behavioral assessment and principled, rule-based attribution. Drawing on multidimensional models of human work performance, ProCAP evaluates Compliance with task constraints, Adaptation to available information, and Progress beyond the current state as separate, non-exclusive dimensions. To operationalize these dimensions, ProCAP pairs a frozen LLM judge that assigns categorical turn-level labels from the task and preceding interaction with programmatic checks for execution errors and repeated failures. An explicit attribution layer aggregates these signals into bounded turn credits, directly capping credit whenever Compliance or execution fails, and combines them with GRPO's outcome advantages. Across AppWorld, ClawGym, and PinchBench at 4B and 9B scales, ProCAP yields consistent gains, outperforming GRPO by 4.1 and 9.9 points and the strongest process-reward baseline by 5.9 and 5.4 points in overall average score, respectively.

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

Long-horizon language-model agents must coordinate dozens of local decisions toward a single delayed outcome. While the recent de facto method, Group Relative Policy Optimization (GRPO), avoids a learned critic, it broadcasts one episode-level advantage uniformly across every turn, obscuring which actions helped or harmed the trajectory. Existing turn-level process rewards offer finer supervision, yet reducing each turn to a single score or label blurs a fundamental distinction: an action can advance a subgoal while simultaneously violating core task requirements. To resolve this tension, we introduce ProCAP, a process reward framework that decomposes turn-level credit assignment into multidimensional behavioral assessment and principled, rule-based attribution. Drawing on multidimensional models of human work performance, ProCAP evaluates Compliance with task constraints, Adaptation to available information, and Progress beyond the current state as separate, non-exclusive dimensions. To operationalize these dimensions, ProCAP pairs a frozen LLM judge that assigns categorical turn-level labels from the task and preceding interaction with programmatic checks for execution errors and repeated failures. An explicit attribution layer aggregates these signals into bounded turn credits, directly capping credit whenever Compliance or execution fails, and combines them with GRPO's outcome advantages. Across AppWorld, ClawGym, and PinchBench at 4B and 9B scales, ProCAP yields consistent gains, outperforming GRPO by 4.1 and 9.9 points and the strongest process-reward baseline by 5.9 and 5.4 points in overall average score, respectively.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 + Agentic AI 的关键特征。
