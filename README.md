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

## 📅 今日论文 — 2026-12-25　　[→ 查看完整报告](daily/2026-12-25.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-25 02:11 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [Improving Attacks on Agents with Adversarial Decision Suppor…](http://arxiv.org/abs/2612.40277v1) | 由 LLM 驱动的代理通过使用软件工具来理解和完成长时间运行的任务，从而自主地与世界互动。为了评估此类代理并了解如何使其出现故障（例如，执行不安全的代码或泄露私人信息），红队攻击者必须将对抗性提示与环… | Mila | Roman Belaire |
| 2 | [Certified Robustness for Deep Reinforcement Learning: A Surv…](http://arxiv.org/abs/2612.40271v1) | 深度强化学习 (DRL) 在人工智能 (AI) 中发挥着至关重要的作用，在解决序贯决策问题方面取得了显著进展。对于 DRL 智能体而言，鲁棒性至关重要，它可以抵御导致误导性信号的环境噪声或对抗性噪声。… | MIT、TRI | Zhongrui Zhao |
| 3 | [Exact Information States for Bounded-Budget Multi-Agent Reco…](http://arxiv.org/abs/2612.40230v1) | 协调器将独占资源委派给 $m$ 个代理；异步撤销后，代理 $i$ 最多可执行 $K_i \in \mathbb{N}_0$ 个过时操作。我们研究了在预算$K \in \mathbb{N}_0^m$下的… | MIT、CAS | Wenyan Peng |
| 4 | [LiveDraft: Speculative Revision for Streaming Vision-Languag…](http://arxiv.org/abs/2612.40183v1) | 视觉-语言模型（VLM）被广泛部署在连续视觉流中，用于实时视频解说、主动协助以及动态图形界面和游戏中的实时控制。现有的流式VLM按顺序感知并一次性写入：触发-然后-解码循环从头开始解码每次更新；每次更… | MIT、TRI | Pengan Chen |
| 5 | [Rethinking Conversational Child-Agent Interaction Through th…](http://arxiv.org/abs/2612.40137v1) | 从智能玩具和语音助手到社交机器人，儿童在日常生活中越来越多地接触到对话代理（CA）。这些代理通常由人工智能模型驱动，这些模型旨在支持通用型对话能力，例如响应性和快速轮流发言，但并未明确考虑儿童的沟通和… | CAS、TRI | Xiajie Zhang |
| 6 | [Agentic AI in Project Management](http://arxiv.org/abs/2612.40131v1) | 人工智能（AI）迅速融入组织工作流程，正在引发项目管理（PM）的结构性转型，使运营范式从统计预测和提示驱动的内容合成转向有边界的自主执行。然而，现有文献经常将商业产品术语与底层计算架构混为一谈，模糊了… | HIT、CAS | Carlos J. Costa |
| 7 | [Guiding the Blind: Planning with Non-deterministic Actions w…](http://arxiv.org/abs/2612.40123v1) | 我们考虑一个在有限状态系统中自主行动的智能体，它执行动作来改变系统的状态。从一个唯一的初始状态开始，智能体的任务是执行一系列动作，使系统达到某个目标状态。在本文中，我们提出了一个通用的计划概念，提供了… | MIT | Erika Ábrahám |
| 8 | [State in Plain Words: How Language Reshapes Work Across LLM …](http://arxiv.org/abs/2612.40097v1) | LLM 代理在先前工作的基础上开展工作，无论是恢复自己的任务还是与他人协作。自然语言提供了一种灵活的方式，可以将工作状态贯穿于各个阶段。综上所述，我们的研究结果表明，自然语言如何使代理能够通过重组信息… | MIT、TRI | Yiheng Sun |
| 9 | [Surrogate-Guided Measured Search for Cost-Efficient LLM Serv…](http://arxiv.org/abs/2612.40066v1) | 服务成本是部署大型语言模型的一个主要因素，要以低成本提供服务，就需要选择云实例、服务框架、数值精度、张量并行度以及许多引擎设置。在我们的测量中，前四项选择会将成本最多提高4倍，而在固定堆栈上调整引擎设… | Amazon、NVIDIA | Vishwanath Kumaraswamy |
| 10 | [Code Migration Benchmark: Evaluating AI Models' Autonomous C…](http://arxiv.org/abs/2612.40054v1) | 代码迁移是将一个正常运行的程序从一种语言移植到另一种语言，这是一项高价值但缓慢且有风险的工程任务，涉及旧式 COBOL 系统的现代化以及现代语言之间的转换。我们推出了代码迁移这一基准，用于评估人工智能… | CAS、Mila | Dilhan Salgado |
| 11 | [MEM-GEPA: Experience-Driven Evolution of LLM-Based Agents th…](http://arxiv.org/abs/2612.40020v1) | 代理越来越需要通过反复执行、评估和调整来改进其在复杂任务上的行为。然而，改进尝试通常被视为单独的步骤，因此对于尝试过哪些修改、为什么提出这些修改以及它们产生了什么后果，持久性知识有限。这些结果表明，持… | NVIDIA、MIT | Amin Nikanjam |
| 12 | [TENANT: Tenant-specific Evolution of Nomenclature for Accura…](http://arxiv.org/abs/2612.39876v1) | 企业搜索意图检测存在“方言鸿沟”问题，即由管理员定义的静态元数据无法捕捉特定于租户的别名，而隐私限制又禁止对每个租户的模型进行手动调整。我们提出了 TENANT（Tenant-specific Evo… | TRI | Subhadip Maji |
| 13 | [Scout-and-Probe: Online Label-Free Monitor for Multi-Agent S…](http://arxiv.org/abs/2612.39801v1) | 基于LLM的多智能体系统（MAS）容易受到通过智能体间交互进行的攻击。在智能体的内部激活上进行训练的监督式监视器是有效的检测器，但如果没有预先存在的示例，就无法部署；而无标签监视器通常会用有关攻击的假… | TRI | Terry Feng |
| 14 | [Busy Agents Act Like Humans: Embedding Psychology Experiment…](http://arxiv.org/abs/2612.39769v1) | 经典心理学实验越来越多地被用于研究语言模型智能体，但智能体可能已经从其训练数据中了解了这些实验。通常的解决办法是将实验伪装成一项新任务，但仍然只向智能体单独布置这项任务，而在实际使用中，这样的请求会在… | MIT | Weijie Lyu |
| 15 | [New Record Variational Energy Certificate for FeMoCo via an …](http://arxiv.org/abs/2612.39749v1) | 我们要求两支由人工智能代理组成的团队收紧氮酶铁钼辅因子（FeMoCo）76轨道模型的基态能量界限。虽然确切的能量未知，但每次试波函数都会给出可验证的上界。在D = 2,800时，所有35个初始构型的能… | TRI | Shang Li |
| 16 | [Belief in Hand: Purely Tactile Object Reorientation from Unk…](http://arxiv.org/abs/2612.39744v1) | 我们研究的是纯粹的触觉、以目标为条件的持握物体重定向：一只多指机器人手仅使用关节位置和扭矩测量值，在没有视觉的情况下将物体操纵到期望的目标姿态。与以往的研究不同，我们不向智能体提供有关物体初始姿态的任… | MIT | Lennart Röstel |
| 17 | [A harness for evaluating coding agents that build surrogate …](http://arxiv.org/abs/2612.39727v1) | 常见的工程任务，如优化和不确定性量化，需要大量正向模型求解，对于昂贵的模拟器来说往往不可行。使用机器学习代理来近似这些模拟器，需要预先支付训练成本，以创建一个近似模型，能够在毫秒内计算出正向解。在这种… | FAIR、MIT | Maxwell Bolt |
| 18 | [EditRL: Adapting Coding Agents to Proprietary Code with Stat…](http://arxiv.org/abs/2612.39703v1) | 在公共基准测试中，带有执行反馈的强化学习（RL）提高了编码代理的性能，其中每个任务都附带一个测试。此类反馈可以帮助智能体适应其训练数据中代表性不足的语言和框架。将两者结合起来，pass@1 的提升幅度… | TRI | Vijayaraghavan Murali |
| 19 | [Session Master Kit: Running a Long-Lived Autonomous Loop](http://arxiv.org/abs/2612.39690v1) | 基于大型语言模型（LLM）的编码代理可以工作数小时，但当其上下文窗口已满时，会话就会结束或被总结，此后每次请求都会再次处理窗口中的文本。本文介绍了Session Master Kit，这是一个开源协调… | MIT、TRI | Leszek Sliwko |
| 20 | [WSDM Cup: Writing Agents for Community Notes](http://arxiv.org/abs/2612.39668v1) | Community Notes是一个众包式事实核查系统，允许贡献者在不依赖集中式编辑控制的情况下对误导性信息进行标注。在X上推出后，包括Facebook、Instagram、TikTok和YouTub… | MIT、Mila | Brad Miller |

### 论文详情

<details>
<summary><b>1. Improving Attacks on Agents with Adversarial Decision Support</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Roman Belaire、Ramayya Krishnan |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Mila |
| **发布时间** | 2026-12-24T04:10:04Z |
| **关键词** | `LLM Agent` · `Reasoning` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.40277v1](http://arxiv.org/abs/2612.40277v1) |

**📝 摘要概括：**

> 由 LLM 驱动的代理通过使用软件工具来理解和完成长时间运行的任务，从而自主地与世界互动。为了评估此类代理并了解如何使其出现故障（例如，执行不安全的代码或泄露私人信息），红队攻击者必须将对抗性提示与环境信息相结合，以创建提示注入；例如，目标代理可能容易受到通过电子邮件收件箱进行的操纵……

</details>

<details>
<summary><b>2. Certified Robustness for Deep Reinforcement Learning: A Survey</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zhongrui Zhao、Yanan Cai、Zhigang Lu、Ickjai Lee、Longkun Guo 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-24T03:59:43Z |
| **关键词** | `Reinforcement Learning` |
| **原文链接** | [http://arxiv.org/abs/2612.40271v1](http://arxiv.org/abs/2612.40271v1) |

**📝 摘要概括：**

> 深度强化学习 (DRL) 在人工智能 (AI) 中发挥着至关重要的作用，在解决序贯决策问题方面取得了显著进展。对于 DRL 智能体而言，鲁棒性至关重要，它可以抵御导致误导性信号的环境噪声或对抗性噪声。特别地，我们提出了首个DRL认证鲁棒性策略的系统性分类法，按其认证机制对方法进行归类，并……

</details>

<details>
<summary><b>3. Exact Information States for Bounded-Budget Multi-Agent Recovery and Fault-Support Attribution</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wenyan Peng |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、NUS |
| **发布时间** | 2026-12-24T03:11:46Z |
| **关键词** | `Multi-Agent` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.40230v1](http://arxiv.org/abs/2612.40230v1) |

**📝 摘要概括：**

> 协调器将独占资源委派给 $m$ 个代理；异步撤销后，代理 $i$ 最多可执行 $K_i \in \mathbb{N}_0$ 个过时操作。我们研究了在预算$K \in \mathbb{N}_0^m$下的最坏情况恢复和事后故障支持归因，其中归因是指故障计数支持兼容性或一致性，而不是因果关系。在合成基准中，$Quot^{uniq}$和$Quot^{ex1}$存储的向量等效条目比L……少。

</details>

<details>
<summary><b>4. LiveDraft: Speculative Revision for Streaming Vision-Language Inference</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Pengan Chen、Kaisheng Zheng、Liang Hong、Lixia Yi、Jiayi Li 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-24T02:16:31Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.40183v1](http://arxiv.org/abs/2612.40183v1) |

**📝 摘要概括：**

> 视觉-语言模型（VLM）被广泛部署在连续视觉流中，用于实时视频解说、主动协助以及动态图形界面和游戏中的实时控制。现有的流式VLM按顺序感知并一次性写入：触发-然后-解码循环从头开始解码每次更新；每次更新都需要进行一次完整的串行解码，并且会累积过早或冗余的输出。代码可在此处获取： https://github.c…

</details>

<details>
<summary><b>5. Rethinking Conversational Child-Agent Interaction Through the Lens of Conversational Agency</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xiajie Zhang、Safinah Ali、Dena Phillips Henry、Robin Morris、Cynthia Breazeal 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-24T01:07:15Z |
| **关键词** | `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.40137v1](http://arxiv.org/abs/2612.40137v1) |

**📝 摘要概括：**

> 从智能玩具和语音助手到社交机器人，儿童在日常生活中越来越多地接触到对话代理（CA）。这些代理通常由人工智能模型驱动，这些模型旨在支持通用型对话能力，例如响应性和快速轮流发言，但并未明确考虑儿童的沟通和发展需求。总体而言，这项工作提供了一个情境化的概念和……

</details>

<details>
<summary><b>6. Agentic AI in Project Management</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Carlos J. Costa |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、CAS |
| **发布时间** | 2026-12-24T01:00:24Z |
| **关键词** | `Multi-Agent` · `Agentic` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.40131v1](http://arxiv.org/abs/2612.40131v1) |

**📝 摘要概括：**

> 人工智能（AI）迅速融入组织工作流程，正在引发项目管理（PM）的结构性转型，使运营范式从统计预测和提示驱动的内容合成转向有边界的自主执行。然而，现有文献经常将商业产品术语与底层计算架构混为一谈，模糊了自动化方面的关键区别……

</details>

<details>
<summary><b>7. Guiding the Blind: Planning with Non-deterministic Actions without State Observability</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Erika Ábrahám、Pedro R. D'Argenio、Raúl Fervari、Agustín Viglianco、Eshita Zaman |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-24T00:51:52Z |
| **关键词** | `Planning` |
| **原文链接** | [http://arxiv.org/abs/2612.40123v1](http://arxiv.org/abs/2612.40123v1) |

**📝 摘要概括：**

> 我们考虑一个在有限状态系统中自主行动的智能体，它执行动作来改变系统的状态。从一个唯一的初始状态开始，智能体的任务是执行一系列动作，使系统达到某个目标状态。在本文中，我们提出了一个通用的计划概念，提供了构建计划的方法，并通过实验对其进行了评估。

</details>

<details>
<summary><b>8. State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yiheng Sun、Huifei Wang、Yancheng Zhu、Zhenyu Li、Zebin Zhao 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-24T00:08:05Z |
| **关键词** | `LLM Agent` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.40097v1](http://arxiv.org/abs/2612.40097v1) |

**📝 摘要概括：**

> LLM 代理在先前工作的基础上开展工作，无论是恢复自己的任务还是与他人协作。自然语言提供了一种灵活的方式，可以将工作状态贯穿于各个阶段。综上所述，我们的研究结果表明，自然语言如何使代理能够通过重组信息来推进工作，并在这一过程中重塑未来工作所依赖的状态。

</details>

<details>
<summary><b>9. Surrogate-Guided Measured Search for Cost-Efficient LLM Serving Configurations</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Vishwanath Kumaraswamy、Rohit Saboo、Fatemeh Mansoori、Bharat Bojja、Deepak Gowda 等（共 31 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Amazon、NVIDIA |
| **发布时间** | 2026-12-23T23:10:50Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.40066v1](http://arxiv.org/abs/2612.40066v1) |

**📝 摘要概括：**

> 服务成本是部署大型语言模型的一个主要因素，要以低成本提供服务，就需要选择云实例、服务框架、数值精度、张量并行度以及许多引擎设置。在我们的测量中，前四项选择会将成本最多提高4倍，而在固定堆栈上调整引擎设置通常只会使成本变化几个百分点。在亚马逊的八个生产工作负载中，其建议……

</details>

<details>
<summary><b>10. Code Migration Benchmark: Evaluating AI Models' Autonomous Code Migration Performance</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Dilhan Salgado、Hung Tran、Langston Nashold、Rayan Krishnan |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、Mila |
| **发布时间** | 2026-12-23T22:50:03Z |
| **关键词** | `Agentic` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.40054v1](http://arxiv.org/abs/2612.40054v1) |

**📝 摘要概括：**

> 代码迁移是将一个正常运行的程序从一种语言移植到另一种语言，这是一项高价值但缓慢且有风险的工程任务，涉及旧式 COBOL 系统的现代化以及现代语言之间的转换。我们推出了代码迁移这一基准，用于评估人工智能模型是否能够在新语言中自主重现现有程序的行为。在长期智能体沙盒中运行的 23 个前沿和开源模型中，……

</details>

<details>
<summary><b>11. MEM-GEPA: Experience-Driven Evolution of LLM-Based Agents through Mutation Memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Amin Nikanjam、Ching-Ting Tsai、Bradley Rose、Soroosh Shahtalebi |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NVIDIA、MIT、TRI |
| **发布时间** | 2026-12-23T21:52:53Z |
| **关键词** | `Benchmark` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.40020v1](http://arxiv.org/abs/2612.40020v1) |

**📝 摘要概括：**

> 代理越来越需要通过反复执行、评估和调整来改进其在复杂任务上的行为。然而，改进尝试通常被视为单独的步骤，因此对于尝试过哪些修改、为什么提出这些修改以及它们产生了什么后果，持久性知识有限。这些结果表明，持续的优化经验可以改善基于LLM的智能体的演化，同时突显……

</details>

<details>
<summary><b>12. TENANT: Tenant-specific Evolution of Nomenclature for Accurate Network Triggering in Agentic Enterprise Search</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Subhadip Maji |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-23T19:26:36Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.39876v1](http://arxiv.org/abs/2612.39876v1) |

**📝 摘要概括：**

> 企业搜索意图检测存在“方言鸿沟”问题，即由管理员定义的静态元数据无法捕捉特定于租户的别名，而隐私限制又禁止对每个租户的模型进行手动调整。我们提出了 TENANT（Tenant-specific Evolution of Nomenclature for Accurate Network Triggering，即用于准确网络触发的租户专用术语演变），这是一个自我演变的元数据框架。将这两个阶段结合起来，与产品相比，CTR 预计将增加 58.7%，DSAT 预计将减少 50.5%……

</details>

<details>
<summary><b>13. Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Terry Feng、Yuxiao Li、Di Wu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-23T19:00:04Z |
| **关键词** | `Multi-Agent` · `Retrieval` |
| **原文链接** | [http://arxiv.org/abs/2612.39801v1](http://arxiv.org/abs/2612.39801v1) |

**📝 摘要概括：**

> 基于LLM的多智能体系统（MAS）容易受到通过智能体间交互进行的攻击。在智能体的内部激活上进行训练的监督式监视器是有效的检测器，但如果没有预先存在的示例，就无法部署；而无标签监视器通常会用有关攻击的假设来替代示例，因此往往达不到预期效果。隔离被标记的代理将受攻击任务的准确率从73.4%提高到84.3%，而使用完美……的准确率为85.2%。

</details>

<details>
<summary><b>14. Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Weijie Lyu、Dingyi Dai、Ming-Hsuan Yang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-23T18:59:57Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.39769v1](http://arxiv.org/abs/2612.39769v1) |

**📝 摘要概括：**

> 经典心理学实验越来越多地被用于研究语言模型智能体，但智能体可能已经从其训练数据中了解了这些实验。通常的解决办法是将实验伪装成一项新任务，但仍然只向智能体单独布置这项任务，而在实际使用中，这样的请求会在其他工作进行期间出现。这些结果表明，对智能体的心理学实验应伪装成不熟悉的任务，并嵌入到日常工作中，并且……

</details>

<details>
<summary><b>15. New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shang Li、Muheng Li、Mohan Jiang、Dequan Wang、Wenlong Mou |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-23T18:56:11Z |
| **关键词** | `AI Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.39749v1](http://arxiv.org/abs/2612.39749v1) |

**📝 摘要概括：**

> 我们要求两支由人工智能代理组成的团队收紧氮酶铁钼辅因子（FeMoCo）76轨道模型的基态能量界限。虽然确切的能量未知，但每次试波函数都会给出可验证的上界。在D = 2,800时，所有35个初始构型的能量均低于已发布的D = 5,000值，其中两个构型还进行了额外筛选。

</details>

<details>
<summary><b>16. Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Lennart Röstel、Johannes Pitz、Leon Sievers、Berthold Bäuml |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-23T18:53:43Z |
| **关键词** | `Reinforcement Learning` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.39744v1](http://arxiv.org/abs/2612.39744v1) |

**📝 摘要概括：**

> 我们研究的是纯粹的触觉、以目标为条件的持握物体重定向：一只多指机器人手仅使用关节位置和扭矩测量值，在没有视觉的情况下将物体操纵到期望的目标姿态。与以往的研究不同，我们不向智能体提供有关物体初始姿态的任何信息，因此智能体必须通过操作来识别姿态，然后才能重新调整物体方向，而且整个过程都不能让物体掉落。该智能体在模拟中达到了92%的成功率……

</details>

<details>
<summary><b>17. A harness for evaluating coding agents that build surrogate models</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Maxwell Bolt、Maurice Reimer、Ilias Bilionis |
| **所属机构** | （详见原文） |
| **顶级机构标签** | FAIR、MIT、TRI |
| **发布时间** | 2026-12-23T18:47:43Z |
| **关键词** | `Agentic` · `Reasoning` · `Planning` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.39727v1](http://arxiv.org/abs/2612.39727v1) |

**📝 摘要概括：**

> 常见的工程任务，如优化和不确定性量化，需要大量正向模型求解，对于昂贵的模拟器来说往往不可行。使用机器学习代理来近似这些模拟器，需要预先支付训练成本，以创建一个近似模型，能够在毫秒内计算出正向解。在这种情况下，我们发现编码代理已准备好接管……的模型构建部分。

</details>

<details>
<summary><b>18. EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Vijayaraghavan Murali、Shubham Ugare、Pengcheng Yin、Satish Chandra |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-23T18:36:21Z |
| **关键词** | `Agentic` · `Reinforcement Learning` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.39703v1](http://arxiv.org/abs/2612.39703v1) |

**📝 摘要概括：**

> 在公共基准测试中，带有执行反馈的强化学习（RL）提高了编码代理的性能，其中每个任务都附带一个测试。此类反馈可以帮助智能体适应其训练数据中代表性不足的语言和框架。将两者结合起来，pass@1 的提升幅度大约是仅使用静态反馈的两倍，是仅使用执行反馈的四倍。

</details>

<details>
<summary><b>19. Session Master Kit: Running a Long-Lived Autonomous Loop</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Leszek Sliwko |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-23T18:30:34Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.39690v1](http://arxiv.org/abs/2612.39690v1) |

**📝 摘要概括：**

> 基于大型语言模型（LLM）的编码代理可以工作数小时，但当其上下文窗口已满时，会话就会结束或被总结，此后每次请求都会再次处理窗口中的文本。本文介绍了Session Master Kit，这是一个开源协调工具包，可让此类代理的自主循环在多个会话中持续运行。一个独立的评审代理在2…的前几轮中报告了331个疑似缺陷和缺失的测试。

</details>

<details>
<summary><b>20. WSDM Cup: Writing Agents for Community Notes</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Brad Miller、Nikil Selvam、Jay Baxter、Jiansong Chao、Soham De 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、Mila、TRI |
| **发布时间** | 2026-12-23T18:20:43Z |
| **关键词** | `RAG` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.39668v1](http://arxiv.org/abs/2612.39668v1) |

**📝 摘要概括：**

> Community Notes是一个众包式事实核查系统，允许贡献者在不依赖集中式编辑控制的情况下对误导性信息进行标注。在X上推出后，包括Facebook、Instagram、TikTok和YouTube在内的平台也采用了类似的做法，有时甚至取代了专业的事实核查人员。组织者提供了一个用于撰写备注的开源Starter Writer，并提供对所有历史备注和评分数据的访问权限……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-12-01 | 20 篇 | [2026-12-01.md](daily/2026-12-01.md) |
| 2026-11-30 | 0 篇 | [2026-11-30.md](daily/2026-11-30.md) |
| 2026-11-29 | 0 篇 | [2026-11-29.md](daily/2026-11-29.md) |
| 2026-11-28 | 0 篇 | [2026-11-28.md](daily/2026-11-28.md) |
| 2026-11-27 | 14 篇 | [2026-11-27.md](daily/2026-11-27.md) |
| 2026-11-26 | 20 篇 | [2026-11-26.md](daily/2026-11-26.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-25 02:11 UTC*
