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

## 📅 今日论文 — 2027-01-01　　[→ 查看完整报告](daily/2027-01-01.md)

> 共筛选出 **20** 篇论文 | 更新于 2027-01-01 02:26 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [SMART: Verifiable LLM-Agent Calculations for Interacting Ele…](http://arxiv.org/abs/2612.49673v1) | 对竞争性电子相的系统性研究通常需要跨多种多体哈密顿量对数值实现进行适配和验证。大型语言模型代理为自动化这些任务提供了一条有希望的途径，但即使是运行到完成并收敛的计算，也可能解决错误的物理问题。通过对5… | CAS、NTU | Wangqian Miao |
| 2 | [Progress-Aware Action Generation and Selection for Web Agent…](http://arxiv.org/abs/2612.49652v1) | 尽管大型语言模型近来取得了进展，但最先进的Web代理仍存在高失败率，并且在各种Web环境中的表现仍落后于人类。我们认为，这一局限性是由于贪婪推理缺乏对任务进度的明确认识，即哪些关键步骤已完成，哪些步骤… | MIT、TRI | Joonhyun Jeong |
| 3 | [The System--Specification Alignment Problem: Forming, Assess…](http://arxiv.org/abs/2612.49639v1) | 人工智能体通过形成它的整个系统来获得能力，而这种能力的证据也取决于同一个系统。我们将系统-规范对齐问题（SSAP）作为一个建设性的设计问题来介绍：给定一个预期能力以及必须具备该能力所处的条件，设计并迭… | MIT | Kobe Knowles |
| 4 | [PanAgretti: A Panel-Scale Computing Substrate for Agentic AI…](http://arxiv.org/abs/2612.49614v1) | 代理式大语言模型 (LLM) 服务需要不断增加模型权重和持久会话状态的容量，同时保持较低的响应延迟。要满足这些需求，既需要更大的集成规模，也需要跨越这一规模的高效通信。与基于NVLink的系统相比，P… | HIT | Tianqi Zhang |
| 5 | [Information-Constrained Memory Evolution for Self-Improving …](http://arxiv.org/abs/2612.49604v1) | 外部记忆有助于语言代理通过经验来提升能力，而无需重新训练其行为模型，但看似有用的经验教训可能会损害决策，重复的反馈则可能导致过拟合。我们的目标是学习能够提升任务性能的记忆编辑方法，同时控制编辑器从重复… | MIT、TRI | Yiyi Lu |
| 6 | [SAGEflex: A Platform for Scalable Agent-based Grid-Edge Flex…](http://arxiv.org/abs/2612.49421v1) | 为了适应不断增长的可变性可再生能源发电和电力需求，同时避免耗时且资本密集型的电网加固，协调正在接入电网的数百万台灵活的网边设备至关重要。这项工作必须在高不确定性和非线性、非凸交流电 (AC) 潮流约束… | NVIDIA、TRI | Yihong Zhou |
| 7 | [Qualified to audit: A multi-aspect human--agent framework fo…](http://arxiv.org/abs/2612.49412v1) | 人工智能（AI）负责规划维护和检查基础设施，但工程组织无法在每次变更后对AI系统进行可靠的审核。基于大型语言模型（LLM）的代理可以弥补这一缺口，但人们很容易接受有说服力的结果，而漏掉的故障则依然隐而… | MIT、CAS | Phuc Truong Loc Nguyen |
| 8 | [FullStackArena: Evaluating Browser Agents in Dynamic and Tem…](http://arxiv.org/abs/2612.49404v1) | 现有的浏览器使用基准大多假定采用经典的静态 Web 架构。相比之下，当今的 Web 在很大程度上依赖于由异步请求、持久性服务器通信和实时用户交互驱动的动态、有状态和时态行为。在所有 781 项任务中，… | HIT | Jiaheng Lu |
| 9 | [Assayer: Aggressive Compilation, Conservative Release for To…](http://arxiv.org/abs/2612.49335v1) | 在边缘设备上部署使用工具的 LLM 代理意味着每一层都会有有损削减，从控制流和提示到权重、推理、模型和解码器，而这些损失体现在行为上：未请求的写入或错误的接收者对困惑度、吞吐量以及通常的总体准确性来说… | Apple | Agastya Seth |
| 10 | [Model-dependent effects of scientific investigation protocol…](http://arxiv.org/abs/2612.49295v1) | 真菌菌丝体中的重复性电波形可能类似于控制信号或记录伪影。我们利用这种模糊性来测试语言模型智能体在得出结论之前是如何收集证据的。该评分细则衡量的是基准测试中对某项主张的支持程度，并不确定波形的生物学起源… | CAS、TRI | Jaeseok Kim |
| 11 | [Verifiable State-Machine Plans for Small Language Model Agen…](http://arxiv.org/abs/2612.49260v1) | 语言模型代理通常按顺序执行工具调用。每次调用都会附加到上下文中，每次决策都是一次新的出错机会，而且在代理采取行动之前，无法检查其推理过程。最后，我们概述了一个受监管的制造工作流程，其中模型起草程序，代… | MIT、TRI | Ahmed Elsheikh |
| 12 | [An Agent-Native Compliance Database: Verifiable Records, Era…](http://arxiv.org/abs/2612.49247v1) | 在受监管的工作中运行人工智能代理的组织必须自动记录代理所做的事情（《欧盟人工智能法案》第 12 条），保护这些记录免遭篡改和删除（DORA），并应要求删除个人数据（《通用数据保护条例》第 所有脚本和原… | CAS、TRI | Mir Arshad Ali Talpur |
| 13 | [Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchica…](http://arxiv.org/abs/2612.49238v1) | 是否可以在不牺牲零样本迁移的情况下，将紧凑的潜在预测、学习到的运动反射和情景规划解耦？我们使用 OS-JEPA 研究这个问题。OS-JEPA 是一种模块化智能体，仅在空房间中接受 MiniGrid 训… | MIT、TRI | Olivier Sagit |
| 14 | [Can an Embodied Agent Act Now? AuthActBench: A Diagnostic Be…](http://arxiv.org/abs/2612.49213v1) | 当两个外观相同的对象无法区分时，正确的行动取决于委派，而不是取决于图像。如果两者都可以移动，那么智能体可能会在不知道哪个是哪个的情况下采取行动。我们发布了生成器、规范和工具，以及用于零样本评估的测试集… | CAS | Yeseul E. Chang |
| 15 | [Sufficient Conditions for the Identifiability of Exponential…](http://arxiv.org/abs/2612.49199v1) | 对于仅通过感官来感知环境的动物和其他智能体来说，世界上最相关的属性很少能够直接测量。相反，它们必须通过感官输入来发现和追踪。这一结果为理解如何从稀疏且嘈杂的感官观察中学习世界的结构提供了必要的数学基础… | TRI | Maneesh Sahani |
| 16 | [GraphSim: A Library for GNN-based Rigid-Body Physics Predict…](http://arxiv.org/abs/2612.49119v1) | 图神经网络（GNN）模拟器通过将场景编码为相互作用的网格或对象节点的图，并使用消息传递对其进行处理，从而预测接触中刚性物体的运动。这种编码-处理-解码流水线由几种已发布的方法共享，但如果它们有公开的话… | CAS、TRI | Zongyao Yi |
| 17 | [Understanding Hidden-State Structure for Latent Communicatio…](http://arxiv.org/abs/2612.49102v1) | 多智能体LLM的隐性通信方法通常将隐藏状态划分为共享和私有组件，但智能体的内部表征有何不同、共享上下文如何重塑这些表征，以及私有标记的特征是否能捕捉到智能体特有的信息，这些问题仍不清楚。我们在GSM8… | Mila | Weibo Li |
| 18 | [Return to the Rules: Black-Box LLMs Synthesizing Self-Evolvi…](http://arxiv.org/abs/2612.49047v1) | 深度强化学习可以培养出强大的游戏玩家，但这些玩家难以审核或修复，而手工编写的规则虽然可以审核，但却受制于手动编写的复杂性。我们研究了“回归规则”（Return to the Rules），将其作为程序… | MIT、HIT | Chuyu Ma |
| 19 | [LOOM: A General-Purpose Data System Design for Pushing Verif…](http://arxiv.org/abs/2612.48987v1) | 在模型开发过程中，从数据准备和环境搭建到训练和评估，代理越来越多地处理端到端的工程任务。代理可以从执行反馈中学习到什么，取决于我们能够验证什么。我们交付了来自 358 个代码仓库的 1284 个可验证… | MIT、TRI | Weijun Zeng |
| 20 | [Pretraining and Fine-Tuning Behaviour Language Models for Go…](http://arxiv.org/abs/2612.48956v1) | 大型语言模型在下一个标记预测上进行预训练，并通过强化学习进行优化，这一过程并不要求数据是语言。我们将它应用于智能体的行为，并探究由此产生的模型是否能够控制智能体。结果表明，语言模型的训练过程可以转移到… | MIT | Piotr Bednarski |

### 论文详情

<details>
<summary><b>1. SMART: Verifiable LLM-Agent Calculations for Interacting Electrons in Low-Dimensional Materials</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wangqian Miao、Mu-Yang Chen、Kaifa Luo、Yiyang Jiang、Hyeonhu Bae 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、NTU |
| **发布时间** | 2026-12-31T03:20:12Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.49673v1](http://arxiv.org/abs/2612.49673v1) |

**📝 摘要概括：**

> 对竞争性电子相的系统性研究通常需要跨多种多体哈密顿量对数值实现进行适配和验证。大型语言模型代理为自动化这些任务提供了一条有希望的途径，但即使是运行到完成并收敛的计算，也可能解决错误的物理问题。通过对50种莫尔材料的5884个参数点进行自动化哈特里-福克计算，我们确定了……

</details>

<details>
<summary><b>2. Progress-Aware Action Generation and Selection for Web Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Joonhyun Jeong、Gilhyun Nam、Yeonsung Jung、Eunho Yang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-31T03:03:02Z |
| **关键词** | `Reasoning` · `Benchmark` · `Web Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.49652v1](http://arxiv.org/abs/2612.49652v1) |

**📝 摘要概括：**

> 尽管大型语言模型近来取得了进展，但最先进的Web代理仍存在高失败率，并且在各种Web环境中的表现仍落后于人类。我们认为，这一局限性是由于贪婪推理缺乏对任务进度的明确认识，即哪些关键步骤已完成，哪些步骤仍有待完成。代码可在 https://github.com/naver-ai/MAPLE 获取。

</details>

<details>
<summary><b>3. The System--Specification Alignment Problem: Forming, Assessing, and Warranting Competence in Artificial Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Kobe Knowles、Michael Witbrock、Gillian Dobbie |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-31T02:53:00Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.49639v1](http://arxiv.org/abs/2612.49639v1) |

**📝 摘要概括：**

> 人工智能体通过形成它的整个系统来获得能力，而这种能力的证据也取决于同一个系统。我们将系统-规范对齐问题（SSAP）作为一个建设性的设计问题来介绍：给定一个预期能力以及必须具备该能力所处的条件，设计并迭代式地修订整个系统——从环境和学习程序到评估——以便形成……的智能体。

</details>

<details>
<summary><b>4. PanAgretti: A Panel-Scale Computing Substrate for Agentic AI Serving</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tianqi Zhang、Jason Kong、Ryan Baum、Benjamin Scott、Yuyang Wang 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT |
| **发布时间** | 2026-12-31T02:32:17Z |
| **关键词** | `Agentic` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.49614v1](http://arxiv.org/abs/2612.49614v1) |

**📝 摘要概括：**

> 代理式大语言模型 (LLM) 服务需要不断增加模型权重和持久会话状态的容量，同时保持较低的响应延迟。要满足这些需求，既需要更大的集成规模，也需要跨越这一规模的高效通信。与基于NVLink的系统相比，PanAgretti的解码速度提高了高达$7.7\times$ ；与晶圆级硅中介层系统相比，解码速度提高了$2.3\times$。

</details>

<details>
<summary><b>5. Information-Constrained Memory Evolution for Self-Improving Language Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yiyi Lu、Jiayi Qiu、Wanru Shao、Ruihan Zhu、Saisai Hu 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-31T02:25:22Z |
| **关键词** | `RAG` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.49604v1](http://arxiv.org/abs/2612.49604v1) |

**📝 摘要概括：**

> 外部记忆有助于语言代理通过经验来提升能力，而无需重新训练其行为模型，但看似有用的经验教训可能会损害决策，重复的反馈则可能导致过拟合。我们的目标是学习能够提升任务性能的记忆编辑方法，同时控制编辑器从重复使用的反馈任务中接收的信息量。通过将反馈能力与最终记忆库对性能的预期高估上限挂钩……

</details>

<details>
<summary><b>6. SAGEflex: A Platform for Scalable Agent-based Grid-Edge Flexibility</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yihong Zhou、Dylan Cope、Hongtai Zeng、Abhishek Dasgupta、James Briant 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NVIDIA、TRI |
| **发布时间** | 2026-12-30T22:22:34Z |
| **关键词** | `Multi-Agent` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.49421v1](http://arxiv.org/abs/2612.49421v1) |

**📝 摘要概括：**

> 为了适应不断增长的可变性可再生能源发电和电力需求，同时避免耗时且资本密集型的电网加固，协调正在接入电网的数百万台灵活的网边设备至关重要。这项工作必须在高不确定性和非线性、非凸交流电 (AC) 潮流约束条件下进行。使用四块 GH200 GPU，SAGEflex 在 614,40… 内训练了 1,020,000 个不共享参数的智能体。

</details>

<details>
<summary><b>7. Qualified to audit: A multi-aspect human--agent framework for trustworthy artificial intelligence in engineering systems</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Phuc Truong Loc Nguyen、Truong Thanh Hung Nguyen、Nguyen Truong Toan To、Hung Cao |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS |
| **发布时间** | 2026-12-30T22:15:45Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.49412v1](http://arxiv.org/abs/2612.49412v1) |

**📝 摘要概括：**

> 人工智能（AI）负责规划维护和检查基础设施，但工程组织无法在每次变更后对AI系统进行可靠的审核。基于大型语言模型（LLM）的代理可以弥补这一缺口，但人们很容易接受有说服力的结果，而漏掉的故障则依然隐而不见。资质决定了代理可以独自做什么，而人类工程师则保留操作决策权。

</details>

<details>
<summary><b>8. FullStackArena: Evaluating Browser Agents in Dynamic and Temporally Evolving Full-Stack Environments</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jiaheng Lu、Xian Wang、Chuyue Wang、Shrishti Roy、Colin Zhao 等（共 10 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT |
| **发布时间** | 2026-12-30T22:07:45Z |
| **关键词** | `RAG` · `Benchmark` · `Evaluation` · `Web Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.49404v1](http://arxiv.org/abs/2612.49404v1) |

**📝 摘要概括：**

> 现有的浏览器使用基准大多假定采用经典的静态 Web 架构。相比之下，当今的 Web 在很大程度上依赖于由异步请求、持久性服务器通信和实时用户交互驱动的动态、有状态和时态行为。在所有 781 项任务中，在我们的评估设置中，四个基准模型的平均通过率仅为 16-18%。

</details>

<details>
<summary><b>9. Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents on Edge Devices</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Agastya Seth、Yash Tomar、Sehej Jain |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Apple |
| **发布时间** | 2026-12-30T20:43:02Z |
| **关键词** | `LLM Agent` · `Reasoning` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.49335v1](http://arxiv.org/abs/2612.49335v1) |

**📝 摘要概括：**

> 在边缘设备上部署使用工具的 LLM 代理意味着每一层都会有有损削减，从控制流和提示到权重、推理、模型和解码器，而这些损失体现在行为上：未请求的写入或错误的接收者对困惑度、吞吐量以及通常的总体准确性来说是不可见的。我们推出了 Assayer，这是一款代理编译器，其优化过程跨越六个层级，并且只有在对新的留存场景进行统计性发布门控后才会发布构建……

</details>

<details>
<summary><b>10. Model-dependent effects of scientific investigation protocols on large language model agents evaluating fungal electrical patterns</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jaeseok Kim、Anand Kumar Mishra |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-30T20:05:51Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.49295v1](http://arxiv.org/abs/2612.49295v1) |

**📝 摘要概括：**

> 真菌菌丝体中的重复性电波形可能类似于控制信号或记录伪影。我们利用这种模糊性来测试语言模型智能体在得出结论之前是如何收集证据的。该评分细则衡量的是基准测试中对某项主张的支持程度，并不确定波形的生物学起源。

</details>

<details>
<summary><b>11. Verifiable State-Machine Plans for Small Language Model Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ahmed Elsheikh、Zachary Land、Ahmed Samir、Rem Collier、Omar Bayomie |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-30T19:40:54Z |
| **关键词** | `Reasoning` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.49260v1](http://arxiv.org/abs/2612.49260v1) |

**📝 摘要概括：**

> 语言模型代理通常按顺序执行工具调用。每次调用都会附加到上下文中，每次决策都是一次新的出错机会，而且在代理采取行动之前，无法检查其推理过程。最后，我们概述了一个受监管的制造工作流程，其中模型起草程序，代码对其进行测试，然后由人员签署。

</details>

<details>
<summary><b>12. An Agent-Native Compliance Database: Verifiable Records, Erasure and Oversight for AI Agents under the EU AI Act, DORA and GDPR</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Mir Arshad Ali Talpur |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-30T19:28:06Z |
| **关键词** | `AI Agent` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.49247v1](http://arxiv.org/abs/2612.49247v1) |

**📝 摘要概括：**

> 在受监管的工作中运行人工智能代理的组织必须自动记录代理所做的事情（《欧盟人工智能法案》第 12 条），保护这些记录免遭篡改和删除（DORA），并应要求删除个人数据（《通用数据保护条例》第 所有脚本和原始结果均已发布。

</details>

<details>
<summary><b>13. Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchical Control with a Compact JEPA</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Olivier Sagit |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-30T19:20:01Z |
| **关键词** | `Planning` · `RAG` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.49238v1](http://arxiv.org/abs/2612.49238v1) |

**📝 摘要概括：**

> 是否可以在不牺牲零样本迁移的情况下，将紧凑的潜在预测、学习到的运动反射和情景规划解耦？我们使用 OS-JEPA 研究这个问题。OS-JEPA 是一种模块化智能体，仅在空房间中接受 MiniGrid 训练，没有示范，没有手工编码的导航规则，也没有测试时权重更新，我们发现其参考控制器在控制时永远不需要预测器。全网格观测、网格专用工程……

</details>

<details>
<summary><b>14. Can an Embodied Agent Act Now? AuthActBench: A Diagnostic Benchmark for Authorization-Aware Action under Visual Uncertainty</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yeseul E. Chang、Woosang Lim、Jaewoo Lee |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-30T19:05:30Z |
| **关键词** | `Benchmark` · `Evaluation` · `Embodied AI` |
| **原文链接** | [http://arxiv.org/abs/2612.49213v1](http://arxiv.org/abs/2612.49213v1) |

**📝 摘要概括：**

> 当两个外观相同的对象无法区分时，正确的行动取决于委派，而不是取决于图像。如果两者都可以移动，那么智能体可能会在不知道哪个是哪个的情况下采取行动。我们发布了生成器、规范和工具，以及用于零样本评估的测试集。

</details>

<details>
<summary><b>15. Sufficient Conditions for the Identifiability of Exponential-Family Recognition-Parametrised Models</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Maneesh Sahani |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-30T19:00:45Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.49199v1](http://arxiv.org/abs/2612.49199v1) |

**📝 摘要概括：**

> 对于仅通过感官来感知环境的动物和其他智能体来说，世界上最相关的属性很少能够直接测量。相反，它们必须通过感官输入来发现和追踪。这一结果为理解如何从稀疏且嘈杂的感官观察中学习世界的结构提供了必要的数学基础。

</details>

<details>
<summary><b>16. GraphSim: A Library for GNN-based Rigid-Body Physics Prediction</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zongyao Yi、Joachim Hertzberg、Martin Atzmueller |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-30T18:51:43Z |
| **关键词** | `Benchmark` · `Evaluation` · `Simulation` · `Robotics` |
| **原文链接** | [http://arxiv.org/abs/2612.49119v1](http://arxiv.org/abs/2612.49119v1) |

**📝 摘要概括：**

> 图神经网络（GNN）模拟器通过将场景编码为相互作用的网格或对象节点的图，并使用消息传递对其进行处理，从而预测接触中刚性物体的运动。这种编码-处理-解码流水线由几种已发布的方法共享，但如果它们有公开的话，也只是以独立的代码库的形式存在，这使得它们难以进行比较和基准测试。代码和数据集以开源形式公开提供。

</details>

<details>
<summary><b>17. Understanding Hidden-State Structure for Latent Communication in Multi-Agent LLMs</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Weibo Li、Xiyang Hu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Mila |
| **发布时间** | 2026-12-30T18:47:00Z |
| **关键词** | `Multi-Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.49102v1](http://arxiv.org/abs/2612.49102v1) |

**📝 摘要概括：**

> 多智能体LLM的隐性通信方法通常将隐藏状态划分为共享和私有组件，但智能体的内部表征有何不同、共享上下文如何重塑这些表征，以及私有标记的特征是否能捕捉到智能体特有的信息，这些问题仍不清楚。我们在GSM8K和MATH上研究了三个同模型的智能体。因此，仅凭私有标签并不能表明某个特征携带了特定于智能体的性信息。

</details>

<details>
<summary><b>18. Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Chuyu Ma、Shangzhe Ning、Weiyu Ma、Zikang Li、Xinyu Cui 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT |
| **发布时间** | 2026-12-30T18:29:12Z |
| **关键词** | `Reinforcement Learning` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.49047v1](http://arxiv.org/abs/2612.49047v1) |

**📝 摘要概括：**

> 深度强化学习可以培养出强大的游戏玩家，但这些玩家难以审核或修复，而手工编写的规则虽然可以审核，但却受制于手动编写的复杂性。我们研究了“回归规则”（Return to the Rules），将其作为程序空间中的一种离线决策优化范式：在预训练的先验知识基础上，一个编码代理通过本地实践和日志检查来编写、测试和演进一个独立的规则策略，然后冻结代码以用于实时博弈……

</details>

<details>
<summary><b>19. LOOM: A General-Purpose Data System Design for Pushing Verifiable Environments to the Capability Frontier</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Weijun Zeng、Jiani Li |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-30T17:56:30Z |
| **关键词** | `RAG` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.48987v1](http://arxiv.org/abs/2612.48987v1) |

**📝 摘要概括：**

> 在模型开发过程中，从数据准备和环境搭建到训练和评估，代理越来越多地处理端到端的工程任务。代理可以从执行反馈中学习到什么，取决于我们能够验证什么。我们交付了来自 358 个代码仓库的 1284 个可验证任务，涉及 9 种语言，DeepSeek V4.1 Flash API 的估算成本为每个代码仓库方案 0.067 美元，每项任务 1.51 美元（含求解器试用为 1.57 美元），并且……

</details>

<details>
<summary><b>20. Pretraining and Fine-Tuning Behaviour Language Models for Goal-Conditioned Control</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Piotr Bednarski、Maciej Pająk、Przemek Witaszczyk |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-30T17:42:54Z |
| **关键词** | `Reinforcement Learning` · `RAG` · `Fine-tuning` |
| **原文链接** | [http://arxiv.org/abs/2612.48956v1](http://arxiv.org/abs/2612.48956v1) |

**📝 摘要概括：**

> 大型语言模型在下一个标记预测上进行预训练，并通过强化学习进行优化，这一过程并不要求数据是语言。我们将它应用于智能体的行为，并探究由此产生的模型是否能够控制智能体。结果表明，语言模型的训练过程可以转移到已知、确定性世界中对智能体的开环控制。

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-12-03 | 0 篇 | [2026-12-03.md](daily/2026-12-03.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2027-01-01 02:26 UTC*
