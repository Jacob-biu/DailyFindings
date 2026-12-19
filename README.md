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

## 📅 今日论文 — 2026-12-19　　[→ 查看完整报告](daily/2026-12-19.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-19 01:10 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [FrontierCutBench: Benchmarking AI Agents for Professional Vi…](http://arxiv.org/abs/2612.29424v1) | 现实世界的视频制作需要一个代理来完成整个流程：理解原始的多模态素材、规划剪辑、调用代码或编辑工具，以及渲染出成品视频。然而，现有的基准将视觉子任务、短片扩散编辑或纯文本代理隔离开来。在绝大多数接受评估… | NUS | Qingle Liu |
| 2 | [Measurement Is Not Enough: Causal Verification of Agentic AI…](http://arxiv.org/abs/2612.29395v1) | 自主型人工智能代表用户在世界上自主行事，因此会产生委托人-代理人问题，法律体系通过忠诚义务和谨慎义务来解决这些问题。只有当外部审计师能够核实忠诚度和谨慎度时，管理智能体AI的相应提案才能奏效。我们通过… | MIT、TRI | Sebastian Benthall |
| 3 | [Prefix-Cache Thrashing: Stability Limits and Admission Contr…](http://arxiv.org/abs/2612.29390v1) | 多轮 LLM 代理在每轮中都会重新发送不断增长的上下文，并依靠 GPU 前缀缓存来绕过冗余预填充。在引擎的缓存禁用（全未命中）吞吐量之上，稳态服务需要较高的 KV 缓存命中率。在四个 A100 副本中… | HIT、CAS | Akshat Valse |
| 4 | [Self-Induced Livelock in LLM Agent Harnesses](http://arxiv.org/abs/2612.29384v1) | 编码代理可以读取正确的文件，但永远不会同时看到这些文件。其线束调用语言模型并运行其工具。在对循环限制进行46次更改，并至少经过三周的跟进后，用户报告了目标循环类型。 | MIT、HIT | Xin Xu |
| 5 | [Negotiation-Based Attacks on Language Model Agents](http://arxiv.org/abs/2612.29325v1) | LLM 代理越来越多地代表用户行事，随着服务部署自己的代理，这些代理通过多轮对话相互交互。分享某项用户信息是否合适取决于任务，因此用户代理不能简单地拒绝敏感请求：它必须在对话过程中确定任务的实际需求。… | TRI | Abhimanyu Hans |
| 6 | [PluribusBench: Can AI Agents Competently Represent Your Inte…](http://arxiv.org/abs/2612.29306v1) | LM 智能体很快将承担起在排期、销售甚至外交等领域维护其用户利益不受他人损害的任务。然而，目前对混合动机环境中的智能体的大多数评估都侧重于集体结果，或者最多只涉及少数几个主体。我们发布了所有日志，其中… | MIT | Alan Zhu |
| 7 | [ReelBranch: Reinforcement Learning for Long-Horizon Agentic …](http://arxiv.org/abs/2612.29305v1) | 在长时程的智能体视频生成中，终态奖励对单个工具调用提供的监督有限。直接评估替代动作需要渲染和评分多个视频。在所有三项指标上，ReelBranch RL 在九种配置中排名第一，在 VBench (6D)… | MIT、Mila | Hao Shi |
| 8 | [Coordinating AI Agent Emergency Shutdowns](http://arxiv.org/abs/2612.29291v1) | 人工智能体被卷入的事件越来越多，这些事件涉及在数小时或数天内发生的一系列未经授权的行动。紧急关停可以通过停止或限制代理的活动来限制正在发生的危害。为了使紧急关机成为一种更可行的防御措施，以防范人工智能… | MIT、TRI | Leon Staufer |
| 9 | [Learning to Bargain Through an Allocation-Sensitive Value Br…](http://arxiv.org/abs/2612.29219v1) | 要在更大的序贯决策问题中学会讨价还价，智能体需要确定进行哪些交换以及其他人会接受哪些提议。当交换的价值对于周围的任务是内生的时，博弈者在讨价还价过程中面临着稀疏且高方差的奖励信号。这些结果表明，通过在… | TRI | Mazen Hamid |
| 10 | [TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hie…](http://arxiv.org/abs/2612.29210v1) | 分类鉴定和发现对于昆虫生物多样性调查至关重要，因为标本的积累速度远远快于专家能够进行鉴定的速度。现有的自动化方法将标本与已知物种进行比较，并根据相似性、置信度或分级评分，或根据多模态大语言模型对检索到… | MIT、Mila | Jiawei Wang |
| 11 | [ESPA: An Efficient and Secure Personal Assistant Powered by …](http://arxiv.org/abs/2612.29160v1) | 个人人工智能助手可以提高工作效率，但云端推理会引发隐私问题。在消费级笔记本电脑和手机上本地运行前沿模型仍然存在挑战。这些结果表明，大规模个人人工智能可以在本地运行，同时用户仍能掌控自己的数据。 | TRI | Zhixuan Liu |
| 12 | [Building Agentic Inference Platforms: The Case for Storage](http://arxiv.org/abs/2612.29155v1) | Agentic 工作负载改变了 LLM 推理的内存特征：会话在多轮交互中持续存在，并且大部分墙上时钟时间都花在等待工具调用和人类输入上。对于未处于主动生成状态的会话，其键值状态仍需保留，并且该工作集可… | TRI | Jonathan Terner |
| 13 | [EMCoP: Efficient Multi-Task Cooperative Perception](http://arxiv.org/abs/2612.29142v1) | 协同感知通过交换来自不同视角的感知信息，帮助互联的智能体了解其周围环境。现有的协同感知方法通常针对单个感知任务优化共享。大量实验表明，与完全共享（即每个智能体不加选择地广播所有任务信息）相比，EMCo… | CAS | Advait Gupta |
| 14 | [EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents v…](http://arxiv.org/abs/2612.29131v1) | 自动化数据合成有助于改善大语言模型（LLM）在长周期工具使用任务上的表现，但现有方法往往无法针对具体弱点，同时又依赖于成本高昂的可执行环境。为了克服这些局限性，我们提出了\textsc{EvoSynt… | MIT、TRI | Yifan Zhou |
| 15 | [SWELSP: Symbol-Indexed Navigation for Efficient Coding Agent…](http://arxiv.org/abs/2612.29124v1) | 编码代理通过文本搜索和代码阅读来探索代码库，这会消耗大量token预算。这些操作会返回基于行的片段，通常需要进行额外的查询，以识别完整的定义并跟踪符号之间的关系。与OpenHands中的Serena和… | TRI | Gwihwan Go |
| 16 | [Quantifying Modality Contribution in Continuous User Memory](http://arxiv.org/abs/2612.29118v1) | 个性化桌面代理必须将用户活动的连续、多模态痕迹转换为一种记忆，这种记忆要包含足够有用的信息以供检索，同时随着时间的推移仍能保持紧凑。然而，目前仍不清楚哪些观察模式能够捕捉到最有用的用户知识，这些模式在… | TRI | Yurii Laba |
| 17 | [CryptoBench-SC: A Benchmark for Verifiable Evaluation of Age…](http://arxiv.org/abs/2612.29063v1) | 代理提供了一种自动化对称密码分析的新途径，但要评估它们的能力，就需要验证最终答案，并检查分析结论是否得到可靠证据的支持。现有的基准缺乏对对称密码分析中研究级任务的系统性覆盖，并且难以验证建模、求解和验… | MIT、TRI | Pengyuan Wang |
| 18 | [MemDirector: Instance-Conditioned Policy Routing for Adaptiv…](http://arxiv.org/abs/2612.29028v1) | 长期记忆系统使 LLM 代理能够在长期互动中保留和重复使用信息。现有系统通常通过针对具体场景的提示工程和手动配置的工作流来实现出色性能，其中内存操作针对特定任务进行了定制。在包含 120 行的完整 M… | TRI | Yukai Wu |
| 19 | [FedHVLN: Bridging Heterogeneous Models for Federated Vision-…](http://arxiv.org/abs/2612.28974v1) | 联邦视觉-语言导航 (VLN) 从私有环境中训练代理，但对原生模型取平均值需要匹配参数形状。我们推出了 FedHVLN，它共享兼容的语言端模块，同时保留每个客户端的导航器。在11个此前未见过的环境中，… | TRI | Tengteng Zhu |
| 20 | [Project Alicization Technical Report: Building ALICE, a Modu…](http://arxiv.org/abs/2612.28911v1) | 全双工语音代理需要具备亚秒级中断处理能力，同时还要具备多秒级推理和工具使用能力。Alicization 项目实现了 ALICE，这是一种模块化语音运行时，可以推测性地起草语音，在用户让出发言权之前暂存… | MIT、CAS | Project Alicization Team |

### 论文详情

<details>
<summary><b>1. FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Qingle Liu、Chunyu Liu、Wenyi Li、Deyao Hong、Yong Yan 等（共 23 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NUS |
| **发布时间** | 2026-12-17T18:58:00Z |
| **关键词** | `AI Agent` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.29424v1](http://arxiv.org/abs/2612.29424v1) |

**📝 摘要概括：**

> 现实世界的视频制作需要一个代理来完成整个流程：理解原始的多模态素材、规划剪辑、调用代码或编辑工具，以及渲染出成品视频。然而，现有的基准将视觉子任务、短片扩散编辑或纯文本代理隔离开来。在绝大多数接受评估的代理中，程序化视频创作始终快于真实素材的后期制作和长时段剪辑，这表明……

</details>

<details>
<summary><b>2. Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Sebastian Benthall |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-17T18:51:12Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.29395v1](http://arxiv.org/abs/2612.29395v1) |

**📝 摘要概括：**

> 自主型人工智能代表用户在世界上自主行事，因此会产生委托人-代理人问题，法律体系通过忠诚义务和谨慎义务来解决这些问题。只有当外部审计师能够核实忠诚度和谨慎度时，管理智能体AI的相应提案才能奏效。我们通过一个在用户处于危机时未能提供帮助的聊天机器人和一个将广告插入到本应忠诚的模型建议中的“缰绳”来说明结果。

</details>

<details>
<summary><b>3. Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Akshat Valse、Mahdi Samani、Ali Jannesari |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、CAS、TRI |
| **发布时间** | 2026-12-17T18:50:32Z |
| **关键词** | `LLM Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.29390v1](http://arxiv.org/abs/2612.29390v1) |

**📝 摘要概括：**

> 多轮 LLM 代理在每轮中都会重新发送不断增长的上下文，并依靠 GPU 前缀缓存来绕过冗余预填充。在引擎的缓存禁用（全未命中）吞吐量之上，稳态服务需要较高的 KV 缓存命中率。在四个 A100 副本中，负载感知型逃逸路由将 400 个会话的激增级联到所有 4 个副本（3/3），使中位数延迟增加 $13.7\times$，未缓存的预填充增加 $7.8\times$，超过了每个副本的上限，从而使命中率保持在集群……

</details>

<details>
<summary><b>4. Self-Induced Livelock in LLM Agent Harnesses</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xin Xu、Yuxiang Liu、Yang Liu、Jiayu Lu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT、TRI |
| **发布时间** | 2026-12-17T18:49:50Z |
| **关键词** | `LLM Agent` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.29384v1](http://arxiv.org/abs/2612.29384v1) |

**📝 摘要概括：**

> 编码代理可以读取正确的文件，但永远不会同时看到这些文件。其线束调用语言模型并运行其工具。在对循环限制进行46次更改，并至少经过三周的跟进后，用户报告了目标循环类型。

</details>

<details>
<summary><b>5. Negotiation-Based Attacks on Language Model Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Abhimanyu Hans、Octavian Suciu、Kassem Fawaz、Tom Goldstein、Eugene Bagdasarian 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-17T18:25:04Z |
| **关键词** | `LLM Agent` · `Reinforcement Learning` · `RAG` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.29325v1](http://arxiv.org/abs/2612.29325v1) |

**📝 摘要概括：**

> LLM 代理越来越多地代表用户行事，随着服务部署自己的代理，这些代理通过多轮对话相互交互。分享某项用户信息是否合适取决于任务，因此用户代理不能简单地拒绝敏感请求：它必须在对话过程中确定任务的实际需求。成功的策略是基于谈判的攻击：服务代理通过……来锚定……

</details>

<details>
<summary><b>6. PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations?</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Alan Zhu、Joseph E. Gonzalez |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-17T18:15:06Z |
| **关键词** | `AI Agent` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.29306v1](http://arxiv.org/abs/2612.29306v1) |

**📝 摘要概括：**

> LM 智能体很快将承担起在排期、销售甚至外交等领域维护其用户利益不受他人损害的任务。然而，目前对混合动机环境中的智能体的大多数评估都侧重于集体结果，或者最多只涉及少数几个主体。我们发布了所有日志，其中包括超过 70 万次智能体操作和 8900 万个生成的 token。

</details>

<details>
<summary><b>7. ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Hao Shi、Yongxin Guo、Xingyuan Bu、Shilong Li、Hao Zhou 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、Mila、TRI |
| **发布时间** | 2026-12-17T18:15:03Z |
| **关键词** | `Agentic` · `Reinforcement Learning` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.29305v1](http://arxiv.org/abs/2612.29305v1) |

**📝 摘要概括：**

> 在长时程的智能体视频生成中，终态奖励对单个工具调用提供的监督有限。直接评估替代动作需要渲染和评分多个视频。在所有三项指标上，ReelBranch RL 在九种配置中排名第一，在 VBench (6D)、ViMax-Bench 和 VBench-Long (6D) 上分别比基线模型 Qwen3.8-27B 提高了 4.64、5.28 和 4.08 分。

</details>

<details>
<summary><b>8. Coordinating AI Agent Emergency Shutdowns</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Leon Staufer、Sam Boger、Oskar Galeev、Mick Yang、Stephen Casper 等（共 10 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-17T18:07:46Z |
| **关键词** | `AI Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.29291v1](http://arxiv.org/abs/2612.29291v1) |

**📝 摘要概括：**

> 人工智能体被卷入的事件越来越多，这些事件涉及在数小时或数天内发生的一系列未经授权的行动。紧急关停可以通过停止或限制代理的活动来限制正在发生的危害。为了使紧急关机成为一种更可行的防御措施，以防范人工智能体造成的危害，政府和行业应合作建立这些协调机制。

</details>

<details>
<summary><b>9. Learning to Bargain Through an Allocation-Sensitive Value Bridge</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Mazen Hamid、Jeremy Kedziora |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-17T17:34:12Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.29219v1](http://arxiv.org/abs/2612.29219v1) |

**📝 摘要概括：**

> 要在更大的序贯决策问题中学会讨价还价，智能体需要确定进行哪些交换以及其他人会接受哪些提议。当交换的价值对于周围的任务是内生的时，博弈者在讨价还价过程中面临着稀疏且高方差的奖励信号。这些结果表明，通过在谈判之间使用经过学习的接口，任务导向的自博弈可以产生经济上可识别的讨价还价行为……

</details>

<details>
<summary><b>10. TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jiawei Wang、Shenghao Wang、Zexin Huang、Peijie Ye、Chuanqi Wang 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、Mila、TRI |
| **发布时间** | 2026-12-17T17:28:45Z |
| **关键词** | `Reasoning` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.29210v1](http://arxiv.org/abs/2612.29210v1) |

**📝 摘要概括：**

> 分类鉴定和发现对于昆虫生物多样性调查至关重要，因为标本的积累速度远远快于专家能够进行鉴定的速度。现有的自动化方法将标本与已知物种进行比较，并根据相似性、置信度或分级评分，或根据多模态大语言模型对检索到的参考文献的比较，做出分类学决策。对BIOSCAN-Nova进行的广泛实验表明，TriLoupe实现了……

</details>

<details>
<summary><b>11. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zhixuan Liu、Ziyue Xu、Yixing Zhang、Zhuoyu Wu、Yufan Deng 等（共 10 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-17T17:08:15Z |
| **关键词** | `Retrieval` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.29160v1](http://arxiv.org/abs/2612.29160v1) |

**📝 摘要概括：**

> 个人人工智能助手可以提高工作效率，但云端推理会引发隐私问题。在消费级笔记本电脑和手机上本地运行前沿模型仍然存在挑战。这些结果表明，大规模个人人工智能可以在本地运行，同时用户仍能掌控自己的数据。

</details>

<details>
<summary><b>12. Building Agentic Inference Platforms: The Case for Storage</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jonathan Terner、Lei Pan、Vasily Tarasov、Radu Stoica、Animesh Trivedi |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-17T17:06:47Z |
| **关键词** | `Agentic` · `RAG` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.29155v1](http://arxiv.org/abs/2612.29155v1) |

**📝 摘要概括：**

> Agentic 工作负载改变了 LLM 推理的内存特征：会话在多轮交互中持续存在，并且大部分墙上时钟时间都花在等待工具调用和人类输入上。对于未处于主动生成状态的会话，其键值状态仍需保留，并且该工作集可能会超过为其提供服务的 GPU 群集的 HBM 和 DRAM 总和。我们的结论是，需要一个用于推理状态的外部共享层，例如 KV 缓存，具有……的容量。

</details>

<details>
<summary><b>13. EMCoP: Efficient Multi-Task Cooperative Perception</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Advait Gupta、Hasin Us Sami、Basak Guler、Hang Qiu、Srikanth Krishnamurthy 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-17T17:01:25Z |
| **关键词** | `Planning` |
| **原文链接** | [http://arxiv.org/abs/2612.29142v1](http://arxiv.org/abs/2612.29142v1) |

**📝 摘要概括：**

> 协同感知通过交换来自不同视角的感知信息，帮助互联的智能体了解其周围环境。现有的协同感知方法通常针对单个感知任务优化共享。大量实验表明，与完全共享（即每个智能体不加选择地广播所有任务信息）相比，EMCoP 能够将通信量减少多达 73%。

</details>

<details>
<summary><b>14. EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yifan Zhou、Wenhao Wang、Ruiwen Hu、Yaxin Du、Yijun Lu 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-17T16:56:28Z |
| **关键词** | `Benchmark` · `Evaluation` · `Fine-tuning` |
| **原文链接** | [http://arxiv.org/abs/2612.29131v1](http://arxiv.org/abs/2612.29131v1) |

**📝 摘要概括：**

> 自动化数据合成有助于改善大语言模型（LLM）在长周期工具使用任务上的表现，但现有方法往往无法针对具体弱点，同时又依赖于成本高昂的可执行环境。为了克服这些局限性，我们提出了\textsc{EvoSynth}，这是一个自我演化、无需执行的数据合成框架，能够根据模型的当前能力和弱点动态调整训练数据的合成分布。该模型……

</details>

<details>
<summary><b>15. SWELSP: Symbol-Indexed Navigation for Efficient Coding Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Gwihwan Go、Yujue Wang、Chijin Zhou、Quan Zhang、Zhenpeng Chen 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-17T16:50:53Z |
| **关键词** | `RAG` · `Benchmark` · `Evaluation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.29124v1](http://arxiv.org/abs/2612.29124v1) |

**📝 摘要概括：**

> 编码代理通过文本搜索和代码阅读来探索代码库，这会消耗大量token预算。这些操作会返回基于行的片段，通常需要进行额外的查询，以识别完整的定义并跟踪符号之间的关系。与OpenHands中的Serena和AiderMap等热门开源工具相比，它还实现了每个已解决任务的最低成本。

</details>

<details>
<summary><b>16. Quantifying Modality Contribution in Continuous User Memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yurii Laba、Kyrylo Yemets、Viktor Zozulia、Yana Kurliak、Mariya Hirna |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-17T16:48:13Z |
| **关键词** | `Agentic` · `Retrieval` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.29118v1](http://arxiv.org/abs/2612.29118v1) |

**📝 摘要概括：**

> 个性化桌面代理必须将用户活动的连续、多模态痕迹转换为一种记忆，这种记忆要包含足够有用的信息以供检索，同时随着时间的推移仍能保持紧凑。然而，目前仍不清楚哪些观察模式能够捕捉到最有用的用户知识，这些模式在多大程度上具有互补性，以及如何在不丢失有意义的更新或重复行为的情况下整合重复的观察结果。量化……

</details>

<details>
<summary><b>17. CryptoBench-SC: A Benchmark for Verifiable Evaluation of Agents in Symmetric Cryptanalysis</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Pengyuan Wang、Xutong Mu、Xiao Li、Yuheng Xia、Yiding Zheng 等（共 9 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-17T16:22:08Z |
| **关键词** | `RAG` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.29063v1](http://arxiv.org/abs/2612.29063v1) |

**📝 摘要概括：**

> 代理提供了一种自动化对称密码分析的新途径，但要评估它们的能力，就需要验证最终答案，并检查分析结论是否得到可靠证据的支持。现有的基准缺乏对对称密码分析中研究级任务的系统性覆盖，并且难以验证建模、求解和验证工件是否共同支持某个结论。这些发现表明，进展……

</details>

<details>
<summary><b>18. MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yukai Wu、Yunpeng Huan、Shuai Zheng、Hongguang Zhu、Zhenfeng Zhu 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-17T16:05:59Z |
| **关键词** | `LLM Agent` · `RAG` · `Retrieval` · `Memory` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.29028v1](http://arxiv.org/abs/2612.29028v1) |

**📝 摘要概括：**

> 长期记忆系统使 LLM 代理能够在长期互动中保留和重复使用信息。现有系统通常通过针对具体场景的提示工程和手动配置的工作流来实现出色性能，其中内存操作针对特定任务进行了定制。在包含 120 行的完整 MemoryAgentBench 测试集中，MemDirector 使用统一的、与数据源无关的提示，在十个数据集中的七个上实现了最佳性能……

</details>

<details>
<summary><b>19. FedHVLN: Bridging Heterogeneous Models for Federated Vision-Language Navigation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tengteng Zhu、Can Liu、Feng Liang、Wen Xiaolin、Kai Yin 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-17T15:49:36Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.28974v1](http://arxiv.org/abs/2612.28974v1) |

**📝 摘要概括：**

> 联邦视觉-语言导航 (VLN) 从私有环境中训练代理，但对原生模型取平均值需要匹配参数形状。我们推出了 FedHVLN，它共享兼容的语言端模块，同时保留每个客户端的导航器。在11个此前未见过的环境中，混合联邦在2349条人类指令上，在对本地……进行预探索之前和之后，也实现了比两个FedVLN基线更高的SR和SPL。

</details>

<details>
<summary><b>20. Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Project Alicization Team、Xiangxiang Ji、Chang Zeng、Xuan Shi、Junqing Ma 等（共 9 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、Mila |
| **发布时间** | 2026-12-17T15:24:26Z |
| **关键词** | `Reasoning` · `RAG` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.28911v1](http://arxiv.org/abs/2612.28911v1) |

**📝 摘要概括：**

> 全双工语音代理需要具备亚秒级中断处理能力，同时还要具备多秒级推理和工具使用能力。Alicization 项目实现了 ALICE，这是一种模块化语音运行时，可以推测性地起草语音，在用户让出发言权之前暂存外部写入，并通过代理客户端协议 (ACP) 将更长的任务委派给 Claude Code 或 Codex。Apache-2.0 运行时位于 GitHub (https://github.com/kkcc-1/Alicization)，非商业语音……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-11-24 | 20 篇 | [2026-11-24.md](daily/2026-11-24.md) |
| 2026-11-23 | 0 篇 | [2026-11-23.md](daily/2026-11-23.md) |
| 2026-11-22 | 0 篇 | [2026-11-22.md](daily/2026-11-22.md) |
| 2026-11-21 | 16 篇 | [2026-11-21.md](daily/2026-11-21.md) |
| 2026-11-20 | 20 篇 | [2026-11-20.md](daily/2026-11-20.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-19 01:10 UTC*
