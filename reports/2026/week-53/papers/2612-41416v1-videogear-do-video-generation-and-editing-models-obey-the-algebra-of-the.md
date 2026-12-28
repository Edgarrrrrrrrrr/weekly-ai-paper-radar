# VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?

> 中文标题：VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Text-to-Video / Text-to-Video + Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-12-24 |
| 作者 | Tafheem Ul Islam Malik, Iram Naseer, Tajamul Ashraf, Janibul Bashir |
| 原文入口 | [Abstract](http://arxiv.org/abs/2612.41416v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2612.41416v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

Video generation and editing models now take text, reference images, and source videos as input, yet benchmarks still judge each output in isolation. Many instructions instead define a relation: a no-op should change nothing, a repeated edit should add nothing, an undo should restore the start, and edits to different objects should commute. We introduce VideoGEAR, which tests six algebraic laws (Identity, Idempotence, Inverse, Commutativity, Non-commutativity, and Last-write-wins) across six task families, from text-to-video generation to temporal action editing. Its 1,080 human-curated items fill every task-law cell equally, and 360 pair two calls that differ only in operation order. A two-stage judge answers neutral per-video questions, and code applies the law; we validate it on controls with known verdicts and against blinded human ratings, where it outperforms a direct-question baseline (Cohen's $κ=0.65$ vs. 0.29). Across 10 open models and 27 model-task pairs, no model follows these instructions reliably: human raters pass 10.8% of a weighted sample, and no law beyond Identity exceeds 6.4%. Visual quality is high (0.713) while operation accuracy is low (0.252), and about 94% of rated two-step paths fail first at the start or first step, before the law is tested. Editors often show the target state from the first frame without making the change. By the judge, the closed Gemini Omni 1.2 Flash does better but still fails most items, passing 44% of a 72-item subset (95% CI: 33-56%). Code and data are released at https://gaash-lab.github.io/VideoGEAR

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

Video generation and editing models now take text, reference images, and source videos as input, yet benchmarks still judge each output in isolation. Many instructions instead define a relation: a no-op should change nothing, a repeated edit should add nothing, an undo should restore the start, and edits to different objects should commute. We introduce VideoGEAR, which tests six algebraic laws (Identity, Idempotence, Inverse, Commutativity, Non-commutativity, and Last-write-wins) across six task families, from text-to-video generation to temporal action editing. Its 1,080 human-curated items fill every task-law cell equally, and 360 pair two calls that differ only in operation order. A two-stage judge answers neutral per-video questions, and code applies the law; we validate it on controls with known verdicts and against blinded human ratings, where it outperforms a direct-question baseline (Cohen's $κ=0.65$ vs. 0.29). Across 10 open models and 27 model-task pairs, no model follows these instructions reliably: human raters pass 10.8% of a weighted sample, and no law beyond Identity exceeds 6.4%. Visual quality is high (0.713) while operation accuracy is low (0.252), and about 94% of rated two-step paths fail first at the start or first step, before the law is tested. Editors often show the target state from the first frame without making the change. By the judge, the closed Gemini Omni 1.2 Flash does better but still fails most items, passing 44% of a 72-item subset (95% CI: 33-56%). Code and data are released at https://gaash-lab.github.io/VideoGEAR

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 的关键特征。
