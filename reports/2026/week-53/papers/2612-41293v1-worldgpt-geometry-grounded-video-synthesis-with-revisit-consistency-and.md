# WorldGPT: Geometry-Grounded Video Synthesis with Revisit Consistency and Input Fidelity

> 中文标题：WorldGPT: Geometry-Grounded Video Synthesis with Revisit Consistency and Input Fidelity

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Text-to-Video / Text-to-Video + Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-24 |
| 作者 | Man Jiang, Zhenshan Tan, Jialin Guan, Deyi Ji, Qi Zhu, Tianrun Chen |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.41293v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.41293v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Executable 3D worlds provide a controllable interface for video synthesis, with scene programs specifying geometry, motion, and camera trajectories. Translating these specifications into realistic videos requires preserving fine input structures and maintaining previously generated appearance across scene revisits. We present WorldGPT, a geometry-grounded video synthesis framework, together with a dataset suite for learning and evaluating both capabilities. The suite contains over 24K examples spanning text preservation, hand preservation, and appearance consistency. It combines rendered scenes with real hand videos, providing paired guidance and target videos, region annotations, aligned text-editing pairs, and paired trajectories through static and dynamic worlds. WorldGPT strengthens text and hand preservation through region-aware flow-matching supervision, emphasizing small but structurally important regions. For revisit consistency, geometry-addressed appearance memory uses known geometry and persistent surface correspondences to align historical appearance with target views. Validity filtering ensures reliable appearance reuse, without requiring geometry re-estimation from generated images. WorldGPT also supports local text and object editing through scene controls and appearance memory. Compared with the original Wan control model, WorldGPT improves hand keypoint PCK and text exact-match accuracy by 21.27 and 10.35 percentage points, respectively, and reduces cross-segment RGB mean absolute error by 64.9\% on static scenes and 62.0\% on dynamic scenes.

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

Executable 3D worlds provide a controllable interface for video synthesis, with scene programs specifying geometry, motion, and camera trajectories. Translating these specifications into realistic videos requires preserving fine input structures and maintaining previously generated appearance across scene revisits. We present WorldGPT, a geometry-grounded video synthesis framework, together with a dataset suite for learning and evaluating both capabilities. The suite contains over 24K examples spanning text preservation, hand preservation, and appearance consistency. It combines rendered scenes with real hand videos, providing paired guidance and target videos, region annotations, aligned text-editing pairs, and paired trajectories through static and dynamic worlds. WorldGPT strengthens text and hand preservation through region-aware flow-matching supervision, emphasizing small but structurally important regions. For revisit consistency, geometry-addressed appearance memory uses known geometry and persistent surface correspondences to align historical appearance with target views. Validity filtering ensures reliable appearance reuse, without requiring geometry re-estimation from generated images. WorldGPT also supports local text and object editing through scene controls and appearance memory. Compared with the original Wan control model, WorldGPT improves hand keypoint PCK and text exact-match accuracy by 21.27 and 10.35 percentage points, respectively, and reduces cross-segment RGB mean absolute error by 64.9\% on static scenes and 62.0\% on dynamic scenes.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 的关键特征。
