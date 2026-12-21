# Benchmarking and Developing Optimized Agentic AI Workflows for Enterprise Customer Service in Dual-Control Environments

> 中文标题：Benchmarking and Developing Optimized Agentic AI Workflows for Enterprise Customer Service in Dual-Control Environments

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Agentic AI / Text-to-Video + Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-18 |
| 作者 | Ahmad Rizki, Fadhlan Nazhif Azizy, Ayu Purwarianti, Muhammad Fadhil Amri, Ganjar Widiatmansyah, Evan Purnama |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.30753v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.30753v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

In online Customer Service Automation, the evaluation of Large Language Models (LLMs)-based Agentic AI systems remains a critical challenge due to the lack of interactive environments that capture real-world stateful constraints. This paper presents an interactive evaluation platform built upon the $τ^2$-Bench Dual-Control Environment framework. We construct 87 unique multi-turn evaluation scenarios by masking sensitive data from historical customer service logs of PT Qiscus Tekno Indonesia and extracting recurring interaction patterns through an automated generation pipeline. Under this platform, we conduct a comprehensive comparative analysis of four state-of-the-art agentic workflows implemented with the LangGraph framework: ReAct, Reflexion, Plan-Execute-Verify (PEV), and Tree of Thoughts (ToT). Based on empirical insights regarding the trade-offs of these baselines, we propose AURA (Adaptive Unified Routing Agent), a hybrid workflow that leverages a model-based route classifier to dynamically route queries. Simple queries are handled by a lightweight ReAct route, policy constraints are audited by a Reflexion route with a dedicated quality judge, and transactional sequences are executed by a modified PEV route using batch tool calls. Our experimental results across 174 simulations demonstrate that AURA outperforms all baselines, achieving a 73.0% Pass^1 rate and 69.0% Pass^2 rate while maintaining a highly cost-effective average operational cost of USD 0.0160 per task, achieving an optimal balance between performance and operational efficiency. We also provide a detailed qualitative failure analysis of edge cases, revealing critical insights into context retention and recovery behavior.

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

In online Customer Service Automation, the evaluation of Large Language Models (LLMs)-based Agentic AI systems remains a critical challenge due to the lack of interactive environments that capture real-world stateful constraints. This paper presents an interactive evaluation platform built upon the $τ^2$-Bench Dual-Control Environment framework. We construct 87 unique multi-turn evaluation scenarios by masking sensitive data from historical customer service logs of PT Qiscus Tekno Indonesia and extracting recurring interaction patterns through an automated generation pipeline. Under this platform, we conduct a comprehensive comparative analysis of four state-of-the-art agentic workflows implemented with the LangGraph framework: ReAct, Reflexion, Plan-Execute-Verify (PEV), and Tree of Thoughts (ToT). Based on empirical insights regarding the trade-offs of these baselines, we propose AURA (Adaptive Unified Routing Agent), a hybrid workflow that leverages a model-based route classifier to dynamically route queries. Simple queries are handled by a lightweight ReAct route, policy constraints are audited by a Reflexion route with a dedicated quality judge, and transactional sequences are executed by a modified PEV route using batch tool calls. Our experimental results across 174 simulations demonstrate that AURA outperforms all baselines, achieving a 73.0% Pass^1 rate and 69.0% Pass^2 rate while maintaining a highly cost-effective average operational cost of USD 0.0160 per task, achieving an optimal balance between performance and operational efficiency. We also provide a detailed qualitative failure analysis of edge cases, revealing critical insights into context retention and recovery behavior.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。
