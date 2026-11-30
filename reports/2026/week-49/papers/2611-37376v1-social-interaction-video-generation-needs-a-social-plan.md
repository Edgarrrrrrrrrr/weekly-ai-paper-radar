# Social Interaction Video Generation Needs a Social Plan

> 中文标题：Social Interaction Video Generation Needs a Social Plan

> 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。

| 字段 | 内容 |
| --- | --- |
| 方向 | Text-to-Video / Text-to-Video + Agentic AI |
| 类型 | 本期关注 |
| 来源 | arXiv |
| 发布时间 | 2026-11-27 |
| 作者 | Hamza Tahboub, Hanhui Wang, Huaizu Jiang |
| 原文入口 | [Abstract](http://arxiv.org/abs/2611.37376v1) |
| PDF | [Download PDF](https://arxiv.org/pdf/2611.37376v1) |

## 为什么值得看

这是当前阶段值得跟踪的新工作，适合拿来观察研究重心是否正在发生迁移。

## 核心方法 / 关键贡献

We address text-driven social interaction video generation, where a caption names only the action and social norms decide the rest, such as who responds and when, where each person looks, and how each person feels. Although video generation has advanced significantly in the past few years, existing models still often get these interactions wrong, adding or dropping people, leaving actions unanswered, and performing actions out of order. We present InterVideo, which represents social behavior as a social plan of every person's 3D motion, gaze, and emotion. A vision-language model (VLM) trained on motion capture and in-the-wild videos generates the plan's motion and gaze from the caption, a learned critic chooses among its samples, and a larger VLM infers emotion. A video diffusion model then generates the video from the plan, following each person's pose, gaze, and emotion. On 400 held-out two-person captions, InterVideo depicts the interactions more faithfully than the video model it is built on (VQA accuracy .709 vs. .644) at comparable visual quality, with the largest gains in the people's actions, interactions, and gaze.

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

We address text-driven social interaction video generation, where a caption names only the action and social norms decide the rest, such as who responds and when, where each person looks, and how each person feels. Although video generation has advanced significantly in the past few years, existing models still often get these interactions wrong, adding or dropping people, leaving actions unanswered, and performing actions out of order. We present InterVideo, which represents social behavior as a social plan of every person's 3D motion, gaze, and emotion. A vision-language model (VLM) trained on motion capture and in-the-wild videos generates the plan's motion and gaze from the caption, a learned critic chooses among its samples, and a larger VLM infers emotion. A video diffusion model then generates the video from the plan, following each person's pose, gaze, and emotion. On 400 held-out two-person captions, InterVideo depicts the interactions more faithfully than the video model it is built on (VQA accuracy .709 vs. .644) at comparable visual quality, with the largest gains in the people's actions, interactions, and gaze.

## 一句话结论

这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。
