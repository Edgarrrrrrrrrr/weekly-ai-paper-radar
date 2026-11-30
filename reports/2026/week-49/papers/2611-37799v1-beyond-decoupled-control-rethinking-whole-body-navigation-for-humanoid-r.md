# Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots

> 中文标题：Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Text-to-Video + Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-11-27 |
| 作者 | Haihong Hao, Hui Zhu, Tingda Zhuang, Wenwen Luo, Chen Liang, Lei Chen |
| 原文入口 | [Abstract](http://arxiv.org/abs/2611.37799v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2611.37799v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Realizing this potential requires rethinking the conventional separation between navigation and manipulation. In this work, we revisit whole-body humanoid navigation and present HumiAct, a unified framework that couples a high-level reasoning planner with a shared vision-language-action policy and whole-body controller for coordinated planning, locomotion, and manipulation. We establish a training and evaluation ecosystem spanning heterogeneous datasets and physics-based simulation with paired-route protocols. Paired runs on the same routes reveal a vision dependence dilemma. Camera feedback helps the humanoid stay on course, yet changing image appearance alone degrades performance due to reliance on scene-specific cues. We introduce latent action guidance to distill action-conditioned motion priors from cross-embodiment navigation and manipulation trajectories into the shared policy, reducing appearance sensitivity without inference overhead. Built on GR00T, HumiAct's single shared policy outperforms fine-tuned baselines and separately trained specialists on direct navigation, planner-guided navigation, manipulation, and tasks that combine navigation with physical interaction. We further validate the system on a real humanoid across navigation and interaction tasks. Together, HumiAct and its data-to-robot ecosystem advance humanoid navigation toward unified whole-body intelligence.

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

Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Realizing this potential requires rethinking the conventional separation between navigation and manipulation. In this work, we revisit whole-body humanoid navigation and present HumiAct, a unified framework that couples a high-level reasoning planner with a shared vision-language-action policy and whole-body controller for coordinated planning, locomotion, and manipulation. We establish a training and evaluation ecosystem spanning heterogeneous datasets and physics-based simulation with paired-route protocols. Paired runs on the same routes reveal a vision dependence dilemma. Camera feedback helps the humanoid stay on course, yet changing image appearance alone degrades performance due to reliance on scene-specific cues. We introduce latent action guidance to distill action-conditioned motion priors from cross-embodiment navigation and manipulation trajectories into the shared policy, reducing appearance sensitivity without inference overhead. Built on GR00T, HumiAct's single shared policy outperforms fine-tuned baselines and separately trained specialists on direct navigation, planner-guided navigation, manipulation, and tasks that combine navigation with physical interaction. We further validate the system on a real humanoid across navigation and interaction tasks. Together, HumiAct and its data-to-robot ecosystem advance humanoid navigation toward unified whole-body intelligence.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。
