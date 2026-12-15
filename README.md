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

## 📅 今日论文 — 2026-12-15　　[→ 查看完整报告](daily/2026-12-15.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-15 15:57 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [AtomHarness: Atomic-Level Harnessing for Efficient Agentic R…](http://arxiv.org/abs/2612.22959v1) | 智能体机器人已在机器人操纵领域迅速获得关注。LLM 智能体通过工具感知场景，并使用分析基元控制机械臂，通常将冻结的视觉-语言-动作模型（VLA）作为另一个基元。在没有任务记忆或微调的情况下，AtomH… | MIT | Wenrui Bao |
| 2 | [Just-in-Time Worlds: An Agentic World Model That Grows Where…](http://arxiv.org/abs/2612.22951v1) | 我们的目标是打造一个并非预先设计好的世界，而是随着用户的行动而不断成长。这样一个即时世界必须在用户抵达之前创建新区域，对交互做出响应，并在当前视野之外不断演进。通过将世界的构建和行为委托给编码代理，将… | TRI | Canyu Zhao |
| 3 | [Where Does Forgetting Live in Actor-Critic? Component-Wise D…](http://arxiv.org/abs/2612.22921v1) | 按顺序学习任务的强化学习智能体往往会覆盖之前学到的内容。大多数现有方法通过预先决定要保护的内容（例如，平等地保护每个权重或仅保护行为者）来防止这种情况的发生。此外，当每个任务的训练步骤有限且下一个目标… | MIT | Kisung Shin |
| 4 | [Operator Language Model: a world model of PDEs with the prec…](http://arxiv.org/abs/2612.22806v1) | 偏微分方程（PDE）表达了自然规律，这些规律以多种形式呈现在我们面前：书面描述、稀疏测量和示例解。要从这些形式中获得 PDE 解，需要专家或大型语言模型 (LLM) 为每个问题编写专用代码，这是一个成… | HIT | Juan Diego Toscano |
| 5 | [PreferTripPlan: Benchmarking Preference-Aware Planning with …](http://arxiv.org/abs/2612.22794v1) | 个人偏好通过丰富的结构来影响现实世界的决策，这些结构包括组成、优先级、权衡、情境范围、优化和时间顺序。代表用户行事的自动化规划器必须尊重自然语言中表述的这些结构，但历史上，它们一直在正式框架内被孤立地… | TRI | Md Imbesat Hassan Rizvi |
| 6 | [Bayesian-RUA: Posterior-Guided Epistemic Control Across Robo…](http://arxiv.org/abs/2612.22791v1) | 机器人使用代理（RUA）通过将视觉-语言模型与3D感知API和可执行代码相结合来控制物理操纵器。然而，现有的RUA将RGB-D反投影和执行反馈视为精确的点估计。代码可在 https://github.… | MIT、CAS | Xiaojun Wu |
| 7 | [Weight-Space Programming Needs a Standard Library](http://arxiv.org/abs/2612.22773v1) | 自主编码代理在无前向传播的权重空间编程中失败，因为修改需要对未观察到的激活进行编辑。我们构建了 wsp_toolkit，这是一个开源工具包，提供五个静态代数族（对比分析、静态权重取证、精细引导、硬件编… | MIT、TRI | Chandrahas Aroori |
| 8 | [Evaluating Recursive Self-Improvement for Agent Token Effici…](http://arxiv.org/abs/2612.22689v1) | 提高代理token效率需要的不仅仅是缩短回复，因为总成本取决于代理如何执行其工作流。递归自我改进（RSI）能否在保持质量接近基线的同时降低整个任务的成本？在成本相等的情况下，继承相比直接编辑的益处仍有… | CAS | Junle Li |
| 9 | [A file-level catalog of cells and test conditions for leakag…](http://arxiv.org/abs/2612.22685v1) | 电池机器学习模型从公开数据中学习，在这些数据中，实验通常在一种条件下测试多个电池。这些电池构成一个条件组，我们称之为“孪生电池”。拆分工具构建与索赔相匹配的拆分，并报告任何拆分的敞口。 | CAS | Emanuele Nicoletti |
| 10 | [RSI-Audit: Measuring Frontier Agents on Auditing RL Environm…](http://arxiv.org/abs/2612.22670v1) | 自动化评估和强化学习（RL）奖励是递归自我改进（RSI）的主要驱动力，但由于大型语言模型（LLM）生成基准和RL环境的速度快于人类验证的速度，因此确保其正确性已成为一个关键瓶颈。如果不加控制，有缺陷的… | FAIR | Zhengyan Shi |
| 11 | [Multi-Agent Differentiable Simulators](http://arxiv.org/abs/2612.22657v1) | 可微化模拟器使梯度方法能够将动态系统拟合到数据，但多智能体系统在很大程度上仍未纳入这一发展。我们通过六个特征来定义多智能体可微模拟器（MADS），即通过离散决策实现的可微性、多种智能体类型、类型化关系… | CAS、NTU | Matias Urzua |
| 12 | [AS1Bench: Evaluating System-One Decisions Across the Agent L…](http://arxiv.org/abs/2612.22634v1) | 在整个执行过程中，智能体系统会做出许多局部决策，例如技能选择、记忆相关性、评分细则评分、响应验证和安全检查。系统一决策模型的兴起为智能体带来了效率和有效性方面的新机遇，但目前尚缺乏一个贯穿整个生命周期… | TRI | Zifei Shan |
| 13 | [Cinematic Source Separation with Dialogue-Driven Sidechain D…](http://arxiv.org/abs/2612.22588v1) | 电影音频源分离是从电影原声带中提取对话、音乐和音效的任务，是包括配音、无障碍字幕和广播 ASR 在内的以语音为中心的后期制作工作流程的先决条件，但由于缺乏真实的训练和评估数据而受到限制。现有的合成数据… | MIT、HIT | Atoof Shakir |
| 14 | [RuleReveal: Deployment-Aware Diagnostic Benchmarks for Decis…](http://arxiv.org/abs/2612.22586v1) | 在个别测试中损失相同，可能会掩盖代理在决策方式上的差异。两位调度员可以通过以不同的顺序完成任务来满足每个截止日期，但当截止日期缩短时，可能只有一位调度员仍能做到这一点。通过观察选择，即使代理的损失一致… | NUS | Wichinpong Park Sinchaisri |
| 15 | [Testing Context Compression for Long AI Agent Runs: An Evide…](http://arxiv.org/abs/2612.22551v1) | 一个人工智能代理在执行一项任务时会工作数小时，它所阅读的内容远远超过了要求，而压缩这些材料将决定它还能看到哪些证据。根据任务得分（即通常的评估）删除的token并不会说明丢失了哪些证据或涉及哪些材料。… | CAS | Anton Sokolov |
| 16 | [Agentic Controller Design from Quantitative and Natural-Lang…](http://arxiv.org/abs/2612.22550v1) | 用语言描述期望的闭环行为通常比将其编码为标量成本函数更容易。例如，驾驶员可能希望车辆提前超车，但不要让超车动作过于激进，而无人机操作员可能愿意接受更长的到达时间，以换取更平稳的飞行轨迹和更可靠的着陆。… | CAS | Davide Risi |
| 17 | [Hierarchical LLM-as-a-Judge for Enterprise Model Governance:…](http://arxiv.org/abs/2612.22542v1) | 企业机器学习 (ML) 治理需要解读数以千计的监控信号，以评估发布就绪情况。尽管指标生成日益自动化，但证据解读、诊断和发布决策仍主要依赖于人类的专业知识。该框架将“LLM 作为评判者”扩展到量化机器学… | MIT、TRI | Sumit Wadhwa |
| 18 | [Uni-StereoX: Metric Point Clouds as Shared State for Robot-U…](http://arxiv.org/abs/2612.22483v1) | 语言模型现在可以操作机器人：它们通过机器人的摄像头观察，编写控制代码，并读取发生的情况。然而，操作是可以衡量的。在 RoboDojo Agent 任务中，无需针对特定任务的训练，搭载 GPT-6.3 … | TRI | Zhaolin Sun |
| 19 | [RxMAS: An Evidence-Driven Multi-Agent System for Traceable M…](http://arxiv.org/abs/2612.22478v1) | 药物推荐是临床决策支持中的一项重要任务，旨在为目标就诊确定一套安全的药物组合。现有方法提高了预测性能和医学推理能力。MIMIC-III 和 MIMIC-IV 上的实验表明，RxMAS 提高了药物推荐的… | MIT | Yue He |
| 20 | [EarthArena: Benchmarking Agents on Real-world, Long-Horizon …](http://arxiv.org/abs/2612.22462v1) | 地球观测 (EO) 领域的科学研究在很大程度上依赖于严谨的时空推理和物理建模，将多源异构传感器数据、地理空间处理管道和跨学科分析相结合，形成具有相互依存阶段的长期工作流程。时空错配、预处理误差和物理不… | MIT、CAS | Bingxian Wu |

### 论文详情

<details>
<summary><b>1. AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wenrui Bao、Anh Dao、Chetan Choudhary、Huanrui Yang、Di Wu 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-14T18:59:36Z |
| **关键词** | `LLM Agent` · `Agentic` · `Reasoning` · `Fine-tuning` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.22959v1](http://arxiv.org/abs/2612.22959v1) |

**📝 摘要概括：**

> 智能体机器人已在机器人操纵领域迅速获得关注。LLM 智能体通过工具感知场景，并使用分析基元控制机械臂，通常将冻结的视觉-语言-动作模型（VLA）作为另一个基元。在没有任务记忆或微调的情况下，AtomHarness 将冻结的 $π_{0.5}$ 在 LIBERO-PRO 上的成功率提高了 48.0 个百分点，在 RoboTwin 2.0 上提高了 15.8 个百分点，并在 LIBERO-PRO 上与 Harness VLA 打成平手，仅需其七分之一……

</details>

<details>
<summary><b>2. Just-in-Time Worlds: An Agentic World Model That Grows Where You Go</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Canyu Zhao、Xunzhi Xiang、Zhu Yu、Wenbo Hu、Kunhao Liu 等（共 13 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-14T18:59:05Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.22951v1](http://arxiv.org/abs/2612.22951v1) |

**📝 摘要概括：**

> 我们的目标是打造一个并非预先设计好的世界，而是随着用户的行动而不断成长。这样一个即时世界必须在用户抵达之前创建新区域，对交互做出响应，并在当前视野之外不断演进。通过将世界的构建和行为委托给编码代理，将视觉实现委托给视频模型，JiT-World可以直接受益于两者未来的进步，更强大的代理将构建更丰富、更具互动性的……

</details>

<details>
<summary><b>3. Where Does Forgetting Live in Actor-Critic? Component-Wise Diagnosis and Targeted Protection in Continual Reinforcement Learning</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Kisung Shin、Chang-Hoon Jeong、Hanwool Sul、Byoung-Tak Zhang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-14T18:54:06Z |
| **关键词** | `Reinforcement Learning` |
| **原文链接** | [http://arxiv.org/abs/2612.22921v1](http://arxiv.org/abs/2612.22921v1) |

**📝 摘要概括：**

> 按顺序学习任务的强化学习智能体往往会覆盖之前学到的内容。大多数现有方法通过预先决定要保护的内容（例如，平等地保护每个权重或仅保护行为者）来防止这种情况的发生。此外，当每个任务的训练步骤有限且下一个目标与受保护的目标发生冲突时，COMPASS的性能优于仅保护行为体的方法。

</details>

<details>
<summary><b>4. Operator Language Model: a world model of PDEs with the precision of numerical solvers</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Juan Diego Toscano、Qile Jiang、George Em Karniadakis |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT |
| **发布时间** | 2026-12-14T17:57:26Z |
| **关键词** | `LLM Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.22806v1](http://arxiv.org/abs/2612.22806v1) |

**📝 摘要概括：**

> 偏微分方程（PDE）表达了自然规律，这些规律以多种形式呈现在我们面前：书面描述、稀疏测量和示例解。要从这些形式中获得 PDE 解，需要专家或大型语言模型 (LLM) 为每个问题编写专用代码，这是一个成本高昂且容易出错的过程。这些结果表明，用于物理世界的人工智能应该嵌入其方程，而不仅仅是描述这些方程，将……结合起来。

</details>

<details>
<summary><b>5. PreferTripPlan: Benchmarking Preference-Aware Planning with LLMs</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Md Imbesat Hassan Rizvi、Subhabrata Dutta、Xiaodan Zhu、Iryna Gurevych |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-14T17:51:40Z |
| **关键词** | `Agentic` · `Reasoning` · `Planning` · `Retrieval` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.22794v1](http://arxiv.org/abs/2612.22794v1) |

**📝 摘要概括：**

> 个人偏好通过丰富的结构来影响现实世界的决策，这些结构包括组成、优先级、权衡、情境范围、优化和时间顺序。代表用户行事的自动化规划器必须尊重自然语言中表述的这些结构，但历史上，它们一直在正式框架内被孤立地研究，而现有的基准通常将偏好编码为角色或属性-值约束……

</details>

<details>
<summary><b>6. Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xiaojun Wu、Cehao Yang、Chengjin Xu、Jia Li、Jian Guo |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS |
| **发布时间** | 2026-12-14T17:51:16Z |
| **关键词** | `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.22791v1](http://arxiv.org/abs/2612.22791v1) |

**📝 摘要概括：**

> 机器人使用代理（RUA）通过将视觉-语言模型与3D感知API和可执行代码相结合来控制物理操纵器。然而，现有的RUA将RGB-D反投影和执行反馈视为精确的点估计。代码可在 https://github.com/DataArcTech/Bayesian-RUA 获取。

</details>

<details>
<summary><b>7. Weight-Space Programming Needs a Standard Library</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Chandrahas Aroori、Kirah Sapong |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-14T17:43:06Z |
| **关键词** | `Reasoning` |
| **原文链接** | [http://arxiv.org/abs/2612.22773v1](http://arxiv.org/abs/2612.22773v1) |

**📝 摘要概括：**

> 自主编码代理在无前向传播的权重空间编程中失败，因为修改需要对未观察到的激活进行编辑。我们构建了 wsp_toolkit，这是一个开源工具包，提供五个静态代数族（对比分析、静态权重取证、精细引导、硬件编译和预检补丁验证）的基元，供编码代理通过 MCP、CLI 和 Python SDK 使用。

</details>

<details>
<summary><b>8. Evaluating Recursive Self-Improvement for Agent Token Efficiency</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Junle Li、Weijian Deng、Hehe Fan |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-14T16:59:41Z |
| **关键词** | `Benchmark` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.22689v1](http://arxiv.org/abs/2612.22689v1) |

**📝 摘要概括：**

> 提高代理token效率需要的不仅仅是缩短回复，因为总成本取决于代理如何执行其工作流。递归自我改进（RSI）能否在保持质量接近基线的同时降低整个任务的成本？在成本相等的情况下，继承相比直接编辑的益处仍有待探讨。

</details>

<details>
<summary><b>9. A file-level catalog of cells and test conditions for leakage-aware machine learning on public battery data</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Emanuele Nicoletti、Fabrizio Pittorino、Wesley Qi Tong Poh、Simon Achatz、Manuel Roveri |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-14T16:57:41Z |
| **关键词** | `AI Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.22685v1](http://arxiv.org/abs/2612.22685v1) |

**📝 摘要概括：**

> 电池机器学习模型从公开数据中学习，在这些数据中，实验通常在一种条件下测试多个电池。这些电池构成一个条件组，我们称之为“孪生电池”。拆分工具构建与索赔相匹配的拆分，并报告任何拆分的敞口。

</details>

<details>
<summary><b>10. RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zhengyan Shi、Yixuan Su、Anqing Zheng、Billy Porter、Jeonghye Kim 等（共 9 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | FAIR |
| **发布时间** | 2026-12-14T16:49:03Z |
| **关键词** | `LLM Agent` · `Reinforcement Learning` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.22670v1](http://arxiv.org/abs/2612.22670v1) |

**📝 摘要概括：**

> 自动化评估和强化学习（RL）奖励是递归自我改进（RSI）的主要驱动力，但由于大型语言模型（LLM）生成基准和RL环境的速度快于人类验证的速度，因此确保其正确性已成为一个关键瓶颈。如果不加控制，有缺陷的环境会扭曲评估信号并破坏强化学习（RL）训练奖励，从而使自我改进走入歧途。这些结果表明……

</details>

<details>
<summary><b>11. Multi-Agent Differentiable Simulators</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Matias Urzua、Anisoara Calinescu、Michael Wooldridge |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、NTU、TRI |
| **发布时间** | 2026-12-14T16:43:38Z |
| **关键词** | `Multi-Agent` · `RAG` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.22657v1](http://arxiv.org/abs/2612.22657v1) |

**📝 摘要概括：**

> 可微化模拟器使梯度方法能够将动态系统拟合到数据，但多智能体系统在很大程度上仍未纳入这一发展。我们通过六个特征来定义多智能体可微模拟器（MADS），即通过离散决策实现的可微性、多种智能体类型、类型化关系、智能体-聚合反馈、排序结构先验和受限学习。在策略设计过程中解除会计约束……

</details>

<details>
<summary><b>12. AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zifei Shan、Yao Zhou、Haolin Yan、Dahai Peng、Lifan Zhao 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-14T16:34:10Z |
| **关键词** | `Agentic` · `Benchmark` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.22634v1](http://arxiv.org/abs/2612.22634v1) |

**📝 摘要概括：**

> 在整个执行过程中，智能体系统会做出许多局部决策，例如技能选择、记忆相关性、评分细则评分、响应验证和安全检查。系统一决策模型的兴起为智能体带来了效率和有效性方面的新机遇，但目前尚缺乏一个贯穿整个生命周期的智能体原生基准。我们发布了基准、预测和评分代码，以支持对系统一模式的评估……

</details>

<details>
<summary><b>13. Cinematic Source Separation with Dialogue-Driven Sidechain Ducking</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Atoof Shakir、Florian Grötschla、Luca A. Lanzendörfer、Roger Wattenhofer |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT、CAS |
| **发布时间** | 2026-12-14T16:11:50Z |
| **关键词** | `Agentic` · `Evaluation` · `Fine-tuning` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.22588v1](http://arxiv.org/abs/2612.22588v1) |

**📝 摘要概括：**

> 电影音频源分离是从电影原声带中提取对话、音乐和音效的任务，是包括配音、无障碍字幕和广播 ASR 在内的以语音为中心的后期制作工作流程的先决条件，但由于缺乏真实的训练和评估数据而受到限制。现有的合成数据集将音轨线性叠加，不包含侧链衰减等制作效果，其中音乐和音效会衰减……

</details>

<details>
<summary><b>14. RuleReveal: Deployment-Aware Diagnostic Benchmarks for Decision Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wichinpong Park Sinchaisri、Nicholas Chen、Jiaming Guan |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NUS |
| **发布时间** | 2026-12-14T16:10:07Z |
| **关键词** | `RAG` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.22586v1](http://arxiv.org/abs/2612.22586v1) |

**📝 摘要概括：**

> 在个别测试中损失相同，可能会掩盖代理在决策方式上的差异。两位调度员可以通过以不同的顺序完成任务来满足每个截止日期，但当截止日期缩短时，可能只有一位调度员仍能做到这一点。通过观察选择，即使代理的损失一致，也能看出哪些测试可以区分代理。

</details>

<details>
<summary><b>15. Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Anton Sokolov |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-14T15:51:59Z |
| **关键词** | `AI Agent` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.22551v1](http://arxiv.org/abs/2612.22551v1) |

**📝 摘要概括：**

> 一个人工智能代理在执行一项任务时会工作数小时，它所阅读的内容远远超过了要求，而压缩这些材料将决定它还能看到哪些证据。根据任务得分（即通常的评估）删除的token并不会说明丢失了哪些证据或涉及哪些材料。协议、案例、黄金集、冻结预测以及每次运行的记录都会发布，以便其他人能够以相同的标准，使用自己的材料来评估自己的压缩器。

</details>

<details>
<summary><b>16. Agentic Controller Design from Quantitative and Natural-Language Feedback</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Davide Risi、Cristian Brugnara、Manas Mejari、Marco Forgione、Loris Roveda 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-14T15:50:53Z |
| **关键词** | `Agentic` · `Reinforcement Learning` |
| **原文链接** | [http://arxiv.org/abs/2612.22550v1](http://arxiv.org/abs/2612.22550v1) |

**📝 摘要概括：**

> 用语言描述期望的闭环行为通常比将其编码为标量成本函数更容易。例如，驾驶员可能希望车辆提前超车，但不要让超车动作过于激进，而无人机操作员可能愿意接受更长的到达时间，以换取更平稳的飞行轨迹和更可靠的着陆。ACTA 通过三个案例研究进行了评估：(i) 用灵巧的手进行手持立方体重定向，其中 ACTA 调整……

</details>

<details>
<summary><b>17. Hierarchical LLM-as-a-Judge for Enterprise Model Governance: Risk-Aware ML Release Decisions through Context Engineering</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Sumit Wadhwa、Victor Caetano、Ehsan Davani、Hemant Deshpande |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-14T15:47:37Z |
| **关键词** | `Reasoning` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.22542v1](http://arxiv.org/abs/2612.22542v1) |

**📝 摘要概括：**

> 企业机器学习 (ML) 治理需要解读数以千计的监控信号，以评估发布就绪情况。尽管指标生成日益自动化，但证据解读、诊断和发布决策仍主要依赖于人类的专业知识。该框架将“LLM 作为评判者”扩展到量化机器学习生命周期管理，并展示了上下文工程在可扩展、人类监督模式方面的潜力……

</details>

<details>
<summary><b>18. Uni-StereoX: Metric Point Clouds as Shared State for Robot-Use Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zhaolin Sun、Fengyu Yang、Sifan Zhou、Ziyao Zeng、Zhi Tao 等（共 9 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-14T15:26:21Z |
| **关键词** | `Planning` |
| **原文链接** | [http://arxiv.org/abs/2612.22483v1](http://arxiv.org/abs/2612.22483v1) |

**📝 摘要概括：**

> 语言模型现在可以操作机器人：它们通过机器人的摄像头观察，编写控制代码，并读取发生的情况。然而，操作是可以衡量的。在 RoboDojo Agent 任务中，无需针对特定任务的训练，搭载 GPT-6.3 Astra 的 Uni-StereoX 在满分 100 分中获得了 91.02 分，在精度任务中获得了 92.13 分，而接触、插入和对齐在这些任务中主要取决于局部几何形状。

</details>

<details>
<summary><b>19. RxMAS: An Evidence-Driven Multi-Agent System for Traceable Medication Recommendation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yue He、Huangwei Chen、Zuyi Long、Tianyu Lin、Yumeng Guo 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-14T15:24:08Z |
| **关键词** | `Multi-Agent` · `Reasoning` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.22478v1](http://arxiv.org/abs/2612.22478v1) |

**📝 摘要概括：**

> 药物推荐是临床决策支持中的一项重要任务，旨在为目标就诊确定一套安全的药物组合。现有方法提高了预测性能和医学推理能力。MIMIC-III 和 MIMIC-IV 上的实验表明，RxMAS 提高了药物推荐的性能，并有效控制了药物间相互作用的风险。

</details>

<details>
<summary><b>20. EarthArena: Benchmarking Agents on Real-world, Long-Horizon Scientific Tasks in Earth Observation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Bingxian Wu、Zhounan Yu、Jin Bai、Zhuoxuan Li、Yidan Zhang 等（共 10 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS |
| **发布时间** | 2026-12-14T15:18:31Z |
| **关键词** | `AI Agent` · `Reasoning` · `RAG` · `Benchmark` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.22462v1](http://arxiv.org/abs/2612.22462v1) |

**📝 摘要概括：**

> 地球观测 (EO) 领域的科学研究在很大程度上依赖于严谨的时空推理和物理建模，将多源异构传感器数据、地理空间处理管道和跨学科分析相结合，形成具有相互依存阶段的长期工作流程。时空错配、预处理误差和物理不一致性可能会在这些工作流程中传播，从而削弱科学结论……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-12-03 | 0 篇 | [2026-12-03.md](daily/2026-12-03.md) |
| 2026-12-02 | 20 篇 | [2026-12-02.md](daily/2026-12-02.md) |
| 2026-12-01 | 20 篇 | [2026-12-01.md](daily/2026-12-01.md) |
| 2026-11-30 | 0 篇 | [2026-11-30.md](daily/2026-11-30.md) |
| 2026-11-29 | 0 篇 | [2026-11-29.md](daily/2026-11-29.md) |
| 2026-11-28 | 0 篇 | [2026-11-28.md](daily/2026-11-28.md) |
| 2026-11-27 | 14 篇 | [2026-11-27.md](daily/2026-11-27.md) |
| 2026-11-26 | 20 篇 | [2026-11-26.md](daily/2026-11-26.md) |
| 2026-11-25 | 20 篇 | [2026-11-25.md](daily/2026-11-25.md) |
| 2026-11-24 | 20 篇 | [2026-11-24.md](daily/2026-11-24.md) |
| 2026-11-23 | 0 篇 | [2026-11-23.md](daily/2026-11-23.md) |
| 2026-11-22 | 0 篇 | [2026-11-22.md](daily/2026-11-22.md) |
| 2026-11-21 | 16 篇 | [2026-11-21.md](daily/2026-11-21.md) |
| 2026-11-20 | 20 篇 | [2026-11-20.md](daily/2026-11-20.md) |
| 2026-11-05 | 13 篇 | [2026-11-05.md](daily/2026-11-05.md) |
| 2026-11-04 | 20 篇 | [2026-11-04.md](daily/2026-11-04.md) |
| 2026-11-03 | 0 篇 | [2026-11-03.md](daily/2026-11-03.md) |
| 2026-11-02 | 0 篇 | [2026-11-02.md](daily/2026-11-02.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-15 15:57 UTC*
