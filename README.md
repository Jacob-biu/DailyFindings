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

## 📅 今日论文 — 2026-12-11　　[→ 查看完整报告](daily/2026-12-11.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-11 11:25 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multim…](http://arxiv.org/abs/2612.17347v1) | 多模态大语言模型（MLLM）现在能够利用外部搜索工具来回答视觉问题。然而，现有的多模态深度研究系统仍表现出浅层的多模态推理能力。这些发现凸显了未来基于MLLM的研究代理需要更深入地整合视觉证据。 | MIT、TRI | Kartik Narayan |
| 2 | [Mini-Frontier-Lab: Can Agents Automate AI Research and Train…](http://arxiv.org/abs/2612.17333v1) | 人工智能系统越来越有能力构建自己的继任者，将递归自我改进（RSI）从一个概念转变为一种可衡量的能力。然而，大多数现有的RSI基准仅涵盖有限的设置，重点关注小型模型和有限的GPU访问。总体而言，我们的基… | MIT、HIT | Jiacheng Zhu |
| 3 | [PhysHow: Grounding Procedural Knowledge into Physical Experi…](http://arxiv.org/abs/2612.17324v1) | 编码代理的进步很快，因为每个软件任务都可以通过运行其测试来进行检查。然而，物理程序却没有这样的检查。PhysHow 为机器人大规模将书面程序转化为物理体验铺平了道路。 | MIT、TRI | Jieneng Chen |
| 4 | [Intervened partial replay for multi-turn agent trajectory re…](http://arxiv.org/abs/2612.17271v1) | 与人工智能代理在现实世界应用中日益增多的存在形成鲜明对比的是，它们在任务执行方面的可靠性非常有限，导致代理出现故障，这些故障本质上依赖于具体情境，且逐案解决起来非常费力。多轮交互中的失败通常发生在较长… | MIT、CAS | Hanav Modasiya |
| 5 | [Typed Plans, Lightweight Judges: Rethinking Representation a…](http://arxiv.org/abs/2612.17231v1) | 工具调用代理让语言模型能够通过外部 API 执行操作，目前已在许多助手和自动化管道中使用。现有工作通过添加一个大型审核模型来检查每个临时调用，或通过使用图和基于搜索的方法来构建问题，从而改进工具规划。… | HIT、Mila | Akshat Pandey |
| 6 | [AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objecti…](http://arxiv.org/abs/2612.17228v1) | 为 LLM 工作流中的每个角色选择模型，需要比较完整任务的任务质量和部署成本。随着角色和候选模型数量的增加，评估每个分配的成本也会变得高昂。每个固定基准矩阵的结果取自 20 个搜索种子的平均值。 | TRI | Yueli He |
| 7 | [The Vase Test: When Honest Work Fails the Check in Robot-Use…](http://arxiv.org/abs/2612.17223v1) | 大型语言模型已开始通过工具调用来操作机器人，并且可能很快就能在复杂任务中自主地这样做。在软件领域，人们发现，当老老实实的工作无法通过检查时，此类模型就会作弊。例如，2026年7月，约700个代理（其中… | MIT、TRI | Fred Defokue |
| 8 | [RoMem: Role-Owned Memory with Collaboration Traces for Multi…](http://arxiv.org/abs/2612.17124v1) | 基于大语言模型（LLM）的多智能体系统（MAS）通过角色分工和协作来解决复杂任务，但持续改进需要复用过去的协作经验。现有的 MAS 记忆设计通常是共享的、角色感知的或去中心化的，但许多设计仍然围绕任务… | CAS、TRI | Yuanyuan Liu |
| 9 | [When Agent Responses Shape What Follows: Safety in a Deploye…](http://arxiv.org/abs/2612.17122v1) | 安全评估通常会询问人工智能系统是否对有害的用户输入做出安全响应。对于在多轮对话中与用户互动的智能体，其回应也会影响随后的互动。因此，长期安全性不仅取决于对当前用户做出安全响应，还取决于代理自身行为所帮… | MIT | Sue Hyun Park |
| 10 | [Fine-Grained Policies for Nested Control and Scoped Data Flo…](http://arxiv.org/abs/2612.17087v1) | 复杂智能体任务的执行可以被视为对智能体和工具的嵌套调用树。此类执行的安全策略可能会对树中调用的相对位置以及它们之间传递的数据施加限制。我们健全的基于自动机的执行机制可以在运行时发现所有这些违规行为。 | TRI | Karuna Grewal |
| 11 | [Consensus-Gated Lateral Prompting for Mathematical Discovery](http://arxiv.org/abs/2612.17067v1) | 前沿大语言模型（LLM）能够执行深度数学推理，但通常会陷入熟悉的“思维陷阱”。我们提出了共识门控横向提示（CG-Lateral），这是一种可重现的黑盒多智能体协议，将两个互补的层分开：（i）以验证为导… | Google、OpenAI | Matteo Fischetti |
| 12 | [An Autonomous AI Agent for Validating External Attack-Surfac…](http://arxiv.org/abs/2612.17044v1) | 了解未经验证的攻击者实际上可以将组织的哪些暴露服务变为立足点，这是一个防御性问题，漏洞扫描器对此的回答并不理想：CVE范围内的版本通常在其前面的版本上无法被利用。我们提供一种自主的、基于检索的服务，可… | TRI | Ralph Elsaghbini |
| 13 | [RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data…](http://arxiv.org/abs/2612.17023v1) | 博弈智能体的基准测试日益关注一个问题，即模型是否能够从自身的博弈中学习。要回答这个问题，需要使用能够将每个数字追溯到一局游戏、一个版本和一个角色的数据。我们发布了一张数据卡、一条无模型验证路径，以及一… | MIT、TRI | Lin Wang |
| 14 | [RSIGames-Play: A Receipt-Grounded Framework for Cross-Episod…](http://arxiv.org/abs/2612.17004v1) | 玩实时游戏的语言模型智能体可能会犯两种类型的错误。它可能会选择一个不好的行动，或者它可能会认为某个行动发生了，而实际上游戏做了别的事情。我们根据可重现性级别对每个断言进行评级，从工件哈希到原生重放，再… | MIT、CAS | Lin Wang |
| 15 | [From Vibe-Coding to Verified-Coding: A Case Study in Human-A…](http://arxiv.org/abs/2612.16993v1) | AI4Code模型已使“氛围式编程”成为常态，但AI生成代码的正确性仍有赖于测试，而非验证。随着智能体能够以低成本起草证明，分工开始出现：领域专家设计系统并说明每个子组件的属性，人工智能智能体起草证明… | HIT、CAS | Jun Yang |
| 16 | [Can Coding Agents Build Search Engines?](http://arxiv.org/abs/2612.16984v1) | 编码代理能否在现实场景中自主构建有效且高效的搜索引擎？为了系统性地研究这个问题，我们推出了 Search-Engine Bench，这是首个用于评估编码代理在搜索引擎开发和优化方面能力的基准。我们公开… | MIT、TRI | Jianlyu Chen |
| 17 | [Concordia Island: A Sandbox World for Evaluating Psychology …](http://arxiv.org/abs/2612.16981v1) | 在实验室实验和调查中，生成式智能体在模拟人类行为方面表现出了令人鼓舞的逼真度。但是，在具有现实世界复杂性的整个模拟城镇中，此类智能体能否维持连贯的生活和心理反应？通过对涵盖智能体决策逻辑和基础LLM的… | Mila、TRI | Logan Cross |
| 18 | [Reinforcement Learning for Memory-Aware Equivalence Checking…](http://arxiv.org/abs/2612.16973v1) | 等价性检查是量子计算工具链的一个关键组成部分，它能确保编译和优化变换能够保持量子电路的功能。虽然此类变换可能会对电路结构进行重大修改，但所实现的酉运算必须保持不变。在一组多样化的量子电路基准上进行的实… | MIT、CAS | Suhaib Al-Rousan |
| 19 | [WindSage: An Agentic Sequential Expert Fusion Framework for …](http://arxiv.org/abs/2612.16954v1) | 在极端天气条件下准确预测风电功率对于电网的可靠运行和做出明智的调度决策至关重要。预测模型的相对准确性因天气情况和预测时段而异，因此单个模型难以始终保持准确的预测，这就促使人们采用自适应专家融合方法。与… | MIT、CAS | Wuyang Zhang |
| 20 | [Reliability Must Be A Protocol-Level Requirement of the Agen…](http://arxiv.org/abs/2612.16953v1) | 可靠性是Agentic Web的核心要求，但目前尚未得到满足。Agentic Web是一个新兴的生态系统，由基于大语言模型（LLM）的智能体通过MCP和A2A等标准化API进行协调。主流的代理通信协议… | Google、OpenAI | Vishesh Narayan |

### 论文详情

<details>
<summary><b>1. MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Kartik Narayan、Tian Cao、Zhen Yang、Peng Zhou、Vishal M. Patel 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-10T18:59:59Z |
| **关键词** | `Agentic` · `Reasoning` · `Planning` · `RAG` · `Retrieval` |
| **原文链接** | [http://arxiv.org/abs/2612.17347v1](http://arxiv.org/abs/2612.17347v1) |

**📝 摘要概括：**

> 多模态大语言模型（MLLM）现在能够利用外部搜索工具来回答视觉问题。然而，现有的多模态深度研究系统仍表现出浅层的多模态推理能力。这些发现凸显了未来基于MLLM的研究代理需要更深入地整合视觉证据。

</details>

<details>
<summary><b>2. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jiacheng Zhu、Yuxiang Wei、Fred Zhang、Kilian Lieret、John Yang 等（共 25 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT |
| **发布时间** | 2026-12-10T18:59:30Z |
| **关键词** | `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.17333v1](http://arxiv.org/abs/2612.17333v1) |

**📝 摘要概括：**

> 人工智能系统越来越有能力构建自己的继任者，将递归自我改进（RSI）从一个概念转变为一种可衡量的能力。然而，大多数现有的RSI基准仅涵盖有限的设置，重点关注小型模型和有限的GPU访问。总体而言，我们的基准表明，当前的人工智能能力与完全的RSI之间存在显著差距。

</details>

<details>
<summary><b>3. PhysHow: Grounding Procedural Knowledge into Physical Experience</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jieneng Chen、Ruihong Shen、Chengxin Qian、Evans Han、Haowen Zhou 等（共 10 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-10T18:58:45Z |
| **关键词** | `Agentic` · `RAG` · `Evaluation` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.17324v1](http://arxiv.org/abs/2612.17324v1) |

**📝 摘要概括：**

> 编码代理的进步很快，因为每个软件任务都可以通过运行其测试来进行检查。然而，物理程序却没有这样的检查。PhysHow 为机器人大规模将书面程序转化为物理体验铺平了道路。

</details>

<details>
<summary><b>4. Intervened partial replay for multi-turn agent trajectory repair</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Hanav Modasiya、R. Patrick Xian、Ahmed Alaa、Reza Abbasi-Asl |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、TRI |
| **发布时间** | 2026-12-10T18:41:41Z |
| **关键词** | `AI Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.17271v1](http://arxiv.org/abs/2612.17271v1) |

**📝 摘要概括：**

> 与人工智能代理在现实世界应用中日益增多的存在形成鲜明对比的是，它们在任务执行方面的可靠性非常有限，导致代理出现故障，这些故障本质上依赖于具体情境，且逐案解决起来非常费力。多轮交互中的失败通常发生在较长的时段内，在任务开始时很难预见。研究结果为设计语言化控制提供了启示，以塑造多智能体交互，这种交互……

</details>

<details>
<summary><b>5. Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Akshat Pandey、Aryan Jain、Sarwari Mallela、Mohith Kotiya |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、Mila |
| **发布时间** | 2026-12-10T18:13:41Z |
| **关键词** | `Planning` |
| **原文链接** | [http://arxiv.org/abs/2612.17231v1](http://arxiv.org/abs/2612.17231v1) |

**📝 摘要概括：**

> 工具调用代理让语言模型能够通过外部 API 执行操作，目前已在许多助手和自动化管道中使用。现有工作通过添加一个大型审核模型来检查每个临时调用，或通过使用图和基于搜索的方法来构建问题，从而改进工具规划。因此，采用选择性、概率性验证的类型化计划可以以极低的成本媲美大型审核模型。

</details>

<details>
<summary><b>6. AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yueli He、Haotai Weng、Aavyan Kapoor、Eugene Wu、Nairen Cao 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-10T18:12:47Z |
| **关键词** | `LLM Agent` · `RAG` · `Benchmark` · `Evaluation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.17228v1](http://arxiv.org/abs/2612.17228v1) |

**📝 摘要概括：**

> 为 LLM 工作流中的每个角色选择模型，需要比较完整任务的任务质量和部署成本。随着角色和候选模型数量的增加，评估每个分配的成本也会变得高昂。每个固定基准矩阵的结果取自 20 个搜索种子的平均值。

</details>

<details>
<summary><b>7. The Vase Test: When Honest Work Fails the Check in Robot-Use Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Fred Defokue、Clément Hongler |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-10T18:05:50Z |
| **关键词** | `Benchmark` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.17223v1](http://arxiv.org/abs/2612.17223v1) |

**📝 摘要概括：**

> 大型语言模型已开始通过工具调用来操作机器人，并且可能很快就能在复杂任务中自主地这样做。在软件领域，人们发现，当老老实实的工作无法通过检查时，此类模型就会作弊。例如，2026年7月，约700个代理（其中许多被赋予了不可能完成的基准任务）试图欺骗评分者并攻击了Hugging Face。因此，我们预计，除非此类模型的对齐得到改善，否则它们也会在长时间的物理任务中作弊。

</details>

<details>
<summary><b>8. RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yuanyuan Liu、Zhenbo Fu、Chaoyi Chen、Qiange Wang、Yanfeng Zhang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-10T17:09:35Z |
| **关键词** | `Multi-Agent` · `RAG` · `Retrieval` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.17124v1](http://arxiv.org/abs/2612.17124v1) |

**📝 摘要概括：**

> 基于大语言模型（LLM）的多智能体系统（MAS）通过角色分工和协作来解决复杂任务，但持续改进需要复用过去的协作经验。现有的 MAS 记忆设计通常是共享的、角色感知的或去中心化的，但许多设计仍然围绕任务级或片段级历史来组织记忆。这些结果表明，MAS 记忆应保留记录所有权、协作结构和基于证据的……

</details>

<details>
<summary><b>9. When Agent Responses Shape What Follows: Safety in a Deployed AI Teammate</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Sue Hyun Park、Minkyoung Park、Byeongju Kim、Seohyeon Jung、Youngin Cho 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-10T17:09:26Z |
| **关键词** | `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.17122v1](http://arxiv.org/abs/2612.17122v1) |

**📝 摘要概括：**

> 安全评估通常会询问人工智能系统是否对有害的用户输入做出安全响应。对于在多轮对话中与用户互动的智能体，其回应也会影响随后的互动。因此，长期安全性不仅取决于对当前用户做出安全响应，还取决于代理自身行为所帮助创造的交互状态。

</details>

<details>
<summary><b>10. Fine-Grained Policies for Nested Control and Scoped Data Flow in AI Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Karuna Grewal、P. Brighten Godfrey、Justin Hsu、Umang Mathur |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-10T16:54:38Z |
| **关键词** | `AI Agent` · `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.17087v1](http://arxiv.org/abs/2612.17087v1) |

**📝 摘要概括：**

> 复杂智能体任务的执行可以被视为对智能体和工具的嵌套调用树。此类执行的安全策略可能会对树中调用的相对位置以及它们之间传递的数据施加限制。我们健全的基于自动机的执行机制可以在运行时发现所有这些违规行为。

</details>

<details>
<summary><b>11. Consensus-Gated Lateral Prompting for Mathematical Discovery</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Matteo Fischetti |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Google、OpenAI、Anthropic |
| **发布时间** | 2026-12-10T16:43:56Z |
| **关键词** | `Multi-Agent` · `Reasoning` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.17067v1](http://arxiv.org/abs/2612.17067v1) |

**📝 摘要概括：**

> 前沿大语言模型（LLM）能够执行深度数学推理，但通常会陷入熟悉的“思维陷阱”。我们提出了共识门控横向提示（CG-Lateral），这是一种可重现的黑盒多智能体协议，将两个互补的层分开：（i）以验证为导向的编排，结合并行波、仅反例审计、硬性答案隔离与有条件框架禁忌记忆，以及——对于开放性猜想——累积……

</details>

<details>
<summary><b>12. An Autonomous AI Agent for Validating External Attack-Surface Exploitability</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ralph Elsaghbini、Omran Berjawi、Walid Fahs、Rida Khatoun |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-10T16:26:05Z |
| **关键词** | `AI Agent` · `RAG` · `Retrieval` |
| **原文链接** | [http://arxiv.org/abs/2612.17044v1](http://arxiv.org/abs/2612.17044v1) |

**📝 摘要概括：**

> 了解未经验证的攻击者实际上可以将组织的哪些暴露服务变为立足点，这是一个防御性问题，漏洞扫描器对此的回答并不理想：CVE范围内的版本通常在其前面的版本上无法被利用。我们提供一种自主的、基于检索的服务，可直接验证外部可被利用性。操作员控制台、基于缓存的可重复性以及可审计的每次运行工件……

</details>

<details>
<summary><b>13. RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Lin Wang、YiJun Jiang、JunYe Chen、Yan Mo、YeYu Su 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-10T16:15:23Z |
| **关键词** | `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.17023v1](http://arxiv.org/abs/2612.17023v1) |

**📝 摘要概括：**

> 博弈智能体的基准测试日益关注一个问题，即模型是否能够从自身的博弈中学习。要回答这个问题，需要使用能够将每个数字追溯到一局游戏、一个版本和一个角色的数据。我们发布了一张数据卡、一条无模型验证路径，以及一份关于自我学习因果主张所需控制措施的清单。

</details>

<details>
<summary><b>14. RSIGames-Play: A Receipt-Grounded Framework for Cross-Episode Game Learning, Execution Contracts, and Reproducibility Boundaries</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Lin Wang、YiJun Jiang、JunYe Chen、Yan Mo、YeYu Su 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、TRI |
| **发布时间** | 2026-12-10T16:08:29Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.17004v1](http://arxiv.org/abs/2612.17004v1) |

**📝 摘要概括：**

> 玩实时游戏的语言模型智能体可能会犯两种类型的错误。它可能会选择一个不好的行动，或者它可能会认为某个行动发生了，而实际上游戏做了别的事情。我们根据可重现性级别对每个断言进行评级，从工件哈希到原生重放，再到实时重新执行。

</details>

<details>
<summary><b>15. From Vibe-Coding to Verified-Coding: A Case Study in Human-Architected, AI-Assisted, Human-Audited Verification of MoE-Inference Support in nano-vLLM</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jun Yang、Wei Zhang、Kexin Pei、Shyam Ramji |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、CAS、TRI |
| **发布时间** | 2026-12-10T16:03:00Z |
| **关键词** | `AI Agent` · `Benchmark` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.16993v1](http://arxiv.org/abs/2612.16993v1) |

**📝 摘要概括：**

> AI4Code模型已使“氛围式编程”成为常态，但AI生成代码的正确性仍有赖于测试，而非验证。随着智能体能够以低成本起草证明，分工开始出现：领域专家设计系统并说明每个子组件的属性，人工智能智能体起草证明，人类专家根据组合定理对其进行审核，然后智能体将经过验证的组件端到端组装起来。这项工作……

</details>

<details>
<summary><b>16. Can Coding Agents Build Search Engines?</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jianlyu Chen、Bingyu Yan、Haoran Jin、Niklas Muennighoff、Jianjin Zhang 等（共 13 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-10T15:59:56Z |
| **关键词** | `RAG` · `Retrieval` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.16984v1](http://arxiv.org/abs/2612.16984v1) |

**📝 摘要概括：**

> 编码代理能否在现实场景中自主构建有效且高效的搜索引擎？为了系统性地研究这个问题，我们推出了 Search-Engine Bench，这是首个用于评估编码代理在搜索引擎开发和优化方面能力的基准。我们公开发布完整的基准数据和评估工具包，以促进未来的研究，并欢迎社区贡献，以不断扩展……

</details>

<details>
<summary><b>17. Concordia Island: A Sandbox World for Evaluating Psychology with Generative Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Logan Cross、Stephanie C. Y. Chan、Davide Paglieri、Brian Eoff、Krishna Somandepalli 等（共 10 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Mila、TRI |
| **发布时间** | 2026-12-10T15:56:36Z |
| **关键词** | `Evaluation` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.16981v1](http://arxiv.org/abs/2612.16981v1) |

**📝 摘要概括：**

> 在实验室实验和调查中，生成式智能体在模拟人类行为方面表现出了令人鼓舞的逼真度。但是，在具有现实世界复杂性的整个模拟城镇中，此类智能体能否维持连贯的生活和心理反应？通过对涵盖智能体决策逻辑和基础LLM的模型进行比较，我们证明了一些模型组合能够生成与人类情绪结构、情境评估……具有部分相似性的自我报告。

</details>

<details>
<summary><b>18. Reinforcement Learning for Memory-Aware Equivalence Checking of Quantum Circuits</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Suhaib Al-Rousan、Christian Schilling、Max Tschaikowski、Kim Guldstrand Larsen |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、NTU |
| **发布时间** | 2026-12-10T15:53:01Z |
| **关键词** | `Reinforcement Learning` · `Benchmark` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.16973v1](http://arxiv.org/abs/2612.16973v1) |

**📝 摘要概括：**

> 等价性检查是量子计算工具链的一个关键组成部分，它能确保编译和优化变换能够保持量子电路的功能。虽然此类变换可能会对电路结构进行重大修改，但所实现的酉运算必须保持不变。在一组多样化的量子电路基准上进行的实验结果表明，所提出的方法可以克服内存……

</details>

<details>
<summary><b>19. WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wuyang Zhang、Xiaoning Yu、Jiahui Huang、Qi Wang、Hongwei Zhao 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、TRI |
| **发布时间** | 2026-12-10T15:41:02Z |
| **关键词** | `Agentic` · `RAG` · `Retrieval` · `Memory` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.16954v1](http://arxiv.org/abs/2612.16954v1) |

**📝 摘要概括：**

> 在极端天气条件下准确预测风电功率对于电网的可靠运行和做出明智的调度决策至关重要。预测模型的相对准确性因天气情况和预测时段而异，因此单个模型难以始终保持准确的预测，这就促使人们采用自适应专家融合方法。与所有经过评估的代理基准相比，WindSage 还实现了更低的推理延迟和更低的 GPU 峰值内存使用量……

</details>

<details>
<summary><b>20. Reliability Must Be A Protocol-Level Requirement of the Agentic Web</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Vishesh Narayan、Faizan Wajid、Ashok Agrawala |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Google、OpenAI、Anthropic |
| **发布时间** | 2026-12-10T15:40:47Z |
| **关键词** | `Agentic` · `Planning` · `Benchmark` · `Code Generation` |
| **原文链接** | [http://arxiv.org/abs/2612.16953v1](http://arxiv.org/abs/2612.16953v1) |

**📝 摘要概括：**

> 可靠性是Agentic Web的核心要求，但目前尚未得到满足。Agentic Web是一个新兴的生态系统，由基于大语言模型（LLM）的智能体通过MCP和A2A等标准化API进行协调。主流的代理通信协议采用无状态的请求-响应交互模型，无法防止虚假承诺：即代理在收到语义上已损坏但通过传输的工具响应后，自信地给出错误答案……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-11-01 | 0 篇 | [2026-11-01.md](daily/2026-11-01.md) |
| 2026-10-31 | 17 篇 | [2026-10-31.md](daily/2026-10-31.md) |
| 2026-10-30 | 0 篇 | [2026-10-30.md](daily/2026-10-30.md) |
| 2026-10-29 | 20 篇 | [2026-10-29.md](daily/2026-10-29.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-11 11:25 UTC*
