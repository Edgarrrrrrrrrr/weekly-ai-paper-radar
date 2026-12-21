# DARTCache: Dual-Stage Temporal Reuse Planning for Efficient Inversion-Based Editing

> 中文标题：DARTCache: Dual-Stage Temporal Reuse Planning for Efficient Inversion-Based Editing

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 + Agentic AI 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Text-to-Image / Text-to-Image + Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-18 |
| 作者 | Yiming Liu, Ben Wan, Jinbao Xue, Hui Chen, Guiguang Ding |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.31063v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.31063v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Inversion-based image editing requires repeated model evaluations during both inversion and denoising, making inference computationally expensive. Training-free caching can reduce this cost, but applying caching policies independently to the two stages leaves a shared-budget planning problem unresolved: where to refresh predictions within each stage and how to allocate computation between stages. We propose \textbf{DARTCache}, a training-free framework that jointly plans these two decisions using a single trajectory-based surrogate objective. We introduce \emph{Temporal Variation Exposure} (TVE), which quantifies cumulative prediction variation between refresh locations. A quadratic TVE objective promotes exposure-balanced refresh placement and guides stage-wise budget allocation. \textbf{DARTCache} estimates temporal variation profiles from full-computation trajectories on a small calibration set and constructs fixed refresh schedules without candidate-level replay or online schedule search. On RF-Inversion and OT-RF, \textbf{DARTCache} achieves end-to-end speedups of 2.80$\times$ and 2.67$\times$, with full-image LPIPS of 0.107 and 0.137 relative to the full-inference outputs, yielding favorable efficiency--fidelity trade-offs against evaluated acceleration baselines. Further experiments on U-Net-based MasaCtrl and EDICT support the applicability of the planning framework beyond FLUX-based editing pipelines. Code is available at https://github.com/yiming-l21/DARTCache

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

Inversion-based image editing requires repeated model evaluations during both inversion and denoising, making inference computationally expensive. Training-free caching can reduce this cost, but applying caching policies independently to the two stages leaves a shared-budget planning problem unresolved: where to refresh predictions within each stage and how to allocate computation between stages. We propose \textbf{DARTCache}, a training-free framework that jointly plans these two decisions using a single trajectory-based surrogate objective. We introduce \emph{Temporal Variation Exposure} (TVE), which quantifies cumulative prediction variation between refresh locations. A quadratic TVE objective promotes exposure-balanced refresh placement and guides stage-wise budget allocation. \textbf{DARTCache} estimates temporal variation profiles from full-computation trajectories on a small calibration set and constructs fixed refresh schedules without candidate-level replay or online schedule search. On RF-Inversion and OT-RF, \textbf{DARTCache} achieves end-to-end speedups of 2.80$\times$ and 2.67$\times$, with full-image LPIPS of 0.107 and 0.137 relative to the full-inference outputs, yielding favorable efficiency--fidelity trade-offs against evaluated acceleration baselines. Further experiments on U-Net-based MasaCtrl and EDICT support the applicability of the planning framework beyond FLUX-based editing pipelines. Code is available at https://github.com/yiming-l21/DARTCache

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 + Agentic AI 的关键特征。
