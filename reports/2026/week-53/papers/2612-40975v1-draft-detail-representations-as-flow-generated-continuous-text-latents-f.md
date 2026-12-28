# DRAFT: Detail Representations as Flow-generated continuous Text-latents for Image Generation

> 中文标题：DRAFT: Detail Representations as Flow-generated continuous Text-latents for Image Generation

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Text-to-Image |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-24 |
| 作者 | Bingyin Mei, Alexander Ye, Aziel Huang, Kaiqi Liu, Haoqin Hong, Yuzhuo Chen |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.40975v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.40975v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Prompt expansion for text-to-image generation typically decodes text first and re-encodes it for the image generator. We present DRAFT (Detail Representations As Flow-generated continuous Text-latents), which generates a detailed description $D$ directly in the continuous space of a frozen text encoder and feeds it alongside the prompt $P$ into a pixel-space image flow within one shared model, reading $D$ out as text only when needed. A single backbone with 956M trainable parameters performs continuous description generation, parallel text read-out, and pixel-space image synthesis without an external generative language model or a VAE. We train DRAFT for 400k steps on over 23M curated prompt-detail-image triples; to improve image synthesis with few-step sampled descriptions, we branch DRAFT-R for the final 50k steps by conditioning part of its image training on descriptions sampled online by the model. With 100 text steps, DRAFT scores 81.87 on DPG-Bench and 64.46 on GenEval; with eight text steps, DRAFT-R reaches 84.57 and 69.02 and cuts end-to-end latency by 32% on a single A800. At the default sampling budgets, the continuous description and its re-encoded text read-out produce closely matched prompt-following scores, allowing users to inspect and edit the description in text to steer visual details before synthesis. For DRAFT-R, more text steps can improve word retention without improving GenEval. The code and annotations for all eight source datasets are publicly available via https://github.com/wolfvoid/DRAFT.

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

Prompt expansion for text-to-image generation typically decodes text first and re-encodes it for the image generator. We present DRAFT (Detail Representations As Flow-generated continuous Text-latents), which generates a detailed description $D$ directly in the continuous space of a frozen text encoder and feeds it alongside the prompt $P$ into a pixel-space image flow within one shared model, reading $D$ out as text only when needed. A single backbone with 956M trainable parameters performs continuous description generation, parallel text read-out, and pixel-space image synthesis without an external generative language model or a VAE. We train DRAFT for 400k steps on over 23M curated prompt-detail-image triples; to improve image synthesis with few-step sampled descriptions, we branch DRAFT-R for the final 50k steps by conditioning part of its image training on descriptions sampled online by the model. With 100 text steps, DRAFT scores 81.87 on DPG-Bench and 64.46 on GenEval; with eight text steps, DRAFT-R reaches 84.57 and 69.02 and cuts end-to-end latency by 32% on a single A800. At the default sampling budgets, the continuous description and its re-encoded text read-out produce closely matched prompt-following scores, allowing users to inspect and edit the description in text to steer visual details before synthesis. For DRAFT-R, more text steps can improve word retention without improving GenEval. The code and annotations for all eight source datasets are publicly available via https://github.com/wolfvoid/DRAFT.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 的关键特征。
