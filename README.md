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

## 📅 今日论文 — 2026-12-24　　[→ 查看完整报告](daily/2026-12-24.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-24 02:18 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World M…](http://arxiv.org/abs/2612.38306v1) | 机器人使用型智能体让现成的语言模型智能体通过软件来操作机器人，无需机器人数据，也无需训练。然而，编码Agent的许多能力都归功于其环境：代码库保存了它所学到的内容，测试则在更改发布之前对其进行检查。在… | TRI | Guangyang Wu |
| 2 | [Capabilities of Gemini 4 in Medicine](http://arxiv.org/abs/2612.38225v1) | 医疗人工智能已从研究试点阶段进入常规临床应用阶段，但有关其在现实世界中的工作流程表现、临床安全性和可扩展效率的证据却滞后于此。评估必须超越静态的纯文本基准，以测试从电子健康记录（EHR）中检索和综合信… | CAS、TRI | Samuel Schmidgall |
| 3 | [Self-Taught Policy Improvement for Vision-Language Game Agen…](http://arxiv.org/abs/2612.38204v1) | 视觉-语言模型（VLM）在视觉问答（QA）方面取得了出色的表现，但它们无法直接从原始像素玩游戏。这一差距源于一个根本性的不匹配：VLM 预训练以基于图像的问答为中心，而玩游戏则需要生成有目标导向的行动… | MIT、TRI | Zhengcheng Wang |
| 4 | [Vivid Memories: Fine-Grained Trajectory Memory For On-Policy…](http://arxiv.org/abs/2612.38171v1) | 智能体可以在同一次 rollout 中犯错并纠正错误，但共享 rollout 优势会让这两个动作获得相同的奖励。将 rollout 压缩为一种技能也可能掩盖区分这两个决策的情形。在评估时，经过训练的策… | Mila、TRI | Seongyun Lee |
| 5 | [Learning Agentic Vision-Language Game Agents from Trajectory…](http://arxiv.org/abs/2612.38157v1) | 视觉-语言游戏智能体通常通过监督式微调（SFT）方式进行训练，以根据游戏演示预测下一个动作。虽然这种训练方法对于学习短期行为很有效，但它没有充分利用轨迹中已有的过程结构，包括计划如何在多个步骤中持续存… | TRI | Jiahao Wu |
| 6 | [Verifiable Disclosure Necessity for Tool-Using Agents via Ze…](http://arxiv.org/abs/2612.38128v1) | 大型语言模型（LLM）代理决定用户的哪些私有属性流向哪个工具以及出于何种目的。当代理因推理错误、幻觉依赖关系或对抗性工具元数据而过度请求时，用户无法验证该披露是否必要，而直接检查则会暴露提供商的专有工… | MIT、CAS | Mohammad M Maheri |
| 7 | [SkillSpector: A Pre-Publication Security Control for Agent S…](http://arxiv.org/abs/2612.38115v1) | 代理技能以一种可以在推理时被发现和加载的形式，为大型语言模型（LLM）代理封装程序性知识。它们让代理无需重新训练即可获得特定领域的工作流，但也创造了一个新的软件供应链面：一种技能可能结合了自然语言指令… | MIT、TRI | Nir Paz |
| 8 | [maPO-Exec: An Execution Ontology for Efficient Multi-Agent P…](http://arxiv.org/abs/2612.38064v1) | 多机器人系统的计划是使用机器人和环境的理想化模型计算得出的，但它们是由物理机器人执行的，这些机器人会在动态环境中以不同的速度转向和行驶，有时还会出现故障。当机器人出现故障时，团队必须找出问题所在，并在… | CAS | Bharath Muppasani |
| 9 | [SMASH: Structured Memory from Agent Session Hypergraphs](http://arxiv.org/abs/2612.38062v1) | 大型语言模型（LLM）代理越来越依赖过往经验来指导当前决策，但关键的先前观察结果可能难以检索，且后续变化可能会使先前的条件失效。代理交互日志为这两个挑战提供了自然的结构。在依赖关系强制执行方面，闭包保… | TRI | Yi Lin |
| 10 | [AgentBridged Sandbox: Multi-Agent Isolation for Secure AI Wo…](http://arxiv.org/abs/2612.38059v1) | 容器化限制了AI代理的执行位置，但其本身并不能防止对在其环境中合法可用的文件、凭证或网络访问的滥用。最近有关涉及Hugging Face的协调式AI代理活动的报道凸显了这样一个事实：不仅需要考虑由单个… | NVIDIA、MIT | Leo de Castro |
| 11 | [BG-AGT: Natural Language Driven Agentic Orchestration for En…](http://arxiv.org/abs/2612.38052v1) | 分析细菌基因组学数据是一项具有挑战性的任务，需要具备计算专业知识，因为分析工具必须串联起来，并且每个工具都有其自身的依赖项和格式。现代大型语言模型（LLM）系统有潜力承担这项任务，但大多数基于LLM的… | CAS、TRI | Amlan Audri |
| 12 | [Are Multiple AI Agents Smarter than One? Benchmarking Multi-…](http://arxiv.org/abs/2612.38051v1) | 多智能体系统（MAS）将大语言模型（LLM）智能体结合在求解器和评判者等角色中，是让LLM在科学研究中更具能力的一种流行方式，但它们是否优于单一推理模型，以及需要付出什么代价，仍是一个悬而未决的问题。… | HIT、CAS | Andrius Tamošiūnas |
| 13 | [Social Lens: Simulating and Benchmarking the Social Behavior…](http://arxiv.org/abs/2612.38043v1) | 随着人工智能体之间日益频繁地相互作用，在部署之前了解它们的社会行为变得至关重要。这对安全和保障至关重要：一个听信虚假言论的模型可能被操纵，而一个善于说服或欺骗的模型则可能操纵他人。我们发布了平台、指标… | TRI | Rishabh Patil |
| 14 | [Vary the Statement, Not the Attempt: Maximizing Software Eng…](http://arxiv.org/abs/2612.38031v1) | 软件工程代理的训练方式是将教师模型提炼成学生模型。教师针对隐藏测试所检查的可执行任务生成 rollout，其成功的 rollout 将成为学生的训练示例。因此，通过改变问题陈述而不是对同一个问题陈述进… | MIT | Youssef Esseddiq Ouatiti |
| 15 | [RushHour: A Recovery Framework and Correctness Benchmark for…](http://arxiv.org/abs/2612.38027v1) | 编码代理可以自主诊断、修复和重新启动失败的科学工作流。然而，经过修复后成功完成的工作流可能并不正确；它可能不再执行预期的实验，不再在其资源分配范围内执行，或者不再遵守站点和用户政策。我们的结果表明，自… | CAS、TRI | Haochen Pan |
| 16 | [Small Language Models as Autonomous Operational Agents](http://arxiv.org/abs/2612.38017v1) | 小型语言模型通常被用作代理系统中的执行器：它们调用工具、遵循程序，并将所有难题交给前沿模型处理。我们探讨了80亿参数模型是否可以在生产事件响应管道中承担\emph{规划}角色，针对的是公共预训练语料库… | MIT、CAS | Ahmed Elmokashfi |
| 17 | [Where Does the Error Live? A Three-Level Framework for Evalu…](http://arxiv.org/abs/2612.38007v1) | 在医疗分诊、事件响应、安全运营等领域，在不确定性条件下提供建议的代理会生成一些输出，其正确性只有在人类解决该个案时才会显现出来。我们提出了一个利用这种结构的三级评估框架：作为正常操作的副产品生成的解决… | HIT、CAS | Ahmed Elmokashfi |
| 18 | [Glass-Box Your Compaction: Explaining and Controlling AgentW…](http://arxiv.org/abs/2612.37982v1) | 现有的针对智能体的上下文压缩方法会删除或重组交互历史记录，以降低计算成本，同时尽可能保持任务的成功率。然而，这些方法主要通过上下文长度和任务成功率来评估，而没有明确描述信息的保留、删除和合并。以对象为… | MIT、TRI | Bofeng Cao |
| 19 | [Deep Reinforcement Learning for Planetary Exploration: Deplo…](http://arxiv.org/abs/2612.37969v1) | 土卫六的大气层稠密，水文循环以甲烷为基础，这使得这颗土星最大的卫星成为一个重要的探索目标。然而，浓密的霾层遮挡了它的表面，直到下降到最后几公里才显露出来，因此无法提前进行部署规划。传统任务仅限于单点或… | MIT、TRI | Francisco J. Parrado-García |
| 20 | [Beyond a Single Agent: Information-Flow Control Against Prom…](http://arxiv.org/abs/2612.37946v1) | 在基于大语言模型（LLM）的多智能体系统中，经过深入研究的提示注入问题会变得更加严重，因为单个注入的有效载荷可以通过常规的智能体间消息传播。这种现象被称为提示感染。在三个开放权重模型中，MASIF 将… | MIT、HIT | Marlena Flüh |

### 论文详情

<details>
<summary><b>1. WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Guangyang Wu、Zhibin Qin、Wenting Luan、Xiufeng Song、Wenzhen Li 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-23T04:36:09Z |
| **关键词** | `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.38306v1](http://arxiv.org/abs/2612.38306v1) |

**📝 摘要概括：**

> 机器人使用型智能体让现成的语言模型智能体通过软件来操作机器人，无需机器人数据，也无需训练。然而，编码Agent的许多能力都归功于其环境：代码库保存了它所学到的内容，测试则在更改发布之前对其进行检查。在真正的双臂机器人上，同样的系统在三项多阶段任务中，无需人工干预就完成了 12 次试验中的 8 次，而此前表现最佳的机器人使用……则完成了 5 次。

</details>

<details>
<summary><b>2. Capabilities of Gemini 4 in Medicine</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Samuel Schmidgall、Valentin Liévin、Lin Yang、Ningren Han、Anil Palepu 等（共 106 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-23T03:13:58Z |
| **关键词** | `Multi-Agent` · `Agentic` · `Reasoning` · `Planning` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.38225v1](http://arxiv.org/abs/2612.38225v1) |

**📝 摘要概括：**

> 医疗人工智能已从研究试点阶段进入常规临床应用阶段，但有关其在现实世界中的工作流程表现、临床安全性和可扩展效率的证据却滞后于此。评估必须超越静态的纯文本基准，以测试从电子健康记录（EHR）中检索和综合信息、多模态和代理推理、患者与护理团队的互动以及临床软件的操作。这些发现共同标志着一个基础性的……

</details>

<details>
<summary><b>3. Self-Taught Policy Improvement for Vision-Language Game Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zhengcheng Wang、Jiahao Wu、Ka Yiu Lee、Xianliang Wang、Wenhao Yu 等（共 14 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-23T02:51:14Z |
| **关键词** | `Reasoning` · `Reinforcement Learning` |
| **原文链接** | [http://arxiv.org/abs/2612.38204v1](http://arxiv.org/abs/2612.38204v1) |

**📝 摘要概括：**

> 视觉-语言模型（VLM）在视觉问答（QA）方面取得了出色的表现，但它们无法直接从原始像素玩游戏。这一差距源于一个根本性的不匹配：VLM 预训练以基于图像的问答为中心，而玩游戏则需要生成有目标导向的行动，这远远超出了预训练分布的范围。在 ProcGen-bigfish、MiniHack 和 Crafter 上进行的广泛实验表明，我们的……

</details>

<details>
<summary><b>4. Vivid Memories: Fine-Grained Trajectory Memory For On-Policy Agent Self-Distillation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Seongyun Lee、Minju Seo |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Mila、TRI |
| **发布时间** | 2026-12-23T02:14:54Z |
| **关键词** | `Retrieval` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.38171v1](http://arxiv.org/abs/2612.38171v1) |

**📝 摘要概括：**

> 智能体可以在同一次 rollout 中犯错并纠正错误，但共享 rollout 优势会让这两个动作获得相同的奖励。将 rollout 压缩为一种技能也可能掩盖区分这两个决策的情形。在评估时，经过训练的策略无需检索或裁判即可采取行动。

</details>

<details>
<summary><b>5. Learning Agentic Vision-Language Game Agents from Trajectory-Derived Supervision</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jiahao Wu、Zhengcheng Wang、Xianliang Wang、Wei Qiu、Wentao Zhou 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-23T01:55:43Z |
| **关键词** | `Agentic` · `Fine-tuning` |
| **原文链接** | [http://arxiv.org/abs/2612.38157v1](http://arxiv.org/abs/2612.38157v1) |

**📝 摘要概括：**

> 视觉-语言游戏智能体通常通过监督式微调（SFT）方式进行训练，以根据游戏演示预测下一个动作。虽然这种训练方法对于学习短期行为很有效，但它没有充分利用轨迹中已有的过程结构，包括计划如何在多个步骤中持续存在、如何在计划下执行行动，以及执行结果如何发出需要新计划的信号。在 Tetr…

</details>

<details>
<summary><b>6. Verifiable Disclosure Necessity for Tool-Using Agents via Zero-Knowledge Proofs</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Mohammad M Maheri、Alberto Centelles Hidalgo、Hamed Haddadi、Alex Davidson |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、TRI |
| **发布时间** | 2026-12-23T01:19:28Z |
| **关键词** | `Reasoning` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.38128v1](http://arxiv.org/abs/2612.38128v1) |

**📝 摘要概括：**

> 大型语言模型（LLM）代理决定用户的哪些私有属性流向哪个工具以及出于何种目的。当代理因推理错误、幻觉依赖关系或对抗性工具元数据而过度请求时，用户无法验证该披露是否必要，而直接检查则会暴露提供商的专有工作流程。在 UltraTool 上，所评估的请求重写攻击不会导致有害隐私的过度请求……

</details>

<details>
<summary><b>7. SkillSpector: A Pre-Publication Security Control for Agent Skills</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Nir Paz、Keshav Pradeep、Narendran Raghavan、Ashley Nikirk、Yashraj Basavaraj Patil 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-23T01:04:20Z |
| **关键词** | `Agentic` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.38115v1](http://arxiv.org/abs/2612.38115v1) |

**📝 摘要概括：**

> 代理技能以一种可以在推理时被发现和加载的形式，为大型语言模型（LLM）代理封装程序性知识。它们让代理无需重新训练即可获得特定领域的工作流，但也创造了一个新的软件供应链面：一种技能可能结合了自然语言指令、激活元数据、权限声明、依赖项和可执行的辅助代码。目标是使技能风险可视化，……

</details>

<details>
<summary><b>8. maPO-Exec: An Execution Ontology for Efficient Multi-Agent Plan Execution and Fault Diagnosis</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Bharath Muppasani、Biplav Srivastava、Vignesh Narayanan |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-22T23:47:23Z |
| **关键词** | `Multi-Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.38064v1](http://arxiv.org/abs/2612.38064v1) |

**📝 摘要概括：**

> 多机器人系统的计划是使用机器人和环境的理想化模型计算得出的，但它们是由物理机器人执行的，这些机器人会在动态环境中以不同的速度转向和行驶，有时还会出现故障。当机器人出现故障时，团队必须找出问题所在，并在出现新的、未考虑到的障碍时在线修复其计划。这些结果表明，结构化的执行记录不仅记录了供审查的运行过程，还……

</details>

<details>
<summary><b>9. SMASH: Structured Memory from Agent Session Hypergraphs</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yi Lin、Guanye Li、Hanyuan Zhu、Kuai Fang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-22T23:44:50Z |
| **关键词** | `Planning` · `RAG` · `Benchmark` · `Simulation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.38062v1](http://arxiv.org/abs/2612.38062v1) |

**📝 摘要概括：**

> 大型语言模型（LLM）代理越来越依赖过往经验来指导当前决策，但关键的先前观察结果可能难以检索，且后续变化可能会使先前的条件失效。代理交互日志为这两个挑战提供了自然的结构。在依赖关系强制执行方面，闭包保留将 MEME v1.1 的准确率从行级存储的 50.73% 提高到 88.45%，任务范围的保护将不安全写入从 25/… 减少到……

</details>

<details>
<summary><b>10. AgentBridged Sandbox: Multi-Agent Isolation for Secure AI Workflows</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Leo de Castro、Yue Guo、Harish Karthikeyan、Antigoni Polychroniadou、Sumitra Ganesh |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NVIDIA、MIT、HIT |
| **发布时间** | 2026-12-22T23:39:17Z |
| **关键词** | `Multi-Agent` · `AI Agent` · `Evaluation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.38059v1](http://arxiv.org/abs/2612.38059v1) |

**📝 摘要概括：**

> 容器化限制了AI代理的执行位置，但其本身并不能防止对在其环境中合法可用的文件、凭证或网络访问的滥用。最近有关涉及Hugging Face的协调式AI代理活动的报道凸显了这样一个事实：不仅需要考虑由单个代理带来的风险，还需要考虑由代理之间的互动带来的风险。我们描述了架构及其安全边界，并报告了测试……

</details>

<details>
<summary><b>11. BG-AGT: Natural Language Driven Agentic Orchestration for End to End Bacterial Comparative Genomics</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Amlan Audri、Sakib Abrar Hossain、Md. Shaheenur Islam Sumon、Maqsud Hossain、Susu M. Zughaier 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-22T23:27:03Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.38052v1](http://arxiv.org/abs/2612.38052v1) |

**📝 摘要概括：**

> 分析细菌基因组学数据是一项具有挑战性的任务，需要具备计算专业知识，因为分析工具必须串联起来，并且每个工具都有其自身的依赖项和格式。现代大型语言模型（LLM）系统有潜力承担这项任务，但大多数基于LLM的代理会动态生成分析代码，因此相同的请求可能会产生不同的计算结果。没有一个模型更改了命令、参数或依赖项，因此错误……

</details>

<details>
<summary><b>12. Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Andrius Tamošiūnas |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、CAS、NTU |
| **发布时间** | 2026-12-22T23:25:11Z |
| **关键词** | `Multi-Agent` · `AI Agent` · `Reasoning` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.38051v1](http://arxiv.org/abs/2612.38051v1) |

**📝 摘要概括：**

> 多智能体系统（MAS）将大语言模型（LLM）智能体结合在求解器和评判者等角色中，是让LLM在科学研究中更具能力的一种流行方式，但它们是否优于单一推理模型，以及需要付出什么代价，仍是一个悬而未决的问题。我们推出了 MAS-Babel，这是一个包含常见多智能体架构的开源库，并使用它在理论物理（量子场……）的基准测试中将多智能体系统与单智能体模型进行比较。

</details>

<details>
<summary><b>13. Social Lens: Simulating and Benchmarking the Social Behavior of Language Models in Social Deduction Games</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Rishabh Patil、Nitesh Sarode、Pritish Uplavikar、Shubham Chakrawar |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-22T23:19:03Z |
| **关键词** | `AI Agent` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.38043v1](http://arxiv.org/abs/2612.38043v1) |

**📝 摘要概括：**

> 随着人工智能体之间日益频繁地相互作用，在部署之前了解它们的社会行为变得至关重要。这对安全和保障至关重要：一个听信虚假言论的模型可能被操纵，而一个善于说服或欺骗的模型则可能操纵他人。我们发布了平台、指标和所有游戏记录。

</details>

<details>
<summary><b>14. Vary the Statement, Not the Attempt: Maximizing Software Engineering Agent Distillation via Statement Portfolios</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Youssef Esseddiq Ouatiti、Yihao Chen、Boyuan Chen、Shaowei Wang、Ahmed E. Hassan |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-22T23:06:14Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.38031v1](http://arxiv.org/abs/2612.38031v1) |

**📝 摘要概括：**

> 软件工程代理的训练方式是将教师模型提炼成学生模型。教师针对隐藏测试所检查的可执行任务生成 rollout，其成功的 rollout 将成为学生的训练示例。因此，通过改变问题陈述而不是对同一个问题陈述进行重复采样，培训团队可以在同样的教师预算下获得更多收益。

</details>

<details>
<summary><b>15. RushHour: A Recovery Framework and Correctness Benchmark for LLM-Based Repair of HPC Workflows</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Haochen Pan、Ryan Chard、Song Young Oh、Suman Raj、Hai Duc Nguyen 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-22T22:59:46Z |
| **关键词** | `Benchmark` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.38027v1](http://arxiv.org/abs/2612.38027v1) |

**📝 摘要概括：**

> 编码代理可以自主诊断、修复和重新启动失败的科学工作流。然而，经过修复后成功完成的工作流可能并不正确；它可能不再执行预期的实验，不再在其资源分配范围内执行，或者不再遵守站点和用户政策。我们的结果表明，自主工作流恢复可以通过限制代理功能来受益，同时提供明确的故障上下文和……

</details>

<details>
<summary><b>16. Small Language Models as Autonomous Operational Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ahmed Elmokashfi、Usama Ahmed |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、TRI |
| **发布时间** | 2026-12-22T22:48:15Z |
| **关键词** | `Agentic` · `Planning` · `Reinforcement Learning` · `Retrieval` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.38017v1](http://arxiv.org/abs/2612.38017v1) |

**📝 摘要概括：**

> 小型语言模型通常被用作代理系统中的执行器：它们调用工具、遵循程序，并将所有难题交给前沿模型处理。我们探讨了80亿参数模型是否可以在生产事件响应管道中承担\emph{规划}角色，针对的是公共预训练语料库中不存在的领域。我们的运行稳定在 ${\sim}0.10$ 的KL散度，且未出现退化。

</details>

<details>
<summary><b>17. Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ahmed Elmokashfi、Stefano Costanzo |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、CAS、TRI |
| **发布时间** | 2026-12-22T22:35:13Z |
| **关键词** | `Multi-Agent` · `Reasoning` · `Evaluation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.38007v1](http://arxiv.org/abs/2612.38007v1) |

**📝 摘要概括：**

> 在医疗分诊、事件响应、安全运营等领域，在不确定性条件下提供建议的代理会生成一些输出，其正确性只有在人类解决该个案时才会显现出来。我们提出了一个利用这种结构的三级评估框架：作为正常操作的副产品生成的解决记录充当免费的“地表真值”，无需进行标注工作。在所有三个级别上，随着问题变得……，一致性都会下降。

</details>

<details>
<summary><b>18. Glass-Box Your Compaction: Explaining and Controlling AgentWorking Memory with Graph Edits</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Bofeng Cao、Ruqi Yang、Jiatong Yan、Li Lucy、Shixiao Liang 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-22T22:03:40Z |
| **关键词** | `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.37982v1](http://arxiv.org/abs/2612.37982v1) |

**📝 摘要概括：**

> 现有的针对智能体的上下文压缩方法会删除或重组交互历史记录，以降低计算成本，同时尽可能保持任务的成功率。然而，这些方法主要通过上下文长度和任务成功率来评估，而没有明确描述信息的保留、删除和合并。以对象为中心的策略与 Identity 的 25 次成功相匹配，而以状态为中心的策略实现了 27 次成功。

</details>

<details>
<summary><b>19. Deep Reinforcement Learning for Planetary Exploration: Deploying IoT Networks During Descent to Titan</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Francisco J. Parrado-García、Javier Vales-Alonso |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-22T21:49:20Z |
| **关键词** | `Planning` · `Reinforcement Learning` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.37969v1](http://arxiv.org/abs/2612.37969v1) |

**📝 摘要概括：**

> 土卫六的大气层稠密，水文循环以甲烷为基础，这使得这颗土星最大的卫星成为一个重要的探索目标。然而，浓密的霾层遮挡了它的表面，直到下降到最后几公里才显露出来，因此无法提前进行部署规划。传统任务仅限于单点或顺序探索，无法实现研究空间分布、随时间变化的过程所需的同步大范围原位覆盖。相比之下，DreamerV3 是一款……

</details>

<details>
<summary><b>20. Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Marlena Flüh、Tolga Erdönmez、Johannes Lohmöller、Soo-Yon Kim、Sandra Geisler 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT、TRI |
| **发布时间** | 2026-12-22T21:24:51Z |
| **关键词** | `Multi-Agent` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.37946v1](http://arxiv.org/abs/2612.37946v1) |

**📝 摘要概括：**

> 在基于大语言模型（LLM）的多智能体系统中，经过深入研究的提示注入问题会变得更加严重，因为单个注入的有效载荷可以通过常规的智能体间消息传播。这种现象被称为提示感染。在三个开放权重模型中，MASIF 将攻击成功率降至最多 0.6%，如果再增加一条每个工具的参数规则，则可降至零。

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-12-03 | 0 篇 | [2026-12-03.md](daily/2026-12-03.md) |
| 2026-12-02 | 20 篇 | [2026-12-02.md](daily/2026-12-02.md) |
| 2026-12-01 | 20 篇 | [2026-12-01.md](daily/2026-12-01.md) |
| 2026-11-30 | 0 篇 | [2026-11-30.md](daily/2026-11-30.md) |
| 2026-11-29 | 0 篇 | [2026-11-29.md](daily/2026-11-29.md) |
| 2026-11-28 | 0 篇 | [2026-11-28.md](daily/2026-11-28.md) |
| 2026-11-27 | 14 篇 | [2026-11-27.md](daily/2026-11-27.md) |
| 2026-11-26 | 20 篇 | [2026-11-26.md](daily/2026-11-26.md) |
| 2026-11-25 | 20 篇 | [2026-11-25.md](daily/2026-11-25.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-24 02:18 UTC*
