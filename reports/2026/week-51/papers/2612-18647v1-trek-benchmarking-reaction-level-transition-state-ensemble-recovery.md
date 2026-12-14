# TREK: Benchmarking Reaction-Level Transition-State Ensemble Recovery

> 中文标题：TREK: Benchmarking Reaction-Level Transition-State Ensemble Recovery

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 Agentic AI 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-11 |
| 作者 | Yaotian Yang, Jiangjie Qiu, Zhiyao Luo, Honghao Chen, Han Tang, Zhiyi Xia |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.18647v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.18647v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Accurate transition-state generation for a known reactant-product pair does not establish recovery of the alternatives associated with a reaction. Measuring this broader capability requires a benchmark whose unit is the reaction and whose output is a set. We introduce TREK (Transition-state Recovery for Ensemble Kinetics), a benchmark for budgeted TS-ensemble recovery from complete retained reactant and product conformer sets. Constructed from 10,073 Transition1x reactions via GOAT-inspired endpoint exploration, same-level GFN2-xTB source control, and 0.10 Å re-clustering, TREK organizes 1,666 reactions and 19,812 candidate endpoint pairs around 5,793 reference targets: 1,666 original source TSs plus 4,127 newly discovered geometry families. Two controlled tasks distinguish known-pair single-proposal generation from reaction-level recovery with target-blind pair selection and a shared budget. Pair-aware one-to-one matching measures reference recovery, while stagewise decomposition attributes gaps to selection, capacity, and geometry/diversity. Across five generators, leading models achieve 82.8-88.7% known-pair hit rates on source-test reactions at 0.50 Å, alongside 52.5-61.0% complete-set recovery. Selection and geometry/diversity dominate over slot capacity, and candidate deduplication separates single-shot precision from effective exploration. Even the five-model union leaves 352 reactions incompletely recovered despite hitting every reaction at least once. Frozen ORCA/B97-3c and bidirectional IRC audits over 287 reference candidates and 83 stratified model guesses further distinguish structural matching from full-chain physical refinement. The TREK dataset is publicly available at https://huggingface.co/datasets/yaotianvector/Trek.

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

Accurate transition-state generation for a known reactant-product pair does not establish recovery of the alternatives associated with a reaction. Measuring this broader capability requires a benchmark whose unit is the reaction and whose output is a set. We introduce TREK (Transition-state Recovery for Ensemble Kinetics), a benchmark for budgeted TS-ensemble recovery from complete retained reactant and product conformer sets. Constructed from 10,073 Transition1x reactions via GOAT-inspired endpoint exploration, same-level GFN2-xTB source control, and 0.10 Å re-clustering, TREK organizes 1,666 reactions and 19,812 candidate endpoint pairs around 5,793 reference targets: 1,666 original source TSs plus 4,127 newly discovered geometry families. Two controlled tasks distinguish known-pair single-proposal generation from reaction-level recovery with target-blind pair selection and a shared budget. Pair-aware one-to-one matching measures reference recovery, while stagewise decomposition attributes gaps to selection, capacity, and geometry/diversity. Across five generators, leading models achieve 82.8-88.7% known-pair hit rates on source-test reactions at 0.50 Å, alongside 52.5-61.0% complete-set recovery. Selection and geometry/diversity dominate over slot capacity, and candidate deduplication separates single-shot precision from effective exploration. Even the five-model union leaves 352 reactions incompletely recovered despite hitting every reaction at least once. Frozen ORCA/B97-3c and bidirectional IRC audits over 287 reference candidates and 83 stratified model guesses further distinguish structural matching from full-chain physical refinement. The TREK dataset is publicly available at https://huggingface.co/datasets/yaotianvector/Trek.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 Agentic AI 的关键特征。
