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

## 📅 今日论文 — 2026-12-31　　[→ 查看完整报告](daily/2026-12-31.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-31 02:11 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [Placement, Not Variance: Redefining the Axis of Security for…](http://arxiv.org/abs/2612.47747v1) | 多智能体人工智能系统通常通过监控聚合统计数据（例如有多少智能体受到侵害）或将智能体抗性水平的分布视为风险信号，来增强对提示注入、虚假信息或工具输出损坏等对抗性内容的防御能力。我们从理论上和在已部署的M… | CAS、TRI | Zakaria Elghazzali |
| 2 | [Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox …](http://arxiv.org/abs/2612.47674v1) | NVIDIA DGX Spark (121 GiB) 等单节点统一内存工作站消除了 CPU 和 GPU 之间的 PCIe 墙，使将开放权重 LLM 与数十个或数百个有状态 AI 代理沙盒共置成为一种切… | OpenAI、FAIR | Avinash Patnala |
| 3 | [Goodhart's Law in Performance Benchmarks: Measuring and Miti…](http://arxiv.org/abs/2612.47603v1) | 编码代理在优化现实世界软件性能方面展现出越来越大的潜力，这促使近期的一些基准测试通过可执行工作负载来评估这一能力。然而，由于构建高质量工作负载需要大量专家投入，这些基准通常每个任务只提供一个或几个可见… | MIT | Jun Yang |
| 4 | [An Agentic Meta-Prompting Approach for Robots to Infer Human…](http://arxiv.org/abs/2612.47575v1) | 机器人在社会环境中的成功与否，往往取决于人们对其行为的感知。大型模型可以从交互数据中推断出这些感知，但其性能取决于提示，而研究人员通常通过缓慢的试错过程为特定交互设计提示。我们讨论了如何推进更具可扩展… | TRI | Qiping Zhang |
| 5 | [Preserving Action Supervision in Long Agent Trajectories wit…](http://arxiv.org/abs/2612.47560v1) | 由于历史增长速度快于有用的监督，长期的智能体轨迹使得监督式微调成本高昂。我们在智能体SFT中开展实验，并引入Summary--Witness，这是一种因果历史压缩算法，它将已弃用的工具历史重写为紧凑的… | Huawei | Tai An |
| 6 | [Neural Transition Stitching: Offline RL without Deep Value F…](http://arxiv.org/abs/2612.47550v1) | 离线智能体可能已经看到了实现目标所需的每个步骤，但从未按顺序看到过这些步骤。一种以目标为条件的策略可以通过逐一实现子目标，将这些步骤串联起来。本文是一个概念验证，证明具有强归纳偏置的精心学习的特征在许… | MIT | Pranaya Jajoo |
| 7 | [DefCode: Defensive Decoy Code Injections Against Autonomous …](http://arxiv.org/abs/2612.47482v1) | 多智能体人工智能系统（MAS）正迅速具备大规模端到端漏洞发现和漏洞利用合成的能力。这在二进制漏洞利用方面造成了不对称，使防御者处于明显不利的地位。在现实世界的目标上，DefCode可以完全阻止漏洞利用… | TRI | Evangelos Froudakis |
| 8 | [SignoffBench: What Do LLM Agents Say When They Ask for Appro…](http://arxiv.org/abs/2612.47438v1) | 在执行重要步骤之前，许多 LLM 代理会显示待执行的操作以及简短的摘要，以征求用户的批准。此摘要是否会告知用户何时停止？然而，当模型选择下一步时，它会促使模型请求批准而不是停止，从而使整体安全性保持不… | MIT、CAS | Ziang Ni |
| 9 | [SailDSE: Selective and Adaptive Intervention with LLMs for H…](http://arxiv.org/abs/2612.47315v1) | 大型语言模型（LLM）可以指导硬件设计空间探索，但其效用因搜索状态而异。一些 LLM 调用与持续的数值优化相比几乎没有改进，并且会消耗代币，而不会有意义地推进搜索。这些结果表明，与单纯的数值搜索相比，… | Mila | Xinhang Guo |
| 10 | [Multi-Hop Memory Propagation Attacks in Multi-Agent Systems](http://arxiv.org/abs/2612.47304v1) | 多智能体系统通过使多个大语言模型（LLM）智能体能够协作并超越单个智能体的能力，在解决复杂任务方面取得了显著成功。为了支持成功的协作，智能体现在依赖持久性记忆来保留跨次交互的信息。最后，我们展示了Me… | TRI | Ocean Monjur |
| 11 | [Pedagogical RL: Teaching Models to Teach Themselves with Pri…](http://arxiv.org/abs/2612.47284v1) | 典型的LLM后训练算法以$\textit{on-policy}$方式运行，因此在超出LLM能力的任务上，其样本效率众所周知地低下。它们依赖于$\textit{特权信息}$（例如，标记的最终答案或执行反… | CAS | Souradip Chakraborty |
| 12 | [Semantic-Agent: A Framework for Ontology Engineering with LL…](http://arxiv.org/abs/2612.47277v1) | 语言模型已在本体工程及相关任务中展现出其能力，包括本体探索、编辑和对齐。在本文中，我们介绍了Semantic-Agent，这是一个开源框架，使语言模型代理能够在共享的持久性工作空间中处理一系列本体工程… | CAS | Puyu Wang |
| 13 | [Looped-RSI: When the Consolidated Whole is Greater Than The …](http://arxiv.org/abs/2612.47265v1) | 递归自我改进（RSI）越来越依赖于对自我改进型智能体群体的分支搜索。我们发现了这种范式的两个结构性局限。这些结果表明，递归进步不必存在于单一谱系或单一智能体状态中，而是可以在整个搜索过程中出现，并通过… | MIT | Firas Laakom |
| 14 | [Democratizing AI Safety Training: A Framework for Federated …](http://arxiv.org/abs/2612.47121v1) | 大型语言模型（LLM）被广泛用于分布式推理，其中模型的各个实例各自为自己的用户提供服务，例如医院各病房的 LLM 驱动设备或多智能体系统的智能体。理想情况下，这些实例中的每一个都需要使用标记数据集中训… | TRI | Akshit Srivastava |
| 15 | [EchoCUA: Accelerating Computer-Use Agents with Lossless Spec…](http://arxiv.org/abs/2612.47105v1) | 计算机使用代理（CUA）在多模态LLM调用和操作后等待图形界面更新之间交替进行。现有的CUA在解码过程中会生成重复输出，并依赖于固定的操作后延迟，这导致其效率低下，且GPU未得到充分利用。在 OSWo… | TRI | Xiangru Jian |
| 16 | [Discovering Efficient Formulas from Code World Models](http://arxiv.org/abs/2612.47064v1) | 前沿编码代理越来越多地使用Three.js、WebGL2和OpenGL着色语言（GLSL）将交互式三维世界、游戏和程序化视频构建为独立的单文件HTML程序。这些世界建模代码无需外部资产文件或预先计算的… | CAS、NTU | Kai Ruan |
| 17 | [MemResidue: Measuring Risk Propagation in Evolving Agent Mem…](http://arxiv.org/abs/2612.47006v1) | 持久性记忆在不同任务之间重复使用经验，从而为风险在记忆更新之间传播开辟了一条通道。当前的安全结果可以与保留源相关风险的记忆共存。这些诊断将与源相关的写入状态与行为分开来衡量；它们不会隔离存在风险的时段… | CAS、TRI | Jingxian Shuai |
| 18 | [Hidden in the Picture: Can Agents Secretly Communicate Throu…](http://arxiv.org/abs/2612.46990v1) | 基于视觉-语言模型（VLM）构建的智能体可以通过编写图形代码来生成图像，并可以解读其他智能体生成的图像。我们分析了此类智能体是否能够在没有预先商定的编码方案的情况下通过图像进行秘密通信。我们还测试了两… | TRI | Rohit Saxena |
| 19 | [Self-improving AI successfully performs spine interventions](http://arxiv.org/abs/2612.46970v1) | 专业医护人员的短缺日益加剧，限制了患者获得及时介入治疗的机会。自主手术系统提供了一种解决方案，让一名医护人员能够同时为多名患者实施治疗。我们的研究结果表明，具备基于模拟的自我改进能力的自主型人工智能为… | MIT、TRI | Blanca Inigo |
| 20 | [RoboX: Scaffolding End-to-End Training for Robot Manipulatio…](http://arxiv.org/abs/2612.46910v1) | GPT-6-Astra 等前沿视觉-语言模型（VLM）现在可以根据新的观察结果选择视觉目标并生成末端执行器的姿态。一个关键问题是如何组织物理交互，以便这种能力能够可靠地执行，并通过端到端强化学习 (R… | MIT、TRI | Zixing Lei |

### 论文详情

<details>
<summary><b>1. Placement, Not Variance: Redefining the Axis of Security for Multi-Agent AI Systems</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zakaria Elghazzali、Kenneth Eaton |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-30T04:43:46Z |
| **关键词** | `Multi-Agent` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.47747v1](http://arxiv.org/abs/2612.47747v1) |

**📝 摘要概括：**

> 多智能体人工智能系统通常通过监控聚合统计数据（例如有多少智能体受到侵害）或将智能体抗性水平的分布视为风险信号，来增强对提示注入、虚假信息或工具输出损坏等对抗性内容的防御能力。我们从理论上和在已部署的MAS上都证明了，这是错误的做法。最后，我们将这些结果与防护和监控联系起来，以表明重要性加权……

</details>

<details>
<summary><b>2. Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Avinash Patnala、Sai Srinivas Somarouthu、Reetu Singh |
| **所属机构** | （详见原文） |
| **顶级机构标签** | OpenAI、FAIR、NVIDIA |
| **发布时间** | 2026-12-30T03:34:54Z |
| **关键词** | `AI Agent` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.47674v1](http://arxiv.org/abs/2612.47674v1) |

**📝 摘要概括：**

> NVIDIA DGX Spark (121 GiB) 等单节点统一内存工作站消除了 CPU 和 GPU 之间的 PCIe 墙，使将开放权重 LLM 与数十个或数百个有状态 AI 代理沙盒共置成为一种切实可行的做法。然而，现成的引擎仍然将一个与沙盒断开连接的静态主机 KV 缓存池固定下来。在一次零混杂因素的六路 60 秒真实 SLO 扫描中，未受限的弹性 RAM + 原生 vLLM 优先级使零错误密度翻倍（32 -> 64），降低了 HI……

</details>

<details>
<summary><b>3. Goodhart's Law in Performance Benchmarks: Measuring and Mitigating Software Overoptimization</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jun Yang、Jack Luo、Wei Zhang、Shyam Ramji、Kexin Pei |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-30T02:33:26Z |
| **关键词** | `Agentic` · `Benchmark` · `Evaluation` · `Robotics` |
| **原文链接** | [http://arxiv.org/abs/2612.47603v1](http://arxiv.org/abs/2612.47603v1) |

**📝 摘要概括：**

> 编码代理在优化现实世界软件性能方面展现出越来越大的潜力，这促使近期的一些基准测试通过可执行工作负载来评估这一能力。然而，由于构建高质量工作负载需要大量专家投入，这些基准通常每个任务只提供一个或几个可见工作负载。这些研究结果表明，工作负载的多样性对于可靠地评估编码代理……都非常重要。

</details>

<details>
<summary><b>4. An Agentic Meta-Prompting Approach for Robots to Infer Human Perceptions of Their Behavior</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Qiping Zhang、Kate Choi、Austin Narcomey、Hao-Tien Lewis Chiang、Marynel Vázquez |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-30T01:53:10Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.47575v1](http://arxiv.org/abs/2612.47575v1) |

**📝 摘要概括：**

> 机器人在社会环境中的成功与否，往往取决于人们对其行为的感知。大型模型可以从交互数据中推断出这些感知，但其性能取决于提示，而研究人员通常通过缓慢的试错过程为特定交互设计提示。我们讨论了如何推进更具可扩展性的人类感知建模。

</details>

<details>
<summary><b>5. Preserving Action Supervision in Long Agent Trajectories with Summary--Witness Compression</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tai An、Lianrun Zhang、Yifei Yang、Yicheng Shan、Weihua Chen 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Huawei |
| **发布时间** | 2026-12-30T01:35:57Z |
| **关键词** | `Agentic` · `RAG` · `Fine-tuning` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.47560v1](http://arxiv.org/abs/2612.47560v1) |

**📝 摘要概括：**

> 由于历史增长速度快于有用的监督，长期的智能体轨迹使得监督式微调成本高昂。我们在智能体SFT中开展实验，并引入Summary--Witness，这是一种因果历史压缩算法，它将已弃用的工具历史重写为紧凑的状态摘要和基于源的Witness摘录，同时保留最近的交互及其监督目标。这些结果使结构化历史压缩……

</details>

<details>
<summary><b>6. Neural Transition Stitching: Offline RL without Deep Value Functions</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Pranaya Jajoo、Harshit Sikchi |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-30T01:24:42Z |
| **关键词** | `Planning` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.47550v1](http://arxiv.org/abs/2612.47550v1) |

**📝 摘要概括：**

> 离线智能体可能已经看到了实现目标所需的每个步骤，但从未按顺序看到过这些步骤。一种以目标为条件的策略可以通过逐一实现子目标，将这些步骤串联起来。本文是一个概念验证，证明具有强归纳偏置的精心学习的特征在许多离线任务上可以优于深度强化学习方法，并促使人们重新思考如何学习此类特征。

</details>

<details>
<summary><b>7. DefCode: Defensive Decoy Code Injections Against Autonomous Binary Exploitation Systems</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Evangelos Froudakis、Georgios Kokolakis、Robert Caleb Jones、Zion Leonahenahe Basque、Teodora Baluta 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-29T23:43:21Z |
| **关键词** | `Multi-Agent` · `Reasoning` · `RAG` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.47482v1](http://arxiv.org/abs/2612.47482v1) |

**📝 摘要概括：**

> 多智能体人工智能系统（MAS）正迅速具备大规模端到端漏洞发现和漏洞利用合成的能力。这在二进制漏洞利用方面造成了不对称，使防御者处于明显不利的地位。在现实世界的目标上，DefCode可以完全阻止漏洞利用，并大幅增加成功攻击的时间和成本。实验表明，平均运行时间和成本分别增加了14.8倍和3.8倍，……

</details>

<details>
<summary><b>8. SignoffBench: What Do LLM Agents Say When They Ask for Approval?</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ziang Ni、Peng Zou |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS |
| **发布时间** | 2026-12-29T22:45:37Z |
| **关键词** | `LLM Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.47438v1](http://arxiv.org/abs/2612.47438v1) |

**📝 摘要概括：**

> 在执行重要步骤之前，许多 LLM 代理会显示待执行的操作以及简短的摘要，以征求用户的批准。此摘要是否会告知用户何时停止？然而，当模型选择下一步时，它会促使模型请求批准而不是停止，从而使整体安全性保持不变。

</details>

<details>
<summary><b>9. SailDSE: Selective and Adaptive Intervention with LLMs for Hardware Design Space Exploration</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xinhang Guo、Yujie Li、Chenyu Wang、Zishen Wan |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Mila |
| **发布时间** | 2026-12-29T20:23:49Z |
| **关键词** | `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.47315v1](http://arxiv.org/abs/2612.47315v1) |

**📝 摘要概括：**

> 大型语言模型（LLM）可以指导硬件设计空间探索，但其效用因搜索状态而异。一些 LLM 调用与持续的数值优化相比几乎没有改进，并且会消耗代币，而不会有意义地推进搜索。这些结果表明，与单纯的数值搜索相比，有选择地使用 LLM 指导可以使设计空间探索效果更好，并且比代理驱动的搜索成本更低。

</details>

<details>
<summary><b>10. Multi-Hop Memory Propagation Attacks in Multi-Agent Systems</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ocean Monjur、Shahriar Kabir Nahin、Prasant Mohapatra、Anshuman Chhabra |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-29T20:05:27Z |
| **关键词** | `Multi-Agent` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.47304v1](http://arxiv.org/abs/2612.47304v1) |

**📝 摘要概括：**

> 多智能体系统通过使多个大语言模型（LLM）智能体能够协作并超越单个智能体的能力，在解决复杂任务方面取得了显著成功。为了支持成功的协作，智能体现在依赖持久性记忆来保留跨次交互的信息。最后，我们展示了MemProp成功地在基于不同LLM的多个多智能体系统之间实现了零样本迁移，从而确立了……

</details>

<details>
<summary><b>11. Pedagogical RL: Teaching Models to Teach Themselves with Privileged Information</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Souradip Chakraborty、Noah Ziems、Furong Huang、Meng Jiang、Amrit Singh Bedi 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-29T19:47:01Z |
| **关键词** | `Agentic` · `Reasoning` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.47284v1](http://arxiv.org/abs/2612.47284v1) |

**📝 摘要概括：**

> 典型的LLM后训练算法以$\textit{on-policy}$方式运行，因此在超出LLM能力的任务上，其样本效率众所周知地低下。它们依赖于$\textit{特权信息}$（例如，标记的最终答案或执行反馈）来$\textit{评估}$ rollout，但并非一开始就用于$\textit{寻找}$值得从中学习的rollout。这在推理和……方面优于策略内RL和策略内自蒸馏。

</details>

<details>
<summary><b>12. Semantic-Agent: A Framework for Ontology Engineering with LLM-based Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Puyu Wang、Yishun Lu、Hang Dong、Donna Kurtz、David De Roure |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-29T19:31:19Z |
| **关键词** | `Agentic` · `RAG` · `Evaluation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.47277v1](http://arxiv.org/abs/2612.47277v1) |

**📝 摘要概括：**

> 语言模型已在本体工程及相关任务中展现出其能力，包括本体探索、编辑和对齐。在本文中，我们介绍了Semantic-Agent，这是一个开源框架，使语言模型代理能够在共享的持久性工作空间中处理一系列本体工程任务中的本体。Semantic-Agent 的源代码位于 \href{https://github.com/Semantic-Agent/Semantic-Agent}{…

</details>

<details>
<summary><b>13. Looped-RSI: When the Consolidated Whole is Greater Than The Sum of Its parts</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Firas Laakom、Li Nanbo、Piotr Piękos、Yimeng Chen、Yifan Xu 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-29T19:21:02Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.47265v1](http://arxiv.org/abs/2612.47265v1) |

**📝 摘要概括：**

> 递归自我改进（RSI）越来越依赖于对自我改进型智能体群体的分支搜索。我们发现了这种范式的两个结构性局限。这些结果表明，递归进步不必存在于单一谱系或单一智能体状态中，而是可以在整个搜索过程中出现，并通过巩固而具有可遗传性。

</details>

<details>
<summary><b>14. Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Akshit Srivastava、Pin-Yu Chen |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-29T18:27:29Z |
| **关键词** | `Multi-Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.47121v1](http://arxiv.org/abs/2612.47121v1) |

**📝 摘要概括：**

> 大型语言模型（LLM）被广泛用于分布式推理，其中模型的各个实例各自为自己的用户提供服务，例如医院各病房的 LLM 驱动设备或多智能体系统的智能体。理想情况下，这些实例中的每一个都需要使用标记数据集中训练的安全防护机制。在 FIG 中，对共享统计数据一次性添加噪声，其结果与差分隐私训练（DP-SGD）的 AUPRC 偏差在 0.015 以内……

</details>

<details>
<summary><b>15. EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xiangru Jian、Zhiang Wu、Lingwei Gu、Wei Pang、Jimmy Lin 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-29T18:18:49Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.47105v1](http://arxiv.org/abs/2612.47105v1) |

**📝 摘要概括：**

> 计算机使用代理（CUA）在多模态LLM调用和操作后等待图形界面更新之间交替进行。现有的CUA在解码过程中会生成重复输出，并依赖于固定的操作后延迟，这导致其效率低下，且GPU未得到充分利用。在 OSWorld 和 MobileWorld 上进行的实验表明，与自回归……相比，EchoCUA 的解码速度提高了 1.55 倍至 3.09 倍，端到端任务时间缩短了 39.7% 至 53.8%。

</details>

<details>
<summary><b>16. Discovering Efficient Formulas from Code World Models</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Kai Ruan、Hao Sun |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、NTU |
| **发布时间** | 2026-12-29T17:59:47Z |
| **关键词** | `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.47064v1](http://arxiv.org/abs/2612.47064v1) |

**📝 摘要概括：**

> 前沿编码代理越来越多地使用Three.js、WebGL2和OpenGL着色语言（GLSL）将交互式三维世界、游戏和程序化视频构建为独立的单文件HTML程序。这些世界建模代码无需外部资产文件或预先计算的查找纹理，即可在运行时直接模拟经典、量子和相对论物理定律。将经过验证的公式重新引入完整的独立世界，可以实现……

</details>

<details>
<summary><b>17. MemResidue: Measuring Risk Propagation in Evolving Agent Memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jingxian Shuai、Xiaobin Tan、Qirui Chen、Xufei Su、Quanxu Zhou 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-29T17:33:15Z |
| **关键词** | `RAG` · `Retrieval` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.47006v1](http://arxiv.org/abs/2612.47006v1) |

**📝 摘要概括：**

> 持久性记忆在不同任务之间重复使用经验，从而为风险在记忆更新之间传播开辟了一条通道。当前的安全结果可以与保留源相关风险的记忆共存。这些诊断将与源相关的写入状态与行为分开来衡量；它们不会隔离存在风险的时段，也不会确定未来的危害。

</details>

<details>
<summary><b>18. Hidden in the Picture: Can Agents Secretly Communicate Through Images?</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Rohit Saxena、Pasquale Minervini |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-29T17:22:08Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.46990v1](http://arxiv.org/abs/2612.46990v1) |

**📝 摘要概括：**

> 基于视觉-语言模型（VLM）构建的智能体可以通过编写图形代码来生成图像，并可以解读其他智能体生成的图像。我们分析了此类智能体是否能够在没有预先商定的编码方案的情况下通过图像进行秘密通信。我们还测试了两个独立的 VLM 是否能够检测到隐藏的信息；当明确提示它们寻找隐藏信息时，这些模型能够以……的误报率标记出 72.3-88.8% 包含信息的图像。

</details>

<details>
<summary><b>19. Self-improving AI successfully performs spine interventions</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Blanca Inigo、Michelle Song、Zeli Ma、Samuel Blake、Jain Amit 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-29T17:11:04Z |
| **关键词** | `Agentic` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.46970v1](http://arxiv.org/abs/2612.46970v1) |

**📝 摘要概括：**

> 专业医护人员的短缺日益加剧，限制了患者获得及时介入治疗的机会。自主手术系统提供了一种解决方案，让一名医护人员能够同时为多名患者实施治疗。我们的研究结果表明，具备基于模拟的自我改进能力的自主型人工智能为发展自主能力提供了一种强大的替代方案。

</details>

<details>
<summary><b>20. RoboX: Scaffolding End-to-End Training for Robot Manipulation Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zixing Lei、Pei Lin、Haoyang Li、Anzhe Chen、Yichen Li 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-29T16:38:38Z |
| **关键词** | `Planning` · `Reinforcement Learning` |
| **原文链接** | [http://arxiv.org/abs/2612.46910v1](http://arxiv.org/abs/2612.46910v1) |

**📝 摘要概括：**

> GPT-6-Astra 等前沿视觉-语言模型（VLM）现在可以根据新的观察结果选择视觉目标并生成末端执行器的姿态。一个关键问题是如何组织物理交互，以便这种能力能够可靠地执行，并通过端到端强化学习 (RL) 得到提升。RoboX 进一步提高了端到端强化学习的有效性，在分布内任务上的成功率提高了 21.6 个百分点 (pp)，在……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-12-02 | 20 篇 | [2026-12-02.md](daily/2026-12-02.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-31 02:11 UTC*
