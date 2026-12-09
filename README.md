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

## 📅 今日论文 — 2026-12-09　　[→ 查看完整报告](daily/2026-12-09.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-09 06:25 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [Program2Video: Visual Programs as a Unified Vocabulary for C…](http://arxiv.org/abs/2612.13678v1) | 精确的时空控制对于创意视频生成至关重要，但文本和图像提示在很大程度上没有具体说明布局、运动和时机。当多个对象一起移动时，点轨迹或随时间变化的 3D 代理等更密集的控制很难以可预测的方式进行创作和编辑。… | TRI | Niladri Shekhar Dutt |
| 2 | [OSCP: Ordered State-Change Prediction for Reinforcement Lear…](http://arxiv.org/abs/2612.13675v1) | 随着基于基础模型构建的智能体承担起复杂的交互任务，从有限数量的环境交互中获得更多监督已成为此类智能体强化学习 (RL) 的重要事项。辅助环境预测方法通常会训练智能体来重构下一个文本观测值，因此它们的目… | MIT | Yaoyin Zhang |
| 3 | [Safe Deployment-Time Learning from Untrusted Users](http://arxiv.org/abs/2612.13633v1) | 在部署后进行学习的智能体必须从用户那里获取新类别的标签。我们称之为 DTL 的实用管道会使用视觉-语言模型 (VLM) 和代理的分类器来检查每个标签，并询问大语言模型 (LLM) 新词是否是已知词的同… | CAS、TRI | Derda Kaymak |
| 4 | [SimNet++: From Real Captures to Physically Interactive World…](http://arxiv.org/abs/2612.13621v1) | 真实场景通过小物件、可移动部件以及由人们互动塑造的杂乱布局，捕捉人们如何使用空间。要重建这些场景，需要还原详细的几何形状以及反映这些真实观察中复杂布置的物理结构。为了生成具有物理交互性的重建，我们使用… | TRI | Quan Meng |
| 5 | [Training Language Models to Orchestrate Their Own Exploratio…](http://arxiv.org/abs/2612.13552v1) | 大语言模型（LLM）解决难题的能力日益增强，其中很大一部分进步是由通过“链式思考”（CoT）推理扩展测试时计算所推动的。然而，我们发现，随着生成的CoT变得越来越长，越来越多的计算量被用于开发和完善在… | NUS | Ian Wu |
| 6 | [Toward Self-Evolving AI Agents: Wireless Digital Twins as Tr…](http://arxiv.org/abs/2612.13520v1) | 人工智能 (AI) 代理可以编写代码并运行工程实验；我们提出了一种框架，通过该框架训练它们将过去无线实验的经验教训发扬光大，从而使它们在未曾接触过的任务上有所改进。无线网络数字孪生 (DT) 为智能体… | FAIR、NVIDIA | Ali Saeizadeh |
| 7 | [Adaptive Behavioral Foundation Models: Continual Training fr…](http://arxiv.org/abs/2612.13513v1) | 行为基础模型（BFM）从无奖励的离线数据中学习通用策略和后继特征，使智能体能够在无需额外学习或规划的情况下，针对给定的奖励函数检索策略。然而，当测试时的动态与预训练期间的动态不同时，这种策略可能会失效… | MIT、TRI | Akash Karthikeyan |
| 8 | [Noesis: Enterprise Knowledge Retrieval Without Confabulation…](http://arxiv.org/abs/2612.13449v1) | 我们针对企业RAG实际运行的四种场景，对Noesis（一种生产环境下的确定性优先检索系统）进行了评估：多轮对话、跨单独维护的知识库进行跨领域综合、对财务文件的数值推理，以及基于事实的一次性企业工作。对… | TRI | Nicola Cogotti |
| 9 | [OfficeRL: Training Office-Editing Agents via Verified Task S…](http://arxiv.org/abs/2612.13448v1) | 在知识型工作中，编辑文档、电子表格和演示文稿是一项日常活动。大型语言模型（LLM）代理显示出提高此类工作生产力的潜力。此前的工作主要集中在特定于应用程序的任务上，例如生成幻灯片和执行电子表格计算。我们… | Baidu、MIT | Mingxuan Li |
| 10 | [What Do Extra LLM Calls Buy? A Break-Even Analysis of Voting…](http://arxiv.org/abs/2612.13402v1) | 在大型语言模型（LLM）应用中，投票、多代理讨论和先廉价级联会以API成本换取准确性。先前的比较只统计调用次数或token数，或者只针对模型和级联选择计算价格误差，但部署既要支付API调用费用，又要支… | CAS、TRI | Haoxuan Zhu |
| 11 | [Ambient Scribing as a Contrast Agent for Clinical Documentat…](http://arxiv.org/abs/2612.13360v1) | AI环境记录员将医生与患者之间的对话转录成文字，并从中生成临床记录。对这些系统的研究大多来自美国和欧洲，且重点关注生成的记录。我们讨论了将环境记录员作为记录流程的一部分进行设计和评估的意义，包括支持对… | TRI | Naren Akash |
| 12 | [The Hegel Machine: Epistemic Recursive Self-Improvement Wher…](http://arxiv.org/abs/2612.13350v1) | 科学既不会抛弃被证伪的理论而只保留最新的“胜利者”，也不会在每次计算之前都重放原始的实验室记录。当异常现象打破定律时，科学家会缩小其适用范围，保留在仍然适用的情况下旧的方程，并将共同的结构提升为更广泛… | MIT、CAS | Yifan Zhang |
| 13 | [Execution-Verified Multiagent Pipelines for Natural Language…](http://arxiv.org/abs/2612.13330v1) | 自然语言可视化 (NL2Vis) 系统越来越多地通过生成图表代码来响应请求，但生成的代码并不总是能够运行，而能够运行的代码也可能绘制出错误的图表。我们提出了一种多智能体 NL2Vis 框架，将执行视为… | MIT | Arian Yavari |
| 14 | [When Does Evaluation-Policy Self-Rewriting Pay Off? Scheduli…](http://arxiv.org/abs/2612.13251v1) | 自我改进型智能体越来越多地不仅重写候选解决方案，还重写在异构体系中分配稀缺测试预算的评估策略。评估策略的自我重写是否能弥补其元开销，目前尚不清楚。当紧密子覆盖率（40% 覆盖率）与正交漂移（$ρ= -… | TRI | Hanrui Wang |
| 15 | [Evidence-State-Guided LLM Agent for Planetary Gear Fault Dia…](http://arxiv.org/abs/2612.13230v1) | 行星齿轮故障诊断需要多种信号处理工具和物理解释，以将复杂的振动特征与齿轮运动学和故障机理联系起来。此类研究通常需要专家来选择分析方法，并将分析结果整合到诊断判断中。代码和具有代表性的调查报告可查阅 h… | MIT、CAS | Shunan Luo |
| 16 | [EnMem: Experience as Intuitive Encoder Memory](http://arxiv.org/abs/2612.13219v1) | LLM 代理可以检索规则或查询生成式记忆模型，但仍然缺乏对实时行动的快速、内化的直觉。当规则有条件地发生变化时，仅仅将经验训练成权重是行不通的：旧习惯很难抹去，而持续更新则会导致过度自信或不稳定。73… | NTU、TRI | Tianyi Li |
| 17 | [GraphGit: A Robotic Manipulation System with Scene-Graph Mem…](http://arxiv.org/abs/2612.13192v1) | 许多操作任务都依赖于机器人已无法再看到的事物，例如不透明箱子内已有多少个积木、刚才哪个立方体被高亮显示，或者某个物体是被机器人还是被人类移动的。视觉-语言-动作策略作用于当前视野中的内容，一旦视野不再… | MIT | Xin Long |
| 18 | [Auditing the Value of Replay Preferences for Tool Routing in…](http://arxiv.org/abs/2612.13153v1) | Replay 可以比较两个路由器提出的工具调用，而语言代理仅观察其执行的调用的实时结果。即使回放总体上正确地对路由器进行了排名，遵循回放也可能降低任务的成功率。第一个行动增加了对替代方案更有可能成功的… | CAS、NUS | Yunhe Li |
| 19 | [Agentic-Grep: Grep-Centric Context Management with Feedback-…](http://arxiv.org/abs/2612.13150v1) | 软件问题定位对于修复漏洞至关重要，而编码代理正日益能够通过迭代式代码仓库搜索和代码检查来执行这项任务。传统的代码检索增强生成（RAG）必须为每个代码仓库建立索引，并在代码发生变化时更新索引，这会带来大… | TRI | Yicheng Tao |
| 20 | [WebLinker: State-Transition Graph Guided Trajectory Synthesi…](http://arxiv.org/abs/2612.13085v1) | 大型语言模型（LLM）提升了 Web 代理处理复杂任务的能力。然而，在动态 Web 环境中训练这些代理仍面临一个关键瓶颈，那就是如何获取高质量的可扩展轨迹数据。代码已在 https://github.… | TRI | Maosheng Qin |

### 论文详情

<details>
<summary><b>1. Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Niladri Shekhar Dutt、Hyeonho Jeong、Niloy J. Mitra、Jakub Fiser |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-08T18:55:21Z |
| **关键词** | `LLM Agent` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.13678v1](http://arxiv.org/abs/2612.13678v1) |

**📝 摘要概括：**

> 精确的时空控制对于创意视频生成至关重要，但文本和图像提示在很大程度上没有具体说明布局、运动和时机。当多个对象一起移动时，点轨迹或随时间变化的 3D 代理等更密集的控制很难以可预测的方式进行创作和编辑。项目网页： https://program2video.github.io/

</details>

<details>
<summary><b>2. OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yaoyin Zhang、Chongjun Tu、Zhibo Wang、Wei Cheng、Shuang Li 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-08T18:54:25Z |
| **关键词** | `Reinforcement Learning` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.13675v1](http://arxiv.org/abs/2612.13675v1) |

**📝 摘要概括：**

> 随着基于基础模型构建的智能体承担起复杂的交互任务，从有限数量的环境交互中获得更多监督已成为此类智能体强化学习 (RL) 的重要事项。辅助环境预测方法通常会训练智能体来重构下一个文本观测值，因此它们的目标带有冗余反馈，并且仅涵盖长时程任务的一个转换。OSCP 不需要额外的……

</details>

<details>
<summary><b>3. Safe Deployment-Time Learning from Untrusted Users</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Derda Kaymak、Bing Liu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-08T18:23:03Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.13633v1](http://arxiv.org/abs/2612.13633v1) |

**📝 摘要概括：**

> 在部署后进行学习的智能体必须从用户那里获取新类别的标签。我们称之为 DTL 的实用管道会使用视觉-语言模型 (VLM) 和代理的分类器来检查每个标签，并询问大语言模型 (LLM) 新词是否是已知词的同义词。在四个基准测试中，SafeDTL 将首次攻击的比例控制在最多 2.2%，将伪装的错误标签的比例控制在最多 26.2%（DTL：95.0-100.0%），从而改变了……的干净准确性。

</details>

<details>
<summary><b>4. SimNet++: From Real Captures to Physically Interactive Worlds</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Quan Meng、Snehal Jauhri、Angela Dai |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-08T18:09:38Z |
| **关键词** | `LLM Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.13621v1](http://arxiv.org/abs/2612.13621v1) |

**📝 摘要概括：**

> 真实场景通过小物件、可移动部件以及由人们互动塑造的杂乱布局，捕捉人们如何使用空间。要重建这些场景，需要还原详细的几何形状以及反映这些真实观察中复杂布置的物理结构。为了生成具有物理交互性的重建，我们使用基于观察的物理细化，将视觉、几何和物理检查相结合……

</details>

<details>
<summary><b>5. Training Language Models to Orchestrate Their Own Exploration</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ian Wu、Yuxiao Qu、Amrith Setlur、Shilun Li、Xuandi Ren 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NUS |
| **发布时间** | 2026-12-08T17:24:48Z |
| **关键词** | `Multi-Agent` · `Reasoning` · `Benchmark` · `Chain-of-Thought` |
| **原文链接** | [http://arxiv.org/abs/2612.13552v1](http://arxiv.org/abs/2612.13552v1) |

**📝 摘要概括：**

> 大语言模型（LLM）解决难题的能力日益增强，其中很大一部分进步是由通过“链式思考”（CoT）推理扩展测试时计算所推动的。然而，我们发现，随着生成的CoT变得越来越长，越来越多的计算量被用于开发和完善在同一CoT中此前已经尝试过的方法，而不是探索新的方向。我们使用 LOrE 训练的 9B 和 27B 调度器能够维持更广泛的……

</details>

<details>
<summary><b>6. Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ali Saeizadeh、Pedram Johari、Tommaso Melodia |
| **所属机构** | （详见原文） |
| **顶级机构标签** | FAIR、NVIDIA |
| **发布时间** | 2026-12-08T17:09:03Z |
| **关键词** | `AI Agent` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.13520v1](http://arxiv.org/abs/2612.13520v1) |

**📝 摘要概括：**

> 人工智能 (AI) 代理可以编写代码并运行工程实验；我们提出了一种框架，通过该框架训练它们将过去无线实验的经验教训发扬光大，从而使它们在未曾接触过的任务上有所改进。无线网络数字孪生 (DT) 为智能体提供了一个无风险的环境，让其尝试不同的方法并从结果中学习。在两次匹配测试中，组合智能体均成功修复了故障，而原始智能体……

</details>

<details>
<summary><b>7. Adaptive Behavioral Foundation Models: Continual Training from Reward-Free Experience</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Akash Karthikeyan、Tianwei Ni、Pierre-Luc Bacon |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-08T17:04:37Z |
| **关键词** | `Planning` · `Fine-tuning` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.13513v1](http://arxiv.org/abs/2612.13513v1) |

**📝 摘要概括：**

> 行为基础模型（BFM）从无奖励的离线数据中学习通用策略和后继特征，使智能体能够在无需额外学习或规划的情况下，针对给定的奖励函数检索策略。然而，当测试时的动态与预训练期间的动态不同时，这种策略可能会失效。AdaBFM 或其不具备显式上下文学习的变体在 38 种配置中的 28 种配置中实现了最高的平均性能……

</details>

<details>
<summary><b>8. Noesis: Enterprise Knowledge Retrieval Without Confabulation -- Conversations, Cross-Domain Synthesis, and Numerical Reasoning at Any Model Scale</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Nicola Cogotti |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-08T16:17:27Z |
| **关键词** | `Agentic` · `Reasoning` · `RAG` · `Retrieval` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.13449v1](http://arxiv.org/abs/2612.13449v1) |

**📝 摘要概括：**

> 我们针对企业RAG实际运行的四种场景，对Noesis（一种生产环境下的确定性优先检索系统）进行了评估：多轮对话、跨单独维护的知识库进行跨领域综合、对财务文件的数值推理，以及基于事实的一次性企业工作。对于真实的企业查询，当前的RAG和GraphRAG系统产生虚构值的比例仍超过10%。所有测量结果均来自……

</details>

<details>
<summary><b>9. OfficeRL: Training Office-Editing Agents via Verified Task Synthesis</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Mingxuan Li、Jingbo Zhou、Le Zhang、Dejing Dou、Hua Wu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Baidu、MIT、TRI |
| **发布时间** | 2026-12-08T16:15:42Z |
| **关键词** | `Reinforcement Learning` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.13448v1](http://arxiv.org/abs/2612.13448v1) |

**📝 摘要概括：**

> 在知识型工作中，编辑文档、电子表格和演示文稿是一项日常活动。大型语言模型（LLM）代理显示出提高此类工作生产力的潜力。此前的工作主要集中在特定于应用程序的任务上，例如生成幻灯片和执行电子表格计算。我们公开发布所有资产，网址为 https://github.com/baidu-frontier-research/OfficeRL。

</details>

<details>
<summary><b>10. What Do Extra LLM Calls Buy? A Break-Even Analysis of Voting, Discussion, and Cascades in Financial Numerical QA</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Haoxuan Zhu、Guofeng He、Ruolin Peng、Ziyue Tang、Xuan Zhang 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-08T15:50:18Z |
| **关键词** | `Multi-Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.13402v1](http://arxiv.org/abs/2612.13402v1) |

**📝 摘要概括：**

> 在大型语言模型（LLM）应用中，投票、多代理讨论和先廉价级联会以API成本换取准确性。先前的比较只统计调用次数或token数，或者只针对模型和级联选择计算价格误差，但部署既要支付API调用费用，又要支付修复剩余误差的费用。对于GLM的多数表决和讨论，FinQA的盈亏平衡增益（0.14-0.65分）小于两个数据集中的估计最小可检测效应……

</details>

<details>
<summary><b>11. Ambient Scribing as a Contrast Agent for Clinical Documentation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Naren Akash、Ratna Kumar Natta、Shriti Raj、Mohit Jain、Gaurav Mojasia 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-08T15:24:09Z |
| **关键词** | `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.13360v1](http://arxiv.org/abs/2612.13360v1) |

**📝 摘要概括：**

> AI环境记录员将医生与患者之间的对话转录成文字，并从中生成临床记录。对这些系统的研究大多来自美国和欧洲，且重点关注生成的记录。我们讨论了将环境记录员作为记录流程的一部分进行设计和评估的意义，包括支持对话以外的来源、每条陈述的可视化出处以及考虑……的评估。

</details>

<details>
<summary><b>12. The Hegel Machine: Epistemic Recursive Self-Improvement Where the History of Assumptions Is the Theory Itself</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yifan Zhang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS |
| **发布时间** | 2026-12-08T15:15:31Z |
| **关键词** | `LLM Agent` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.13350v1](http://arxiv.org/abs/2612.13350v1) |

**📝 摘要概括：**

> 科学既不会抛弃被证伪的理论而只保留最新的“胜利者”，也不会在每次计算之前都重放原始的实验室记录。当异常现象打破定律时，科学家会缩小其适用范围，保留在仍然适用的情况下旧的方程，并将共同的结构提升为更广泛的概念。

</details>

<details>
<summary><b>13. Execution-Verified Multiagent Pipelines for Natural Language Visualization Code Generation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Arian Yavari、Christian Gagné、Jiayi Hong |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-08T15:03:10Z |
| **关键词** | `Code Generation` |
| **原文链接** | [http://arxiv.org/abs/2612.13330v1](http://arxiv.org/abs/2612.13330v1) |

**📝 摘要概括：**

> 自然语言可视化 (NL2Vis) 系统越来越多地通过生成图表代码来响应请求，但生成的代码并不总是能够运行，而能够运行的代码也可能绘制出错误的图表。我们提出了一种多智能体 NL2Vis 框架，将执行视为交付合同：我们仅在代码运行并生成图表后才返回代码。执行验证保证的是交付，而不是正确性，这使得渲染图表验证成为……

</details>

<details>
<summary><b>14. When Does Evaluation-Policy Self-Rewriting Pay Off? Scheduling Dominance, Structural-Prior Erosion, and Guarded Code Adaptation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Hanrui Wang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-08T14:17:28Z |
| **关键词** | `RAG` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.13251v1](http://arxiv.org/abs/2612.13251v1) |

**📝 摘要概括：**

> 自我改进型智能体越来越多地不仅重写候选解决方案，还重写在异构体系中分配稀缺测试预算的评估策略。评估策略的自我重写是否能弥补其元开销，目前尚不清楚。当紧密子覆盖率（40% 覆盖率）与正交漂移（$ρ= -0.47$）、多轮摊销（$T \ge 2$）和主机掩蔽相一致时，受保护的代码钩子会转为正净收益，从而优于……

</details>

<details>
<summary><b>15. Evidence-State-Guided LLM Agent for Planetary Gear Fault Diagnosis</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shunan Luo、Wanqiang Liu、Yinbo Wang、He Dai、Xinhua Long |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS |
| **发布时间** | 2026-12-08T14:10:41Z |
| **关键词** | `LLM Agent` · `Planning` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.13230v1](http://arxiv.org/abs/2612.13230v1) |

**📝 摘要概括：**

> 行星齿轮故障诊断需要多种信号处理工具和物理解释，以将复杂的振动特征与齿轮运动学和故障机理联系起来。此类研究通常需要专家来选择分析方法，并将分析结果整合到诊断判断中。代码和具有代表性的调查报告可查阅 https://github.com/AnziiLuo/PlanetGearDiag-Agent。

</details>

<details>
<summary><b>16. EnMem: Experience as Intuitive Encoder Memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tianyi Li、Wenxuan Dong、Nan Wang、Donger Luo、Xinyun Zhang 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NTU、TRI |
| **发布时间** | 2026-12-08T14:04:21Z |
| **关键词** | `LLM Agent` · `RAG` · `Fine-tuning` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.13219v1](http://arxiv.org/abs/2612.13219v1) |

**📝 摘要概括：**

> LLM 代理可以检索规则或查询生成式记忆模型，但仍然缺乏对实时行动的快速、内化的直觉。当规则有条件地发生变化时，仅仅将经验训练成权重是行不通的：旧习惯很难抹去，而持续更新则会导致过度自信或不稳定。73.0%/78.4% Top-1），并将闭环Calibre优化加快10轮，失败率降低40%，渐近地与78个特征的GBDT相匹配。

</details>

<details>
<summary><b>17. GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xin Long、Yue Cao、Ziyue Zhang、Guanqiu Guo、Chuan Yan 等（共 9 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-08T13:46:56Z |
| **关键词** | `Planning` · `Benchmark` · `Simulation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.13192v1](http://arxiv.org/abs/2612.13192v1) |

**📝 摘要概括：**

> 许多操作任务都依赖于机器人已无法再看到的事物，例如不透明箱子内已有多少个积木、刚才哪个立方体被高亮显示，或者某个物体是被机器人还是被人类移动的。视觉-语言-动作策略作用于当前视野中的内容，一旦视野不再能反映全部情况，这些策略就会失效。现有的记忆以文本、关键帧或预测图像的形式保存，这使得很难判断……

</details>

<details>
<summary><b>18. Auditing the Value of Replay Preferences for Tool Routing in Language Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yunhe Li、Mengzhe Ruan、Hao Shi、Linqi Song |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、NUS |
| **发布时间** | 2026-12-08T13:20:21Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.13153v1](http://arxiv.org/abs/2612.13153v1) |

**📝 摘要概括：**

> Replay 可以比较两个路由器提出的工具调用，而语言代理仅观察其执行的调用的实时结果。即使回放总体上正确地对路由器进行了排名，遵循回放也可能降低任务的成功率。第一个行动增加了对替代方案更有可能成功的状态的访问，从而导致净损失。

</details>

<details>
<summary><b>19. Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yicheng Tao、Jun Araki、Lukas Lange |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-08T13:18:06Z |
| **关键词** | `Agentic` · `RAG` · `Retrieval` |
| **原文链接** | [http://arxiv.org/abs/2612.13150v1](http://arxiv.org/abs/2612.13150v1) |

**📝 摘要概括：**

> 软件问题定位对于修复漏洞至关重要，而编码代理正日益能够通过迭代式代码仓库搜索和代码检查来执行这项任务。传统的代码检索增强生成（RAG）必须为每个代码仓库建立索引，并在代码发生变化时更新索引，这会带来大量开销。这些结果表明，轨迹感知型排名通过减少不相关和……使 grep 更有效、更经济。

</details>

<details>
<summary><b>20. WebLinker: State-Transition Graph Guided Trajectory Synthesis for Autonomous Web Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Maosheng Qin、Xinyu Hu、Jinglei Chen、Jiexiang Wang、Sheng Guo 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-08T12:37:51Z |
| **关键词** | `Benchmark` · `Web Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.13085v1](http://arxiv.org/abs/2612.13085v1) |

**📝 摘要概括：**

> 大型语言模型（LLM）提升了 Web 代理处理复杂任务的能力。然而，在动态 Web 环境中训练这些代理仍面临一个关键瓶颈，那就是如何获取高质量的可扩展轨迹数据。代码已在 https://github.com/QMMMS/WebLinker 发布。

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-11-01 | 0 篇 | [2026-11-01.md](daily/2026-11-01.md) |
| 2026-10-31 | 17 篇 | [2026-10-31.md](daily/2026-10-31.md) |
| 2026-10-30 | 0 篇 | [2026-10-30.md](daily/2026-10-30.md) |
| 2026-10-29 | 20 篇 | [2026-10-29.md](daily/2026-10-29.md) |
| 2026-10-28 | 20 篇 | [2026-10-28.md](daily/2026-10-28.md) |
| 2026-10-27 | 0 篇 | [2026-10-27.md](daily/2026-10-27.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-09 06:25 UTC*
