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

## 📅 今日论文 — 2026-12-10　　[→ 查看完整报告](daily/2026-12-10.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-10 10:10 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [On the science of autonomous research and discovery I](http://arxiv.org/abs/2612.15488v1) | 我们提出了一种旨在评估多智能体自主研究系统（MARS）的框架，其中一个智能体或由多个智能体组成的系统通过爬山法来完成代码优化任务。我们将 MARS 的性能分解为可衡量的指标：(i) 持续学习、(ii)… | TRI | Tianze Jiang |
| 2 | [AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Re…](http://arxiv.org/abs/2612.15487v1) | GPT-6 Astra 等前沿编码代理现在可以将整个房间编写为 Blender 程序，这使它们成为从照片或视频进行实景到模拟（Real2Sim）重建的有前景途径。这些代理在一个反馈-优化循环中工作：它… | TRI | Congrong Xu |
| 3 | [Phycoder: Physical Coding Model via Efficient Reinforcement …](http://arxiv.org/abs/2612.15470v1) | 通过在线强化学习，将通用视觉-语言模型转化为原生机器人使用型智能体，有望在无需演示或定制动作头的情况下，实现推理与物理控制的统一。然而，现有的端到端强化学习（RL）管道会将过去的每个帧和想法串联成一个… | MIT、HIT | Xvyuan Liu |
| 4 | [From Predicting to Deciding:A Causal Agentic Framework for C…](http://arxiv.org/abs/2612.15411v1) | 大型语言模型（LLM）代理正日益被用作业务数据的自然语言接口，但它们所调用的分析通常是预测性的，而非干预性的。“我应该采取哪项措施，力度应有多大？”等业务问题无法通过历史相关性得到可靠的答案：在节假日… | TRI | Sourish Dey |
| 5 | [Coding Agents Can Hide and Restore Facts in Model Weights](http://arxiv.org/abs/2612.15395v1) | 编码代理现在可以直接编辑语言模型的权重。我们展示了这样一个智能体可以在一个经过小规模微调的模型中隐藏事实，而无需进行任何梯度训练，并且第二个智能体仅在获得编辑后的权重的情况下通常可以恢复这些事实。如果… | MIT | Avinash Goutham Aluguvelly |
| 6 | [cognition: Neurosymbolic Foundation for Trustworthy Autonomo…](http://arxiv.org/abs/2612.15388v1) | 大型语言模型（LLM）使代理能够处理复杂的现实世界交互，但在需要根据严格规则进行多步推理的任务中，它们仍然不可靠：随着复杂性的增加，准确性会下降，每次运行的输出都会有所不同，而且决策无法进行审计。神经… | HIT、TRI | Shiwali Mohan |
| 7 | [Learning to Share, Not to Reason: What Recursive Collective …](http://arxiv.org/abs/2612.15369v1) | 递归集体智能（RCI）是递归自我改进的集体对应物：一组大型语言模型（LLM）智能体基于其自身的已验证讨论进行训练，一代又一代，其在具有分布式信息任务上的准确性在没有答案标签的情况下不断提高。我们想知道… | TRI | Di Zhu |
| 8 | [CATCH: Counterfactual Assessment of Trajectory Context Handl…](http://arxiv.org/abs/2612.15367v1) | 长视界智能体必须在知道不断演变的轨迹中哪些部分至关重要之前，先决定保留哪些内容。现有的长上下文和记忆评估通常会在证据选择过程中透露查询内容，或者只对最终结果进行评分，因此难以区分状态不可用、读取失败和… | Shanghai Jiao Tong University、Renmin University | Jinhao Chen |
| 9 | [EvoHint: Evolving Agent Harnesses through a Learnable Hint G…](http://arxiv.org/abs/2612.15347v1) | 自然语言提示可以指导语言模型智能体的训练，但其有用性取决于智能体的当前策略，并且会随着学习的进展而发生变化。因此，一个核心挑战是如何利用任务结果的反馈，使提示适应不断发展的智能体。针对两项智能体任务（… | TRI | Ziyan Jiang |
| 10 | [Multiplicity Amnesia and Paralysis in LLM Data Agents](http://arxiv.org/abs/2612.15333v1) | 具有数据仓库SQL访问权限的LLM代理会测试许多子组假设，并报告最引人注目的假设。我们研究了两种失败模式：未得到辅助的代理无法统计其测试次数并报告了噪声（多重性遗忘），而一些被提示要严谨的代理过度校正… | TRI | Peter S. Eldridge |
| 11 | [WorldScape 3.0: Reality-Grounded Agentic World Models for Op…](http://arxiv.org/abs/2612.15307v1) | 要将现实世界的观察或用户指令转化为持久的交互式世界，需要围绕一个不断演化的状态，统一空间结构、物理因果关系、持续编辑和实时逼真合成。我们隆重推出 WorldScape 3.0，这是一个基于现实的智能体… | HIT、TRI | Jianjie Fang |
| 12 | [Shared roots, national divides: Mapping the commercial data …](http://arxiv.org/abs/2612.15301v1) | 我们尚未对大型语言模型（LLM）开发商的数据供应链结构进行分析，因此对LLM供应链中的关键依赖性了解有限。我们利用多个公开来源重建了商业供应网络，以评估共同依赖性带来的风险，并追踪跨境采购模式。该网络… | Google、OpenAI | Haolang Zhao |
| 13 | [AI agents write the fastest GPU molecular dynamics engine](http://arxiv.org/abs/2612.15283v1) | 当AI编码代理的唯一限制是遵守物理定律时，它们可以编写出比我们所知的最快GPU代码还要快的分子动力学（MD）引擎：从2009年ACEMD代码的源代码开始，多达20个代理并行工作，在约49小时内编写出了… | NVIDIA、MIT | Gianni De Fabritiis |
| 14 | [Graph-Coupled Cyber-Operations Planning: A Colored Petri-Net…](http://arxiv.org/abs/2612.15265v1) | 规划红队行动需要根据不完整且不断变化的观察结果来选择行动。我们介绍了SPELL，这是一个用于支持授权网络评估的智能体软件系统，并研究了其规划和操作记忆子系统。生产合同的验证、通过执行来保持绑定以及集成… | CAS、TRI | Kristina Bodeman |
| 15 | [HarnessWorld: Learning to Look Ahead for Efficient Recursive…](http://arxiv.org/abs/2612.15249v1) | 通过修订控制其行为的软件，递归自我改进使代理能够实现线束设计的部分自动化。跨任务测试候选编辑需要重复的模型调用和环境交互。在每个基准测试中，它将得分任务执行次数减少了 60% 以上，在 AppWorl… | TRI | Jiakang Yu |
| 16 | [CCVABench: Evaluating Virtual Agents in Telecom Contact Cent…](http://arxiv.org/abs/2612.15236v1) | 联络中心在将组织与客户联系起来方面发挥着重要作用，而引入由大语言模型驱动的虚拟代理则蕴含着巨大的商业潜力。然而，客户服务从根本上说是一项复杂的多目标任务：虚拟客服代表不仅要解决客户的请求，还要遵守既定… | MIT、CAS | Zhijian Chen |
| 17 | [Rethinking Search Agents Beyond Weights: Harness Evolution v…](http://arxiv.org/abs/2612.15230v1) | 搜索代理的开放网络能力不仅取决于模型权重，还取决于其Harness，这促使了测试时Harness递归自我改进（Harness RSI）。然而，将现有方法应用于开放式网络搜索会在验证、归因和编辑方面带来… | TRI | Xikai Liu |
| 18 | [OTKnow: Measuring Closed-Book Factual Knowledge of Operation…](http://arxiv.org/abs/2612.15217v1) | 在基于大语言模型 (LLM) 的代理能够安全地操作和配置运营技术 (OT) 设备之前，我们需要仅根据其训练数据来衡量它们对这些设备的基准知识。现有的基准测试使用密切相关的方法或适用于类似领域，但所审查… | Mila、TRI | Gary Hahn |
| 19 | [Static Benchmarks Are Not Enough: The Need for Dynamic, Adve…](http://arxiv.org/abs/2612.15167v1) | 医疗生成式AI的安全评估仍然依赖于使用固定目标、固定环境和总分值的静态基准。这些测试支持回归和比较，但对于已部署、使用工具的医疗代理（处理受保护健康信息（PHI）、摄入受攻击者影响的内容以及应用基于角… | TRI | Harini Dandu |
| 20 | [Fairness in Cooperative Coevolution: Ownership, Order, and S…](http://arxiv.org/abs/2612.15159v1) | 许多复杂的优化问题可分解为耦合的子问题，而合作协同进化（CC）通过分解和资源分配来利用这种结构。基于贡献的CC更青睐近期收益较高的子问题，尽管近期收益可能会低估延迟价值，而这种价值可能在变得可观察之前… | FAIR、CAS | Shengchang Li |

### 论文详情

<details>
<summary><b>1. On the science of autonomous research and discovery I</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tianze Jiang、Dayal Singh Kalra、Dhruva Karkada、Ethan Lake、Noam Levi 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-09T18:59:03Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.15488v1](http://arxiv.org/abs/2612.15488v1) |

**📝 摘要概括：**

> 我们提出了一种旨在评估多智能体自主研究系统（MARS）的框架，其中一个智能体或由多个智能体组成的系统通过爬山法来完成代码优化任务。我们将 MARS 的性能分解为可衡量的指标：(i) 持续学习、(ii) 想法多样性以及 (iii) 多智能体加速。在我们的合成模型中，我们发现，经过调优的单个智能体几乎总是比多智能体团队具有更高的计算效率，而计算……

</details>

<details>
<summary><b>2. AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Congrong Xu、Siyuan Bian、Jun Gao |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-09T18:58:34Z |
| **关键词** | `Agentic` · `RAG` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.15487v1](http://arxiv.org/abs/2612.15487v1) |

**📝 摘要概括：**

> GPT-6 Astra 等前沿编码代理现在可以将整个房间编写为 Blender 程序，这使它们成为从照片或视频进行实景到模拟（Real2Sim）重建的有前景途径。这些代理在一个反馈-优化循环中工作：它们渲染场景，将其与输入进行比较，然后编辑场景程序。项目页面位于 https://kevinxu02.github.io/real2sim-indoor-site/aha3d/。

</details>

<details>
<summary><b>3. Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xvyuan Liu、Honglin Zhang、Zhiheng Zheng、Zhaolu Wang、Zhuohang Li 等（共 24 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT |
| **发布时间** | 2026-12-09T18:51:44Z |
| **关键词** | `Reasoning` · `Reinforcement Learning` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.15470v1](http://arxiv.org/abs/2612.15470v1) |

**📝 摘要概括：**

> 通过在线强化学习，将通用视觉-语言模型转化为原生机器人使用型智能体，有望在无需演示或定制动作头的情况下，实现推理与物理控制的统一。然而，现有的端到端强化学习（RL）管道会将过去的每个帧和想法串联成一个不断增长的记录，在LIBERO上耗费3.3万H100 GPU小时，同时达到25.6万的上下文限制，而蒸馏管道则依赖于闭源教师和……

</details>

<details>
<summary><b>4. From Predicting to Deciding:A Causal Agentic Framework for Conversational Intervention Analysis in Retail</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Sourish Dey |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-09T18:15:47Z |
| **关键词** | `Agentic` · `RAG` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.15411v1](http://arxiv.org/abs/2612.15411v1) |

**📝 摘要概括：**

> 大型语言模型（LLM）代理正日益被用作业务数据的自然语言接口，但它们所调用的分析通常是预测性的，而非干预性的。“我应该采取哪项措施，力度应有多大？”等业务问题无法通过历史相关性得到可靠的答案：在节假日前后开展的促销活动看起来可能比实际效果更好。这篇应用性论文提供了一个可复现的模板……

</details>

<details>
<summary><b>5. Coding Agents Can Hide and Restore Facts in Model Weights</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Avinash Goutham Aluguvelly |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-09T18:06:25Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.15395v1](http://arxiv.org/abs/2612.15395v1) |

**📝 摘要概括：**

> 编码代理现在可以直接编辑语言模型的权重。我们展示了这样一个智能体可以在一个经过小规模微调的模型中隐藏事实，而无需进行任何梯度训练，并且第二个智能体仅在获得编辑后的权重的情况下通常可以恢复这些事实。如果由一个有能力的代理进行的审计未能恢复任何内容，这并不表明事实已被删除，而应报告为恢复失败。

</details>

<details>
<summary><b>6. cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shiwali Mohan、Nate Derbinsky |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、TRI |
| **发布时间** | 2026-12-09T17:57:29Z |
| **关键词** | `Reasoning` · `Planning` |
| **原文链接** | [http://arxiv.org/abs/2612.15388v1](http://arxiv.org/abs/2612.15388v1) |

**📝 摘要概括：**

> 大型语言模型（LLM）使代理能够处理复杂的现实世界交互，但在需要根据严格规则进行多步推理的任务中，它们仍然不可靠：随着复杂性的增加，准确性会下降，每次运行的输出都会有所不同，而且决策无法进行审计。神经符号人工智能通过将大语言模型与显式表示和符号推理相结合来解决这些问题，并在从法律到……的多个领域取得了出色的成果。

</details>

<details>
<summary><b>7. Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Di Zhu、Zihan Chen、Lei Nico Zheng |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-09T17:46:54Z |
| **关键词** | `Multi-Agent` · `LLM Agent` · `Reasoning` |
| **原文链接** | [http://arxiv.org/abs/2612.15369v1](http://arxiv.org/abs/2612.15369v1) |

**📝 摘要概括：**

> 递归集体智能（RCI）是递归自我改进的集体对应物：一组大型语言模型（LLM）智能体基于其自身的已验证讨论进行训练，一代又一代，其在具有分布式信息任务上的准确性在没有答案标签的情况下不断提高。我们想知道这样一个多智能体系统会学到什么。在隐藏特征任务中，RCI消除了沟通障碍，并保留了成员的推理……

</details>

<details>
<summary><b>8. CATCH: Counterfactual Assessment of Trajectory Context Handling for Long-Horizon Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jinhao Chen、Xinyu Li、Qinyi Jiang、Tianyu Wo |
| **所属机构** | Beihang University；Shanghai Jiao Tong University；Renmin University of China |
| **顶级机构标签** | Shanghai Jiao Tong University、Renmin University、Beihang University |
| **发布时间** | 2026-12-09T17:45:27Z |
| **关键词** | `Retrieval` · `Benchmark` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.15367v1](http://arxiv.org/abs/2612.15367v1) |

**📝 摘要概括：**

> 长视界智能体必须在知道不断演变的轨迹中哪些部分至关重要之前，先决定保留哪些内容。现有的长上下文和记忆评估通常会在证据选择过程中透露查询内容，或者只对最终结果进行评分，因此难以区分状态不可用、读取失败和状态到行动的执行不正确。CATCH 将上下文管理重新定义为在……后期保留可操作、与决策相关的状态。

</details>

<details>
<summary><b>9. EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ziyan Jiang、Yang Li、Zeyu Leo Liu、Ye Liu、Shiyu Chang 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-09T17:32:16Z |
| **关键词** | `Agentic` · `Reasoning` · `Reinforcement Learning` · `RAG` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.15347v1](http://arxiv.org/abs/2612.15347v1) |

**📝 摘要概括：**

> 自然语言提示可以指导语言模型智能体的训练，但其有用性取决于智能体的当前策略，并且会随着学习的进展而发生变化。因此，一个核心挑战是如何利用任务结果的反馈，使提示适应不断发展的智能体。针对两项智能体任务（Search-QA 和 WebShop）和六项数学推理基准进行的实验表明，在各种规模的模型中，与 RLSD 基线相比均有改进，提升幅度高达 $5…

</details>

<details>
<summary><b>10. Multiplicity Amnesia and Paralysis in LLM Data Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Peter S. Eldridge、Mateusz Faltyn、Minh Nguyen |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-09T17:19:37Z |
| **关键词** | `LLM Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.15333v1](http://arxiv.org/abs/2612.15333v1) |

**📝 摘要概括：**

> 具有数据仓库SQL访问权限的LLM代理会测试许多子组假设，并报告最引人注目的假设。我们研究了两种失败模式：未得到辅助的代理无法统计其测试次数并报告了噪声（多重性遗忘），而一些被提示要严谨的代理过度校正并几乎未报告任何内容（多重性瘫痪）。对于前沿模型而言，大多数保护来自具有正确分层统计数据的程序性提示，以及预先……

</details>

<details>
<summary><b>11. WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jianjie Fang、Xin Zhang、Peizhi Tang、Zhiheng Zheng、Zhaolu Wang 等（共 19 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、TRI |
| **发布时间** | 2026-12-09T17:04:13Z |
| **关键词** | `Multi-Agent` · `Agentic` · `Simulation` · `Embodied AI` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.15307v1](http://arxiv.org/abs/2612.15307v1) |

**📝 摘要概括：**

> 要将现实世界的观察或用户指令转化为持久的交互式世界，需要围绕一个不断演化的状态，统一空间结构、物理因果关系、持续编辑和实时逼真合成。我们隆重推出 WorldScape 3.0，这是一个基于现实的智能体世界建模框架，建立在可执行、有版本控制且可扩展的白盒场景表示之上，提供四项核心功能：(1) 开放式智能体……

</details>

<details>
<summary><b>12. Shared roots, national divides: Mapping the commercial data supply network for large language models</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Haolang Zhao、Yunbo Long、Alexandra Brintrup |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Google、OpenAI、Anthropic |
| **发布时间** | 2026-12-09T16:58:57Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.15301v1](http://arxiv.org/abs/2612.15301v1) |

**📝 摘要概括：**

> 我们尚未对大型语言模型（LLM）开发商的数据供应链结构进行分析，因此对LLM供应链中的关键依赖性了解有限。我们利用多个公开来源重建了商业供应网络，以评估共同依赖性带来的风险，并追踪跨境采购模式。该网络不仅提供了商业数据供应、其共同风险和地缘政治结构的系统性视图……

</details>

<details>
<summary><b>13. AI agents write the fastest GPU molecular dynamics engine</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Gianni De Fabritiis、Stefan Doerr |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NVIDIA、MIT |
| **发布时间** | 2026-12-09T16:48:21Z |
| **关键词** | `AI Agent` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.15283v1](http://arxiv.org/abs/2612.15283v1) |

**📝 摘要概括：**

> 当AI编码代理的唯一限制是遵守物理定律时，它们可以编写出比我们所知的最快GPU代码还要快的分子动力学（MD）引擎：从2009年ACEMD代码的源代码开始，多达20个代理并行工作，在约49小时内编写出了一个GPU引擎acemd-engine，并且可以自由更改任何算法。一个他们无法修改的验证器只有在以下情况下才会接受某个版本：其能量和……

</details>

<details>
<summary><b>14. Graph-Coupled Cyber-Operations Planning: A Colored Petri-Net Planner over a Property-Graph Operational Memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Kristina Bodeman、Mattias Gaalnander、Dalton Duvio、Marko Orescanin |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-09T16:35:22Z |
| **关键词** | `Agentic` · `Planning` · `Memory` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.15265v1](http://arxiv.org/abs/2612.15265v1) |

**📝 摘要概括：**

> 规划红队行动需要根据不完整且不断变化的观察结果来选择行动。我们介绍了SPELL，这是一个用于支持授权网络评估的智能体软件系统，并研究了其规划和操作记忆子系统。生产合同的验证、通过执行来保持绑定以及集成的时间性重新验证仍有待解决。

</details>

<details>
<summary><b>15. HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jiakang Yu、Yun Chen、Jian Yang、Pinyan Lu、Guanhua Chen |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-09T16:27:07Z |
| **关键词** | `RAG` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.15249v1](http://arxiv.org/abs/2612.15249v1) |

**📝 摘要概括：**

> 通过修订控制其行为的软件，递归自我改进使代理能够实现线束设计的部分自动化。跨任务测试候选编辑需要重复的模型调用和环境交互。在每个基准测试中，它将得分任务执行次数减少了 60% 以上，在 AppWorld 上将端到端 GPU 小时数减少了 44.2%，在 ScienceWorld 上减少了 42.9%。

</details>

<details>
<summary><b>16. CCVABench: Evaluating Virtual Agents in Telecom Contact Centers under Standard Operating Procedures</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zhijian Chen、Rui Huang、Antonio De Domenico、Jingxuan Li、Mohamed Sana 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS |
| **发布时间** | 2026-12-09T16:20:10Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.15236v1](http://arxiv.org/abs/2612.15236v1) |

**📝 摘要概括：**

> 联络中心在将组织与客户联系起来方面发挥着重要作用，而引入由大语言模型驱动的虚拟代理则蕴含着巨大的商业潜力。然而，客户服务从根本上说是一项复杂的多目标任务：虚拟客服代表不仅要解决客户的请求，还要遵守既定的标准操作程序（SOP）。SOP（以技能的形式）和任务是开源的。

</details>

<details>
<summary><b>17. Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xikai Liu、Chunyang Li、Yingxin Li、Kaiyu Jiang、Bin Wen 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-09T16:17:22Z |
| **关键词** | `Planning` · `Retrieval` · `Benchmark` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.15230v1](http://arxiv.org/abs/2612.15230v1) |

**📝 摘要概括：**

> 搜索代理的开放网络能力不仅取决于模型权重，还取决于其Harness，这促使了测试时Harness递归自我改进（Harness RSI）。然而，将现有方法应用于开放式网络搜索会在验证、归因和编辑方面带来挑战：静默检索失败和存在噪声的评判分数会削弱验证效果，没有因果排序的耦合层会使失败归因变得复杂，冗长且存在噪声的执行……

</details>

<details>
<summary><b>18. OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Gary Hahn、Samuel Hildebrand、Patience Yockey、Ethan Holland、Aaron Werth 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Mila、TRI |
| **发布时间** | 2026-12-09T16:05:04Z |
| **关键词** | `RAG` · `Retrieval` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.15217v1](http://arxiv.org/abs/2612.15217v1) |

**📝 摘要概括：**

> 在基于大语言模型 (LLM) 的代理能够安全地操作和配置运营技术 (OT) 设备之前，我们需要仅根据其训练数据来衡量它们对这些设备的基准知识。现有的基准测试使用密切相关的方法或适用于类似领域，但所审查的基准测试均未将对可操作OT设备事实（设置、命令、点映射）的闭卷记忆与Oracle-RAG控制条件相结合。然而，Oracle-RAG……

</details>

<details>
<summary><b>19. Static Benchmarks Are Not Enough: The Need for Dynamic, Adversarial Evaluation of PHI-Handling Medical Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Harini Dandu、Varun Vankineni |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-09T15:35:58Z |
| **关键词** | `Retrieval` · `Benchmark` · `Evaluation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.15167v1](http://arxiv.org/abs/2612.15167v1) |

**📝 摘要概括：**

> 医疗生成式AI的安全评估仍然依赖于使用固定目标、固定环境和总分值的静态基准。这些测试支持回归和比较，但对于已部署、使用工具的医疗代理（处理受保护健康信息（PHI）、摄入受攻击者影响的内容以及应用基于角色和上下文的访问策略）而言，所提供的证据并不充分。此外，我们提出了一种评估阶梯，该阶梯……

</details>

<details>
<summary><b>20. Fairness in Cooperative Coevolution: Ownership, Order, and Share</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shengchang Li、Hao Dai、Peilan Xu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | FAIR、CAS、TRI |
| **发布时间** | 2026-12-09T15:33:03Z |
| **关键词** | `Multi-Agent` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.15159v1](http://arxiv.org/abs/2612.15159v1) |

**📝 摘要概括：**

> 许多复杂的优化问题可分解为耦合的子问题，而合作协同进化（CC）通过分解和资源分配来利用这种结构。基于贡献的CC更青睐近期收益较高的子问题，尽管近期收益可能会低估延迟价值，而这种价值可能在变得可观察之前就消失了。一项针对基于大型语言模型（LLM）的多智能体系统的案例研究进一步表明，最小服务……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-11-01 | 0 篇 | [2026-11-01.md](daily/2026-11-01.md) |
| 2026-10-31 | 17 篇 | [2026-10-31.md](daily/2026-10-31.md) |
| 2026-10-30 | 0 篇 | [2026-10-30.md](daily/2026-10-30.md) |
| 2026-10-29 | 20 篇 | [2026-10-29.md](daily/2026-10-29.md) |
| 2026-10-28 | 20 篇 | [2026-10-28.md](daily/2026-10-28.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-10 10:10 UTC*
