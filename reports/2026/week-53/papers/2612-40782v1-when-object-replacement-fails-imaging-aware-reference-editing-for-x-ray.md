# When Object Replacement Fails: Imaging-Aware Reference Editing for X-ray Security Images

> 中文标题：When Object Replacement Fails: Imaging-Aware Reference Editing for X-ray Security Images

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Text-to-Image |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-24 |
| 作者 | Naixin Zhang, Dongliang Chang, Yuqi Yang, Yueying Gao, Zhanyu Ma |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.40782v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.40782v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Conventional reference-based image editing treats object insertion primarily as content replacement, an assumption that breaks down in X-ray imaging due to material-dependent superposition. Consequently, inserting a visually plausible object can distort existing background structures and produce implausible overlaps. We address this mismatch by reformulating X-ray security image synthesis as an imaging-aware reference editing problem, which requires determining both where to insert an object and how to preserve its interaction with existing contents. To this end, we propose XrayDoor, a unified framework that combines a Box Location Module (BLM) for context-aware object placement with category-specific geometric priors and a Physics-inspired Adaptive Fusion (PAF) module for attenuation-inspired diffusion guidance. Specifically, PAF leverages pixel-wise relative fusion priorities to adaptively integrate reference appearance and background structures, moving beyond conventional content replacement. We further introduce the X-ray Region-aware Consistency Score (XRCS) to jointly evaluate reference-object consistency and background preservation. Extensive experiments demonstrate that XrayDoor produces more plausible object-background overlaps, achieves stronger region-aware consistency and higher human preference than representative reference-based editors, and improves downstream prohibited-item detection.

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

Conventional reference-based image editing treats object insertion primarily as content replacement, an assumption that breaks down in X-ray imaging due to material-dependent superposition. Consequently, inserting a visually plausible object can distort existing background structures and produce implausible overlaps. We address this mismatch by reformulating X-ray security image synthesis as an imaging-aware reference editing problem, which requires determining both where to insert an object and how to preserve its interaction with existing contents. To this end, we propose XrayDoor, a unified framework that combines a Box Location Module (BLM) for context-aware object placement with category-specific geometric priors and a Physics-inspired Adaptive Fusion (PAF) module for attenuation-inspired diffusion guidance. Specifically, PAF leverages pixel-wise relative fusion priorities to adaptively integrate reference appearance and background structures, moving beyond conventional content replacement. We further introduce the X-ray Region-aware Consistency Score (XRCS) to jointly evaluate reference-object consistency and background preservation. Extensive experiments demonstrate that XrayDoor produces more plausible object-background overlaps, achieves stronger region-aware consistency and higher human preference than representative reference-based editors, and improves downstream prohibited-item detection.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 的关键特征。
