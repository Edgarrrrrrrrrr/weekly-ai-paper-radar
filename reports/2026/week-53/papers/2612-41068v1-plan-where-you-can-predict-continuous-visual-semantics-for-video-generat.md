# Plan Where You Can Predict: Continuous Visual Semantics for Video Generation

> 中文标题：Plan Where You Can Predict: Continuous Visual Semantics for Video Generation

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Text-to-Video |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-24 |
| 作者 | Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.41068v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.41068v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified. We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer. This direct interface avoids both quantization error and secondary MLLM re-encoding. Our key observation is that high-dimensional vision features provide strong oracle guidance, yet lose much of that benefit when predicted from text. We therefore learn a compact channel bottleneck to trade minimal oracle fidelity for much stronger predictability. Within this space, teacher forcing trains on reference histories, whereas inference relies on sampled predictions. Perturbing training histories narrows this gap, but fixed reference targets may conflict with valid choices in the altered history. We therefore introduce History-Adaptive Supervision (HAS), which shifts the next-group target by the preceding group's feature residual, preserving the local reference increment. We further introduce Temporal Semantic Alignment (TSA) to couple sampling noise across groups and inject temporal positions into cross-attention, and post-train the predictor with rewards on synthesized videos. With a 5B synthesizer, Prax reaches 82.83 Semantic Score and 27.93 Overall Consistency on VBench. It also extends naturally to instruction-guided video editing, achieving 3.26 on OpenVE-Bench and remaining competitive with several larger unified models.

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

Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified. We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer. This direct interface avoids both quantization error and secondary MLLM re-encoding. Our key observation is that high-dimensional vision features provide strong oracle guidance, yet lose much of that benefit when predicted from text. We therefore learn a compact channel bottleneck to trade minimal oracle fidelity for much stronger predictability. Within this space, teacher forcing trains on reference histories, whereas inference relies on sampled predictions. Perturbing training histories narrows this gap, but fixed reference targets may conflict with valid choices in the altered history. We therefore introduce History-Adaptive Supervision (HAS), which shifts the next-group target by the preceding group's feature residual, preserving the local reference increment. We further introduce Temporal Semantic Alignment (TSA) to couple sampling noise across groups and inject temporal positions into cross-attention, and post-train the predictor with rewards on synthesized videos. With a 5B synthesizer, Prax reaches 82.83 Semantic Score and 27.93 Overall Consistency on VBench. It also extends naturally to instruction-guided video editing, achieving 3.26 on OpenVE-Bench and remaining competitive with several larger unified models.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 的关键特征。
