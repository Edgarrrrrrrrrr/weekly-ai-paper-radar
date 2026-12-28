# Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers

> 中文标题：Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 Agentic AI 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-24 |
| 作者 | Hossein Sholehrasa, Xuan Xu, Shahzad Raza, Doina Caragea, Muhammad Talha Shaukat, Faiz Anwer |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.41316v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.41316v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

The FDA Adverse Event Reporting System (FAERS) supports large-scale post-marketing safety surveillance, but conventional disproportionality methods produce thousands of drug-event associations requiring further investigation. We present a scalable framework that combines deterministic signal detection, multidimensional evidence profiling, and agentic investigation with external scientific evidence. We processed approximately 20.7 million FAERS reports using a Parquet-DuckDB architecture. Stage 1 detects candidate associations using the reporting odds ratio (ROR), proportional reporting ratio (PRR), and empirical Bayes geometric mean (EBGM). Stage 2 evaluates six dimensions: temporal reporting, therapeutic-class consistency, disease context, comedications, patient severity, and FDA labeling. Stage 3 uses two coordinated large language model agents to integrate these findings and assess evidence from PubMed and ClinicalTrials.gov, with deterministic validation and targeted self-correction. Across myeloma, leukemia, and lymphoma, the framework investigated 5,223 candidate signals; 5,220 (99.9%) completed investigation and passed automated validation. External evidence supported 41.3-43.5% of core drug-event associations, and 42.4-46.2% of signals had at least one supported contextual component. External support was negligibly correlated with disproportionality strength. Cross-model comparison showed greater consistency in core association assessments than in individual evidence components. These results demonstrate the feasibility of scalable, reproducible, evidence-grounded agentic investigation that complements statistical signal detection. Code: https://github.com/hosseinsholehrasa/FAERS-Agentic-Investigation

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

The FDA Adverse Event Reporting System (FAERS) supports large-scale post-marketing safety surveillance, but conventional disproportionality methods produce thousands of drug-event associations requiring further investigation. We present a scalable framework that combines deterministic signal detection, multidimensional evidence profiling, and agentic investigation with external scientific evidence. We processed approximately 20.7 million FAERS reports using a Parquet-DuckDB architecture. Stage 1 detects candidate associations using the reporting odds ratio (ROR), proportional reporting ratio (PRR), and empirical Bayes geometric mean (EBGM). Stage 2 evaluates six dimensions: temporal reporting, therapeutic-class consistency, disease context, comedications, patient severity, and FDA labeling. Stage 3 uses two coordinated large language model agents to integrate these findings and assess evidence from PubMed and ClinicalTrials.gov, with deterministic validation and targeted self-correction. Across myeloma, leukemia, and lymphoma, the framework investigated 5,223 candidate signals; 5,220 (99.9%) completed investigation and passed automated validation. External evidence supported 41.3-43.5% of core drug-event associations, and 42.4-46.2% of signals had at least one supported contextual component. External support was negligibly correlated with disproportionality strength. Cross-model comparison showed greater consistency in core association assessments than in individual evidence components. These results demonstrate the feasibility of scalable, reproducible, evidence-grounded agentic investigation that complements statistical signal detection. Code: https://github.com/hosseinsholehrasa/FAERS-Agentic-Investigation

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 Agentic AI 的关键特征。
