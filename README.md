# 📚 DailyFindings

> **每日 Agent 论文自动发现** · 由 [clawBot](https://github.com/Jacob-biu/clawBot) 驱动

自动从 [arxiv](https://arxiv.org/) 筛选来自**顶级 AI 机构**的最新 Agent 相关论文，  
每天北京时间 **08:00**（UTC 00:00）自动更新，包含结构化摘要概括与作者信息。

| 特性 | 说明 |
|------|------|
| 📡 数据来源 | arxiv API（cs.AI / cs.LG） |
| 🏛️ 机构筛选 | 70+ 顶级 AI 机构（MIT、Stanford、CMU、清华、OpenAI 等） |
| 🔍 关键词 | agent · multi-agent · LLM agent · agentic · autonomous agent |
| 📄 每日上限 | 最多 20 篇 |
| ⏰ 更新时间 | 每天 UTC 00:05（北京时间 08:05） |
| 📬 通知方式 | GitHub Issue @Jacob-biu |

---

## 📅 今日论文 — 2027-01-02　　[→ 查看完整报告](daily/2027-01-02.md)

> 共筛选出 **10** 篇论文 | 更新于 2027-01-02 02:26 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [Silent Influence: How Minimal Inter-Agent Context Shapes LLM…](http://arxiv.org/abs/2612.51184v1) | 语言模型正越来越多地被部署为与其它代理进行交互的代理，这增加了先前交互中的信息可能影响后续行为的可能性。我们研究了最少的代理间上下文是否足以产生此类影响。这些研究结果凸显了在可扩展监督中对模型评估器进… | TRI | Samarth Raina |
| 2 | [Evolving Physics Simulators via Next-Frame Prediction with A…](http://arxiv.org/abs/2612.51061v1) | 人类通过可解释的理论来建立物理世界的机械模型，并使用科学方法通过数据来改进这些模型。视频世界模型也会随着数据的增加而得到改进，但它们将知识存储在权重中，而不是可验证的符号定律中。网站： https:/… | TRI | Lunjun Zhang |
| 3 | [When Does Prediction Help Planning? A Survey of World Models…](http://arxiv.org/abs/2612.51004v1) | 语言智能体使用世界模型来预测行动的后果、制定计划和学习策略。预测保真度在多大程度上可靠地指导模型选择仍不清楚。结果表明，模型选择应考虑哪些预测误差会改变智能体的行为，以及这些变化如何影响下游性能。 | CAS、TRI | Tusher Bhomik |
| 4 | [Robust-RSI: Fault Repair in Autonomous Model Training for Re…](http://arxiv.org/abs/2612.50976v1) | 自主模型训练为递归自我改进（RSI）提供了一条有希望的途径。随着代理训练出更强大的模型，其背后的训练管道将成为后续轮次的基础，并将任何未被察觉的缺陷带入下一轮。因此，要评估在实现稳健的RSI方面取得的… | TRI | Zeyi Chen |
| 5 | [Physical RSI Gym: An Evaluation Framework for Physical Recur…](http://arxiv.org/abs/2612.50975v1) | 物理递归自我改进（RSI）领域的最新进展表明，机器人使用代理（RUA）具有通过物理交互实现自主改进的潜力。然而，系统性评估仍然存在挑战，因为现有方法通常依赖于各自的框架。这些发现凸显了物理 RSI 中… | CAS、Mila | Fan Yang |
| 6 | [When Agents Make Sensitive Access Necessary: Credit Assignme…](http://arxiv.org/abs/2612.50914v1) | 代理可以通过以错误的顺序执行授权操作，使访问敏感记录成为必要。对最终的读取行为进行处罚，可能会阻碍完成任务所必需的操作。在Ministral上，每种方法123次运行中的过早关闭次数从26次降至0次，但… | CAS、NTU | Jun Zhang |
| 7 | [To Wait or Not to Wait: When Timely Replies Matter for Inter…](http://arxiv.org/abs/2612.50894v1) | 随着LLM代理执行多步任务，人类监督的重点转向高层次意图和中途纠正，因此何时等待反馈成为一项关键决策。总是等待会增加延迟，而过早提交则有出错的风险；但过早提交只会延迟回复，而不会放弃回复。因此，时机审… | MIT | Qiang Ma |
| 8 | [GRC-DM: Geometry-Robust Conflict-Aware Decision-Making for U…](http://arxiv.org/abs/2612.50878v1) | 用于联网和自动驾驶车辆在无信号灯交叉路口导航的深度强化学习策略，通常难以迁移到未见过的几何形状。其中一个原因是，它们学会将状态映射到动作，而基于笛卡尔坐标系车辆位置的状态会随着交叉口布局的变化而变化。… | TRI | Ashraful Alam Khan |
| 9 | [Verifiable autonomous experimentation across virtual and phy…](http://arxiv.org/abs/2612.50691v1) | 科学智能体可以在模拟中设计实验，但其决策也必须对照物理仪器的测量结果进行测试。我们推出了Agent-Driven Lab (ADL)，这是一个为智能体提供模拟仪器和物理仪器通用接口的平台。这些结果表明… | MIT | Weiyi Lin |
| 10 | [What Benchmarks Measure and What They Miss: LLM Evaluation a…](http://arxiv.org/abs/2612.50644v1) | 随着大型语言模型（LLM）能力不断增强，并在实际应用中得到越来越广泛的使用，可靠的评估变得愈发重要。基准是用于比较模型在常识推理、知识、数学、总结、编程以及较新的推理任务方面的表现的主要方法。最后，我… | FAIR、MIT | Hadi Al Khansa |

### 论文详情

<details>
<summary><b>1. Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Samarth Raina、Vidhi Bhutani、Raj Milind Taware、Kartik Garg、Amit Dhanda 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-31T18:57:20Z |
| **关键词** | `RAG` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.51184v1](http://arxiv.org/abs/2612.51184v1) |

**📝 摘要概括：**

> 语言模型正越来越多地被部署为与其它代理进行交互的代理，这增加了先前交互中的信息可能影响后续行为的可能性。我们研究了最少的代理间上下文是否足以产生此类影响。这些研究结果凸显了在可扩展监督中对模型评估器进行机制性监测的必要性，因为仅靠解释可能无法揭示由交互驱动的信息……

</details>

<details>
<summary><b>2. Evolving Physics Simulators via Next-Frame Prediction with Agent Swarms</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Lunjun Zhang、Jimmy Ba |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-31T18:17:47Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.51061v1](http://arxiv.org/abs/2612.51061v1) |

**📝 摘要概括：**

> 人类通过可解释的理论来建立物理世界的机械模型，并使用科学方法通过数据来改进这些模型。视频世界模型也会随着数据的增加而得到改进，但它们将知识存储在权重中，而不是可验证的符号定律中。网站： https://www.cs.toronto.edu/~lunjun/evolving-physics-simulators/

</details>

<details>
<summary><b>3. When Does Prediction Help Planning? A Survey of World Models for Language Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tusher Bhomik、Soumik Bhattacharjee |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-31T17:53:49Z |
| **关键词** | `Planning` · `RAG` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.51004v1](http://arxiv.org/abs/2612.51004v1) |

**📝 摘要概括：**

> 语言智能体使用世界模型来预测行动的后果、制定计划和学习策略。预测保真度在多大程度上可靠地指导模型选择仍不清楚。结果表明，模型选择应考虑哪些预测误差会改变智能体的行为，以及这些变化如何影响下游性能。

</details>

<details>
<summary><b>4. Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zeyi Chen、Enqi Cai、Weifan Yu、Zihan Ding、Lejun Zhang 等（共 14 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-31T17:40:15Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.50976v1](http://arxiv.org/abs/2612.50976v1) |

**📝 摘要概括：**

> 自主模型训练为递归自我改进（RSI）提供了一条有希望的途径。随着代理训练出更强大的模型，其背后的训练管道将成为后续轮次的基础，并将任何未被察觉的缺陷带入下一轮。因此，要评估在实现稳健的RSI方面取得的进展，就需要超越模型得分，着眼于代理是否真正纠正了它们所传递的训练管道。

</details>

<details>
<summary><b>5. Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Fan Yang、Junsong Wu、Yihui Cai、Chenyang Fu、Ruiyuan Zhang 等（共 19 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、Mila |
| **发布时间** | 2026-12-31T17:39:32Z |
| **关键词** | `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.50975v1](http://arxiv.org/abs/2612.50975v1) |

**📝 摘要概括：**

> 物理递归自我改进（RSI）领域的最新进展表明，机器人使用代理（RUA）具有通过物理交互实现自主改进的潜力。然而，系统性评估仍然存在挑战，因为现有方法通常依赖于各自的框架。这些发现凸显了物理 RSI 中针对特定任务的改进与持续能力积累之间的差距。

</details>

<details>
<summary><b>6. When Agents Make Sensitive Access Necessary: Credit Assignment for Least-Privilege Tool Use</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jun Zhang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、NTU |
| **发布时间** | 2026-12-31T17:07:14Z |
| **关键词** | `RAG` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.50914v1](http://arxiv.org/abs/2612.50914v1) |

**📝 摘要概括：**

> 代理可以通过以错误的顺序执行授权操作，使访问敏感记录成为必要。对最终的读取行为进行处罚，可能会阻碍完成任务所必需的操作。在Ministral上，每种方法123次运行中的过早关闭次数从26次降至0次，但访问次数仍为14次，因为代理现在是在获得足够证据后才打开记录。

</details>

<details>
<summary><b>7. To Wait or Not to Wait: When Timely Replies Matter for Interactive Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Qiang Ma、Zhiyuan Wang、Ziyuan Qin、Lequan Yu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-31T16:57:48Z |
| **关键词** | `LLM Agent` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.50894v1](http://arxiv.org/abs/2612.50894v1) |

**📝 摘要概括：**

> 随着LLM代理执行多步任务，人类监督的重点转向高层次意图和中途纠正，因此何时等待反馈成为一项关键决策。总是等待会增加延迟，而过早提交则有出错的风险；但过早提交只会延迟回复，而不会放弃回复。因此，时机审核应检查回复不变性、评分粒度、用户纠正以及组间差异。

</details>

<details>
<summary><b>8. GRC-DM: Geometry-Robust Conflict-Aware Decision-Making for Unsignalized Intersections</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ashraful Alam Khan、Ibrahima Mamoudou、Shahriar Hasan、Md Azam Hossain、Abu Raihan Mostofa Kamal |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-31T16:51:51Z |
| **关键词** | `Reinforcement Learning` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.50878v1](http://arxiv.org/abs/2612.50878v1) |

**📝 摘要概括：**

> 用于联网和自动驾驶车辆在无信号灯交叉路口导航的深度强化学习策略，通常难以迁移到未见过的几何形状。其中一个原因是，它们学会将状态映射到动作，而基于笛卡尔坐标系车辆位置的状态会随着交叉口布局的变化而变化。这些结果表明，对于这类交叉路口，可以通过状态表示来实现泛化，而无需在……上进行训练。

</details>

<details>
<summary><b>9. Verifiable autonomous experimentation across virtual and physical laboratories</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Weiyi Lin、Kewei Sun、Zenan Meng、Qingteng Chen、Ding Pan 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-31T15:23:52Z |
| **关键词** | `Reinforcement Learning` · `Evaluation` · `Simulation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.50691v1](http://arxiv.org/abs/2612.50691v1) |

**📝 摘要概括：**

> 科学智能体可以在模拟中设计实验，但其决策也必须对照物理仪器的测量结果进行测试。我们推出了Agent-Driven Lab (ADL)，这是一个为智能体提供模拟仪器和物理仪器通用接口的平台。这些结果表明，物理测量如何能够揭示模拟中的差距，并指导随后对科学智能体的评估。

</details>

<details>
<summary><b>10. What Benchmarks Measure and What They Miss: LLM Evaluation as Technical and Governance Infrastructure</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Hadi Al Khansa、Chaymaa Abbas、Mariette Awad |
| **所属机构** | （详见原文） |
| **顶级机构标签** | FAIR、MIT、TRI |
| **发布时间** | 2026-12-31T15:01:39Z |
| **关键词** | `Agentic` · `Reasoning` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.50644v1](http://arxiv.org/abs/2612.50644v1) |

**📝 摘要概括：**

> 随着大型语言模型（LLM）能力不断增强，并在实际应用中得到越来越广泛的使用，可靠的评估变得愈发重要。基准是用于比较模型在常识推理、知识、数学、总结、编程以及较新的推理任务方面的表现的主要方法。最后，我们提出了针对未来评估生态系统的建议，包括多维度报告、透明评估……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
| 2027-01-02 | 10 篇 | [2027-01-02.md](daily/2027-01-02.md) |
| 2027-01-01 | 20 篇 | [2027-01-01.md](daily/2027-01-01.md) |
| 2026-12-31 | 20 篇 | [2026-12-31.md](daily/2026-12-31.md) |
| 2026-12-30 | 20 篇 | [2026-12-30.md](daily/2026-12-30.md) |
| 2026-12-29 | 0 篇 | [2026-12-29.md](daily/2026-12-29.md) |
| 2026-12-28 | 0 篇 | [2026-12-28.md](daily/2026-12-28.md) |
| 2026-12-27 | 0 篇 | [2026-12-27.md](daily/2026-12-27.md) |
| 2026-12-26 | 15 篇 | [2026-12-26.md](daily/2026-12-26.md) |
| 2026-12-25 | 20 篇 | [2026-12-25.md](daily/2026-12-25.md) |
| 2026-12-24 | 20 篇 | [2026-12-24.md](daily/2026-12-24.md) |
| 2026-12-23 | 20 篇 | [2026-12-23.md](daily/2026-12-23.md) |
| 2026-12-22 | 0 篇 | [2026-12-22.md](daily/2026-12-22.md) |
| 2026-12-21 | 0 篇 | [2026-12-21.md](daily/2026-12-21.md) |
| 2026-12-20 | 0 篇 | [2026-12-20.md](daily/2026-12-20.md) |
| 2026-12-19 | 20 篇 | [2026-12-19.md](daily/2026-12-19.md) |
| 2026-12-18 | 20 篇 | [2026-12-18.md](daily/2026-12-18.md) |
| 2026-12-17 | 20 篇 | [2026-12-17.md](daily/2026-12-17.md) |
| 2026-12-16 | 20 篇 | [2026-12-16.md](daily/2026-12-16.md) |
| 2026-12-15 | 20 篇 | [2026-12-15.md](daily/2026-12-15.md) |
| 2026-12-14 | 0 篇 | [2026-12-14.md](daily/2026-12-14.md) |
| 2026-12-13 | 0 篇 | [2026-12-13.md](daily/2026-12-13.md) |
| 2026-12-12 | 0 篇 | [2026-12-12.md](daily/2026-12-12.md) |
| 2026-12-11 | 20 篇 | [2026-12-11.md](daily/2026-12-11.md) |
| 2026-12-10 | 20 篇 | [2026-12-10.md](daily/2026-12-10.md) |
| 2026-12-09 | 20 篇 | [2026-12-09.md](daily/2026-12-09.md) |
| 2026-12-08 | 20 篇 | [2026-12-08.md](daily/2026-12-08.md) |
| 2026-12-07 | 0 篇 | [2026-12-07.md](daily/2026-12-07.md) |
| 2026-12-06 | 0 篇 | [2026-12-06.md](daily/2026-12-06.md) |
| 2026-12-05 | 13 篇 | [2026-12-05.md](daily/2026-12-05.md) |
| 2026-12-04 | 20 篇 | [2026-12-04.md](daily/2026-12-04.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2027-01-02 02:26 UTC*
