# Weekly Paper Radar | 2026 第 53 周

> 2026 年当前阶段，更值得跟踪的是 Agent 与视觉生成交叉方向的系统化演进。

## 本期总览

这份周报不再只看最近几天的新论文，而是把每个方向的长期基石、近期值得关注的新工作、以及研究趋势放在一起看，帮助你做路线判断。

## 总体趋势

- Agentic AI 持续从单轮推理走向工具调用、规划和恢复能力。
- 纯文生图和纯文生视频方向仍然值得看最新会议论文，因为方法迭代往往先在 CVPR / ICLR 等 venue 集中出现。
- 文生图 + Agent 方向更像在构建可编排的视觉工作流，而不只是单次生成。
- 文生视频 + Agent 方向越来越接近世界模型、交互环境和长期控制。

## 继续关注

- 当前跟踪方向：Agentic AI / 文生图 / 文生视频 / 文生图 + Agentic AI / 文生视频 + Agentic AI
- 关注是否出现真正可执行的多工具生成代理工作流。
- 关注视频世界模型是否开始稳定支撑长时序 Agent 训练与评估。

## Agentic AI

这个方向的核心已经从“会不会推理”转向“能不能在真实任务中规划、调用工具并稳定完成任务”。 本期可以重点留意：Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers；Manicraft: Agentic Manipulation of Articulated Objects。

### 长期重要论文

