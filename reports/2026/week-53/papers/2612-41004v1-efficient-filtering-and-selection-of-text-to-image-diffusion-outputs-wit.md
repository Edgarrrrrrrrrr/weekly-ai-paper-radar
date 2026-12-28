# Efficient Filtering and Selection of Text-to-Image Diffusion Outputs with Conformal Guarantees

> 中文标题：Efficient Filtering and Selection of Text-to-Image Diffusion Outputs with Conformal Guarantees

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Text-to-Image |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-24 |
| 作者 | Yahav Cohen, Tom Tirer |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.41004v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.41004v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Text-to-image (T2I) diffusion and flow models spend substantial computation completing generations that may subsequently be rejected based on their quality. Early quality prediction can reduce this waste, but prediction accuracy alone provides no statistical guarantees on the quality of the retained outputs. In this paper, we propose an approach for efficient filtering and seed selection with statistical guarantees. We learn to predict a final-image quality metric from an early estimate of the clean image, using a single predictor per generative model and evaluation metric that can be reused across different tasks and user-specified reliability levels. Specifically, we develop two complementary calibration procedures: (i) a learn-then-test approach for filtering generations across prompts with 'bad-among-kept' rate control, and (ii) a conformal risk control approach for selecting seeds per prompt with guaranteed coverage of a top-scoring seed. We evaluate our approach on four different T2I models and three different quality metrics. For filtering, our approach substantially reduces the time required to obtain a large set of top-quartile images compared to conventional post-generation evaluation. For seed selection, our simple metric-prediction approach outperforms dedicated early-selection methods, while conformal calibration additionally provides statistical guarantees. Our results demonstrate that early quality prediction combined with statistical calibration enables reliable, flexible, and computationally efficient T2I generation.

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

Text-to-image (T2I) diffusion and flow models spend substantial computation completing generations that may subsequently be rejected based on their quality. Early quality prediction can reduce this waste, but prediction accuracy alone provides no statistical guarantees on the quality of the retained outputs. In this paper, we propose an approach for efficient filtering and seed selection with statistical guarantees. We learn to predict a final-image quality metric from an early estimate of the clean image, using a single predictor per generative model and evaluation metric that can be reused across different tasks and user-specified reliability levels. Specifically, we develop two complementary calibration procedures: (i) a learn-then-test approach for filtering generations across prompts with 'bad-among-kept' rate control, and (ii) a conformal risk control approach for selecting seeds per prompt with guaranteed coverage of a top-scoring seed. We evaluate our approach on four different T2I models and three different quality metrics. For filtering, our approach substantially reduces the time required to obtain a large set of top-quartile images compared to conventional post-generation evaluation. For seed selection, our simple metric-prediction approach outperforms dedicated early-selection methods, while conformal calibration additionally provides statistical guarantees. Our results demonstrate that early quality prediction combined with statistical calibration enables reliable, flexible, and computationally efficient T2I generation.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 的关键特征。