| 排名 | 论文 | 为什么值得长期看 | 原文 | 精读 |
| --- | --- | --- | --- | --- |
| 1 | ReAct: Synergizing Reasoning and Acting in Language Models | 这是 Agentic AI 的长期基石论文之一，适合用来理解“思考 + 行动”范式的原点。 | [Abstract](https://arxiv.org/abs/2210.03629) / [PDF](https://arxiv.org/pdf/2210.03629) | [阅读精读](papers/2210-03629-react-synergizing-reasoning-and-acting-in-language-models.md) |
| 2 | Toolformer: Language Models Can Teach Themselves to Use Tools | 如果你关心 Agent 的工具使用能力，这篇是必须长期放在视野里的代表工作。 | [Abstract](https://arxiv.org/abs/2302.04761) / [PDF](https://arxiv.org/pdf/2302.04761) | [阅读精读](papers/2302-04761-toolformer-language-models-can-teach-themselves-to-use-tools.md) |

### 本期关注的新工作

| 排名 | 论文 | 来源 | 发布时间 | 为什么值得看 | 原文 | 精读 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 Agentic AI 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41316v1) / [PDF](https://arxiv.org/pdf/2612.41316v1) | [阅读精读](papers/2612-41316v1-scalable-deterministic-and-agentic-investigation-of-faers-pharmacovigila.md) |
| 2 | Manicraft: Agentic Manipulation of Articulated Objects | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 Agentic AI 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41040v1) / [PDF](https://arxiv.org/pdf/2612.41040v1) | [阅读精读](papers/2612-41040v1-manicraft-agentic-manipulation-of-articulated-objects.md) |
| 3 | GCL-MAD: Graph-Guided Conflict Localization for LLM Multi-Agent Debate | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 Agentic AI 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41017v1) / [PDF](https://arxiv.org/pdf/2612.41017v1) | [阅读精读](papers/2612-41017v1-gcl-mad-graph-guided-conflict-localization-for-llm-multi-agent-debate.md) |

### 趋势判断

- 更强调工具使用与规划，而不只是语言推理。 本期样本数：3。
- 研究目标逐步转向真实环境任务完成度。
- 鲁棒性、恢复能力和可验证性会越来越重要。

## 文生图

纯文生图方向更值得关注模型可控性、编辑能力、效率和数据配方，而最新方法往往会先在顶会和 arXiv 同步冒出来。 本期可以重点留意：DRAFT: Detail Representations as Flow-generated continuous Text-latents for Image Generation；Efficient Filtering and Selection of Text-to-Image Diffusion Outputs with Conformal Guarantees。

### 长期重要论文

| 排名 | 论文 | 为什么值得长期看 | 原文 | 精读 |
| --- | --- | --- | --- | --- |
| 1 | High-Resolution Image Synthesis with Latent Diffusion Models | 这篇几乎是现代文生图路线的基石论文，长期都值得反复回看。 | [Abstract](https://arxiv.org/abs/2112.10752) / [PDF](https://arxiv.org/pdf/2112.10752) | [阅读精读](papers/2112-10752-high-resolution-image-synthesis-with-latent-diffusion-models.md) |
| 2 | Adding Conditional Control to Text-to-Image Diffusion Models | 如果你关心文生图真正可用性，这篇比很多“更大模型”论文更值得长期看。 | [Abstract](https://arxiv.org/abs/2302.05543) / [PDF](https://arxiv.org/pdf/2302.05543) | [阅读精读](papers/2302-05543-adding-conditional-control-to-text-to-image-diffusion-models.md) |

### 本期关注的新工作

| 排名 | 论文 | 来源 | 发布时间 | 为什么值得看 | 原文 | 精读 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | DRAFT: Detail Representations as Flow-generated continuous Text-latents for Image Generation | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.40975v1) / [PDF](https://arxiv.org/pdf/2612.40975v1) | [阅读精读](papers/2612-40975v1-draft-detail-representations-as-flow-generated-continuous-text-latents-f.md) |
| 2 | Efficient Filtering and Selection of Text-to-Image Diffusion Outputs with Conformal Guarantees | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41004v1) / [PDF](https://arxiv.org/pdf/2612.41004v1) | [阅读精读](papers/2612-41004v1-efficient-filtering-and-selection-of-text-to-image-diffusion-outputs-wit.md) |
| 3 | When Object Replacement Fails: Imaging-Aware Reference Editing for X-ray Security Images | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.40782v1) / [PDF](https://arxiv.org/pdf/2612.40782v1) | [阅读精读](papers/2612-40782v1-when-object-replacement-fails-imaging-aware-reference-editing-for-x-ray.md) |

### 趋势判断

- 图像生成研究继续关注更强可控性和更低推理成本。 本期样本数：3。
- 高质量编辑、局部约束和一致性是更实用的方向。
- CVPR / ICLR 里的方法论文通常比单篇 demo 更值得长期看。

## 文生视频

纯文生视频方向更值得持续看长时序一致性、运动建模、可编辑性和训练效率，这类进展在最新会议论文里通常很集中。 本期可以重点留意：Plan Where You Can Predict: Continuous Visual Semantics for Video Generation；VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?。

### 长期重要论文

| 排名 | 论文 | 为什么值得长期看 | 原文 | 精读 |
| --- | --- | --- | --- | --- |
| 1 | Video Diffusion Models | 它非常适合用来理解后续绝大多数文生视频方法的共同技术祖先。 | [Abstract](https://arxiv.org/abs/2204.03458) / [PDF](https://arxiv.org/pdf/2204.03458) | [阅读精读](papers/2204-03458-video-diffusion-models.md) |
| 2 | Imagen Video: High Definition Video Generation with Diffusion Models | 如果你要看文生视频真正迈向高质量的一批代表论文，这篇不能缺。 | [Abstract](https://arxiv.org/abs/2210.02303) / [PDF](https://arxiv.org/pdf/2210.02303) | [阅读精读](papers/2210-02303-imagen-video-high-definition-video-generation-with-diffusion-models.md) |

### 本期关注的新工作

| 排名 | 论文 | 来源 | 发布时间 | 为什么值得看 | 原文 | 精读 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Plan Where You Can Predict: Continuous Visual Semantics for Video Generation | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41068v1) / [PDF](https://arxiv.org/pdf/2612.41068v1) | [阅读精读](papers/2612-41068v1-plan-where-you-can-predict-continuous-visual-semantics-for-video-generat.md) |
| 2 | VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions? | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41416v1) / [PDF](https://arxiv.org/pdf/2612.41416v1) | [阅读精读](papers/2612-41416v1-videogear-do-video-generation-and-editing-models-obey-the-algebra-of-the.md) |
| 3 | WorldGPT: Geometry-Grounded Video Synthesis with Revisit Consistency and Input Fidelity | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41293v1) / [PDF](https://arxiv.org/pdf/2612.41293v1) | [阅读精读](papers/2612-41293v1-worldgpt-geometry-grounded-video-synthesis-with-revisit-consistency-and.md) |

### 趋势判断

- 视频生成研究的核心仍是长时序一致性和运动质量。 本期样本数：3。
- 世界模型、压缩表示和效率优化越来越重要。
- 顶会论文更适合用来判断真正的技术方向，而不只是看产品效果。

## 文生图 + Agentic AI

这个方向更值得关注的是：大模型如何成为图像生成与编辑工具链的编排层，让生成流程可拆解、可修正、可多步执行。 本期可以重点留意：CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows。

### 长期重要论文

| 排名 | 论文 | 为什么值得长期看 | 原文 | 精读 |
| --- | --- | --- | --- | --- |
| 1 | Visual ChatGPT: Talking, Drawing and Editing with Visual Foundation Models | 这是图像生成 Agent 化的代表作之一，适合用来理解多工具视觉工作流如何被大模型调度。 | [Abstract](https://arxiv.org/abs/2303.04671) / [PDF](https://arxiv.org/pdf/2303.04671) | [阅读精读](papers/2303-04671-visual-chatgpt-talking-drawing-and-editing-with-visual-foundation-models.md) |
| 2 | MM-REACT: Prompting ChatGPT for Multimodal Reasoning and Action | 它是理解“视觉生成或视觉专家能力如何被 Agent 框架统一调度”的关键参考。 | [Abstract](https://arxiv.org/abs/2303.11381) / [PDF](https://arxiv.org/pdf/2303.11381) | [阅读精读](papers/2303-11381-mm-react-prompting-chatgpt-for-multimodal-reasoning-and-action.md) |

### 本期关注的新工作

| 排名 | 论文 | 来源 | 发布时间 | 为什么值得看 | 原文 | 精读 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生图 + Agentic AI 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41332v1) / [PDF](https://arxiv.org/pdf/2612.41332v1) | [阅读精读](papers/2612-41332v1-cadflow-evaluating-multimodal-agents-on-productivity-tasks-via-professio.md) |

### 趋势判断

- 图像生成逐步成为可被 Agent 拆解和调度的工作流。 本期样本数：1。
- 编辑、重绘、局部控制等能力会比单纯画质更重要。
- 多模型协作会比单模型单次输出更值得关注。

## 文生视频 + Agentic AI

这个方向正在从单纯的视频生成走向可交互环境、世界模型和长时序控制，为 Agent 提供训练与模拟空间。 本期可以重点留意：Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections；World2Code: Rethinking the Role of Video Diffusion in Code World Models。

### 长期重要论文

| 排名 | 论文 | 为什么值得长期看 | 原文 | 精读 |
| --- | --- | --- | --- | --- |
| 1 | World Models | 虽然它不是今天意义上的文生视频系统，但它是视频世界模型与 Agent 结合最重要的源头之一。 | [Abstract](https://arxiv.org/abs/1803.10122) / [PDF](https://arxiv.org/pdf/1803.10122) | [阅读精读](papers/1803-10122-world-models.md) |
| 2 | Genie: Generative Interactive Environments | 如果你关心视频生成如何进一步成为 Agent 的训练场和模拟器，这篇很值得长期追踪。 | [Abstract](https://arxiv.org/abs/2402.15391) / [PDF](https://arxiv.org/pdf/2402.15391) | [阅读精读](papers/2402-15391-genie-generative-interactive-environments.md) |

### 本期关注的新工作

| 排名 | 论文 | 来源 | 发布时间 | 为什么值得看 | 原文 | 精读 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41273v1) / [PDF](https://arxiv.org/pdf/2612.41273v1) | [阅读精读](papers/2612-41273v1-self-evolving-agentic-verification-of-driving-vlas-via-action-level-prio.md) |
| 2 | World2Code: Rethinking the Role of Video Diffusion in Code World Models | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41084v1) / [PDF](https://arxiv.org/pdf/2612.41084v1) | [阅读精读](papers/2612-41084v1-world2code-rethinking-the-role-of-video-diffusion-in-code-world-models.md) |
| 3 | ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents | arXiv | 2026-12-24 | 这是这个方向近期更值得跟踪的新工作之一，它同时命中了 文生视频 + Agentic AI 的关键特征。 | [Abstract](http://arxiv.org/abs/2612.41074v1) / [PDF](https://arxiv.org/pdf/2612.41074v1) | [阅读精读](papers/2612-41074v1-foreguard-task-grounded-predictive-multimodal-safety-for-embodied-agents.md) |

### 趋势判断

- 视频生成开始和世界模型、模拟环境概念靠近。 本期样本数：3。
- 长时序一致性和动作反馈是关键难点。
- 这一方向更适合关注“环境可用性”而不是单段视频好不好看。

## 说明

- 现在的周报结构按方向组织，不再只看最近一周发了什么。
- 每个方向都会同时保留长期重要论文、近期关注新工作和趋势判断。
- 权威论文 seed 清单可以直接在 `config/pipeline.json` 里维护。

