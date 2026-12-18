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

## 📅 今日论文 — 2026-12-18　　[→ 查看完整报告](daily/2026-12-18.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-18 01:14 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [MOSAIC: Benchmarking Late-Bound Robotic Manipulation](http://arxiv.org/abs/2612.27226v1) | 人类在经历日常事件时，往往不知道以后的请求会需要哪些细节。受此启发，我们提出了后期绑定操作，即机器人先收集经验，然后再接收任务指令。受控干预进一步将查找过往证据方面的失败与使用过往证据方面的失败区分开… | TRI | Tingyi Yang |
| 2 | [Unit Tests for Circuit Boards: Closing the Feedback Loop for…](http://arxiv.org/abs/2612.27211v1) | AI 代理可以设计电路板，但它们没有单元测试来检查自己的编辑。设计规则检查仅涵盖制造商的几何规则，而不涵盖每个部件数据表中的限制，因此，违反这些限制的情况会在数周后在已组装的电路板上显现出来。更多详情… | MIT | Ruirong Huang |
| 3 | [Prior Beliefs about Causal Structure: On the Consequences of…](http://arxiv.org/abs/2612.27143v1) | 在贝叶斯非参数推理中，代理人可能会基于对称性和完全支撑而选择一个优先于因果图的先验分布，而无需考虑她希望为特定因果主张赋予哪些概率。这些概率在多大程度上已经由此类要求所决定？最后，我们给出了在什么条件… | TRI | Mauricio Gonzalez-Soto |
| 4 | [CyberMaze: Automatically Crafting Multi-Host CTF Scenarios f…](http://arxiv.org/abs/2612.27096v1) | 单目标基准只能有限地揭示基于LLM的渗透测试代理如何跨主机结合探测和利用。我们推出了CyberMaze，这是一个将现有漏洞环境自动转换为可重复使用的夺旗（CTF）挑战的框架。因此，孤立环境中的成功可能… | MIT、TRI | Giovanni Dettori |
| 5 | [BrainTRACE v2: Benchmarking Vision-Language Models and Tool-…](http://arxiv.org/abs/2612.27086v1) | 放射科医生通过在患者就诊过程中进行一系列视觉判断来判读脑部 MRI，并将他们的发现综合成书面报告。然而，现有的视觉-语言模型（VLM）基准仅针对预先选定的2D切片提出孤立的问题，而医疗代理基准则将脑部… | MIT、TRI | Qizhen Lan |
| 6 | [From Actions to Agents: Constructing canonical percept-actio…](http://arxiv.org/abs/2612.27078v1) | 从主体性属性的角度来描述自然系统和人工系统是一项跨学科的挑战。困难之处在于，即使对于同一个可观察的过程，我们所认为的“主体”也可能取决于我们所考虑的组织规模，以及我们在主体与环境之间划定的界限。举例来… | MIT、HIT | Joséphine Pazem |
| 7 | [Lyncia-o1: Learning Multi-Session Counseling through Interac…](http://arxiv.org/abs/2612.27068v1) | 在多次会谈的咨询中，一次干预可以影响来访者在后续会谈中披露的内容。对录制对话进行监督式微调（SFT）可以教会模型模仿个体的回复，但无法让模型有机会观察来访者如何对其自身的干预做出反应。我们在 http… | MIT | Shihao Xu |
| 8 | [TrialCopilot: An agentic AI system for target trial emulatio…](http://arxiv.org/abs/2612.27064v1) | 真实世界数据为临床治疗决策提供证据带来了大量机会，特别是在无法开展或不可行随机对照试验 (RCT) 的情况下。然而，将临床问题转化为严谨的目标试验模拟 (TTE) 仍然是一个复杂且资源密集型的过程，需… | TRI | Jonas Schröder |
| 9 | [Developing AI Research Systems Through Scientific Discovery:…](http://arxiv.org/abs/2612.27063v1) | 在开放式科学研究中，问题可能已经明确界定，但值得发现的数学结构和有意义进展的标准却无法事先知晓。我们以宇宙学波函数为实验室，探讨人工智能研究系统如何探究此类问题，以及科学研究如何有助于开发这些系统。这… | NUS | Jiajie Mei |
| 10 | [Safety Handshakes: Bidirectional Assurances for Hierarchical…](http://arxiv.org/abs/2612.27056v1) | 随着具身智能体系统的能力不断增强，决策跨越异构的自主性层级，确保安全变得越来越困难。传统安全机制提供基于物理的保障，但难以应对隐性、依赖于情境且动态演变的危害，而智能体推理则提供语义灵活性，但缺乏安全… | HIT | Milan Ganai |
| 11 | [Agent-Driven Optimization for Semantic Query Plans](http://arxiv.org/abs/2612.26961v1) | 语义查询处理引擎使用由大语言模型（LLM）驱动的映射、筛选、连接和聚合来查询大型非结构化数据集。这些引擎执行由LLM驱动的关系运算符树，称为语义查询计划。在所有搜索中取平均值，RAPTOR 探索的计划… | MIT、Mila | Joy Ren |
| 12 | [Autonomous Multi-Agent Collaboration for Healthcare IoT Serv…](http://arxiv.org/abs/2612.26944v1) | 医疗物联网系统需要整合情境理解、自主决策和多智能体协作，以支持动态环境中的复杂服务任务。在不断变化的任务要求和资源限制下，协调异构智能体并联合管理传感、通信、计算和控制仍然是关键挑战。最后，文章讨论了… | HIT、CAS | Zhonghao Liu |
| 13 | [ACES: Specializing Query Engines with AI Agents under Assump…](http://arxiv.org/abs/2612.26905v1) | LLM编码代理使生成针对特定工作负载的快速查询引擎成为现实，而无需进行成本高昂的手动工程设计。然而，现有方法将假设置于隐性状态，并盲目信任代理来决定这些假设，从而导致过度专业化，使正确性面临风险，而专… | MIT、TRI | Chenyang Zhang |
| 14 | [Constrained Multi-Agent Reinforcement Learning for Airborne …](http://arxiv.org/abs/2612.26895v1) | 自由飞行可以支持更加灵活和高效的飞机飞行轨迹，但要求飞机在密集和动态的空中交通中保持安全间隔。本文研究了多智能体强化学习（MARL）是否能够在各种多架飞机相遇的情形下学习到此类行为。这些结果表明，MA… | TRI | Arsyi Aziz |
| 15 | [ReValue: Betting Against the Majority in Prediction Markets …](http://arxiv.org/abs/2612.26870v1) | 多智能体推理通常通过投票或讨论来汇总来自多个大型语言模型（LLM）智能体的答案。然而，这两种方法都有其局限性，尤其是在处理难题时。最后，我们表明，少量带标签的数据就足以预测市场何时优于简单投票，并且根… | MIT | Justin Chih-Yao Chen |
| 16 | [Control Protocols for Mitigating Covert Malicious Fine-tunin…](http://arxiv.org/abs/2612.26858v1) | 人工智能公司正在内部部署前沿人工智能代理，以实现人工智能研发的自动化。恶意开发者或目标不一致的代理可能会破坏内部人工智能研发，以达到自己的目的。我们建议前沿人工智能开发者随着能力提升，跟踪代理利用训练… | MIT | Titus Buckworth |
| 17 | [Weight-Space Response Oracles: Generalizing Program Equilibr…](http://arxiv.org/abs/2612.26840v1) | 行动层面的均衡往往会将自利性代理人困在低效的结果中，而在每一步都查询大型语言模型（LLM）的做法会以重复推理的成本继承这些激励。正如“代码即政策”和程序均衡中所述，采用可检查的程序，通过博弈前检查来维… | MIT、HIT | Yue Lin |
| 18 | [Towards a medical world model: architecture, roadmap and end…](http://arxiv.org/abs/2612.26808v1) | 人工智能（AI）系统现在能够解读医学影像，通过对话记录患者病史，并且越来越多地充当代理人。为了从其行为的后果中吸取经验教训，这些代理需要一个能够模拟这些后果的环境。同样的模型也可以作为虚拟人群进行采样… | HIT、CAS | Xiaofan Zhang |
| 19 | [Silent Failures in Tool-Using LLM Agents](http://arxiv.org/abs/2612.26750v1) | 使用工具的 LLM 代理通常看起来很可靠，因为它们的答案很流畅。我测试了当它们的搜索工具出现故障时，它们会如何应对。70.9%，p = 0.170），将规则检查与交叉检查相结合，发现了其中84.7%的… | TRI | Adnan Malkani |
| 20 | [SciProgramBench: Can Coding Agents Rebuild Scientific Softwa…](http://arxiv.org/abs/2612.26678v1) | 科学研究依赖于软件，而编码代理已经开始编写软件。现有的基准测试的是孤立的函数、脚本或补丁，或者它们要求提供整个程序，并且只检查代码是否能够编译、运行并与其接口相匹配。在Opus回答的科学案例中，有16… | CAS | Yuyang Wu |

### 论文详情

<details>
<summary><b>1. MOSAIC: Benchmarking Late-Bound Robotic Manipulation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tingyi Yang、Yinghua Zhou、Hao Gu、Hao Dong、Maulik Bhatt 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-16T18:59:31Z |
| **关键词** | `Retrieval` · `Benchmark` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.27226v1](http://arxiv.org/abs/2612.27226v1) |

**📝 摘要概括：**

> 人类在经历日常事件时，往往不知道以后的请求会需要哪些细节。受此启发，我们提出了后期绑定操作，即机器人先收集经验，然后再接收任务指令。受控干预进一步将查找过往证据方面的失败与使用过往证据方面的失败区分开来，而稀疏访问则使推理延迟在较长的历史记录中保持近乎恒定。

</details>

<details>
<summary><b>2. Unit Tests for Circuit Boards: Closing the Feedback Loop for AI Hardware Design</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ruirong Huang、Zhe Ou、Jienan Chen、Zihan Wang、Renjie Zhao |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-16T18:56:23Z |
| **关键词** | `AI Agent` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.27211v1](http://arxiv.org/abs/2612.27211v1) |

**📝 摘要概括：**

> AI 代理可以设计电路板，但它们没有单元测试来检查自己的编辑。设计规则检查仅涵盖制造商的几何规则，而不涵盖每个部件数据表中的限制，因此，违反这些限制的情况会在数周后在已组装的电路板上显现出来。更多详情请访问 https://hopwinslab.com/project/2027-MobiSys-PCBUnit。

</details>

<details>
<summary><b>3. Prior Beliefs about Causal Structure: On the Consequences of Assuming Exchangeability</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Mauricio Gonzalez-Soto |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-16T18:31:25Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.27143v1](http://arxiv.org/abs/2612.27143v1) |

**📝 摘要概括：**

> 在贝叶斯非参数推理中，代理人可能会基于对称性和完全支撑而选择一个优先于因果图的先验分布，而无需考虑她希望为特定因果主张赋予哪些概率。这些概率在多大程度上已经由此类要求所决定？最后，我们给出了在什么条件下，对于所测变量的任何严格正联合分布，都会得到相同的有限DAG和相同的o……

</details>

<details>
<summary><b>4. CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Giovanni Dettori、Matteo Boffa、Danilo Giordano、Marco Mellia、Than Bui Minh 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-16T18:10:16Z |
| **关键词** | `AI Agent` · `Retrieval` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.27096v1](http://arxiv.org/abs/2612.27096v1) |

**📝 摘要概括：**

> 单目标基准只能有限地揭示基于LLM的渗透测试代理如何跨主机结合探测和利用。我们推出了CyberMaze，这是一个将现有漏洞环境自动转换为可重复使用的夺旗（CTF）挑战的框架。因此，孤立环境中的成功可能会夸大代理在多台主机上夺取旗帜的可靠性。

</details>

<details>
<summary><b>5. BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Qizhen Lan、Hang Zhang、Xiangchen Guan、Jingwei Duan、Yao Zhao 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-16T18:05:17Z |
| **关键词** | `Agentic` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.27086v1](http://arxiv.org/abs/2612.27086v1) |

**📝 摘要概括：**

> 放射科医生通过在患者就诊过程中进行一系列视觉判断来判读脑部 MRI，并将他们的发现综合成书面报告。然而，现有的视觉-语言模型（VLM）基准仅针对预先选定的2D切片提出孤立的问题，而医疗代理基准则将脑部任务局限于肿瘤队列，并省略书面报告。我们将发布基准、评估套件和BrainReader。

</details>

<details>
<summary><b>6. From Actions to Agents: Constructing canonical percept-action loops from causal models</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Joséphine Pazem、Hans J. Briegel、Lukas J. Fiderer |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT |
| **发布时间** | 2026-12-16T18:00:57Z |
| **关键词** | `Multi-Agent` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.27078v1](http://arxiv.org/abs/2612.27078v1) |

**📝 摘要概括：**

> 从主体性属性的角度来描述自然系统和人工系统是一项跨学科的挑战。困难之处在于，即使对于同一个可观察的过程，我们所认为的“主体”也可能取决于我们所考虑的组织规模，以及我们在主体与环境之间划定的界限。举例来说，我们在鱼群模型中改变行动变量的选择，以获得个体和群体……

</details>

<details>
<summary><b>7. Lyncia-o1: Learning Multi-Session Counseling through Interactive Reinforcement Learning</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shihao Xu、Weiling Chen、Zhenlin Zhang、Xinying Zhang、Mingcong Zuo 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-16T17:55:25Z |
| **关键词** | `Reinforcement Learning` · `Fine-tuning` |
| **原文链接** | [http://arxiv.org/abs/2612.27068v1](http://arxiv.org/abs/2612.27068v1) |

**📝 摘要概括：**

> 在多次会谈的咨询中，一次干预可以影响来访者在后续会谈中披露的内容。对录制对话进行监督式微调（SFT）可以教会模型模仿个体的回复，但无法让模型有机会观察来访者如何对其自身的干预做出反应。我们在 https://github.com/Lingxi-mental-health/Lyncia-o1 上发布了模型和训练代码。

</details>

<details>
<summary><b>8. TrialCopilot: An agentic AI system for target trial emulation using real-world data</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jonas Schröder、Jonas Schweisthal、Philip Heesen、Martin Bendszus、Stefan Feuerriegel |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-16T17:53:18Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.27064v1](http://arxiv.org/abs/2612.27064v1) |

**📝 摘要概括：**

> 真实世界数据为临床治疗决策提供证据带来了大量机会，特别是在无法开展或不可行随机对照试验 (RCT) 的情况下。然而，将临床问题转化为严谨的目标试验模拟 (TTE) 仍然是一个复杂且资源密集型的过程，需要对研究设计、因果识别和统计分析做出审慎的决策。总体而言，TrialCopilot 提供……

</details>

<details>
<summary><b>9. Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Laboratory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jiajie Mei |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NUS |
| **发布时间** | 2026-12-16T17:52:58Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.27063v1](http://arxiv.org/abs/2612.27063v1) |

**📝 摘要概括：**

> 在开放式科学研究中，问题可能已经明确界定，但值得发现的数学结构和有意义进展的标准却无法事先知晓。我们以宇宙学波函数为实验室，探讨人工智能研究系统如何探究此类问题，以及科学研究如何有助于开发这些系统。这些经验共同表明了科学认识如何塑造……

</details>

<details>
<summary><b>10. Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Milan Ganai、Jadelynn Dao、Finley R. Holt、Anushka Verma、John Irvin Alora 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT |
| **发布时间** | 2026-12-16T17:50:44Z |
| **关键词** | `Agentic` · `Reasoning` · `Simulation` · `Embodied AI` |
| **原文链接** | [http://arxiv.org/abs/2612.27056v1](http://arxiv.org/abs/2612.27056v1) |

**📝 摘要概括：**

> 随着具身智能体系统的能力不断增强，决策跨越异构的自主性层级，确保安全变得越来越困难。传统安全机制提供基于物理的保障，但难以应对隐性、依赖于情境且动态演变的危害，而智能体推理则提供语义灵活性，但缺乏安全关键型执行所需的时间和物理保障。更多……

</details>

<details>
<summary><b>11. Agent-Driven Optimization for Semantic Query Plans</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Joy Ren、Matthew Russo、Michael Cafarella、Tim Kraska、Samuel Madden |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、Mila、TRI |
| **发布时间** | 2026-12-16T17:00:33Z |
| **关键词** | `Reasoning` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.26961v1](http://arxiv.org/abs/2612.26961v1) |

**📝 摘要概括：**

> 语义查询处理引擎使用由大语言模型（LLM）驱动的映射、筛选、连接和聚合来查询大型非结构化数据集。这些引擎执行由LLM驱动的关系运算符树，称为语义查询计划。在所有搜索中取平均值，RAPTOR 探索的计划中有 58% 改善了成本-质量帕累托边界（MOAR 仅有 23% 的计划做到这一点），并且 RAPTOR 的优化成本和延迟分别降低了 $6.05\times$ 和 $2.89\times$。

</details>

<details>
<summary><b>12. Autonomous Multi-Agent Collaboration for Healthcare IoT Service Loops</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zhonghao Liu、Kangjie Feng、Mohammad Shikh-Bahaei |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、CAS |
| **发布时间** | 2026-12-16T16:50:31Z |
| **关键词** | `Multi-Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.26944v1](http://arxiv.org/abs/2612.26944v1) |

**📝 摘要概括：**

> 医疗物联网系统需要整合情境理解、自主决策和多智能体协作，以支持动态环境中的复杂服务任务。在不断变化的任务要求和资源限制下，协调异构智能体并联合管理传感、通信、计算和控制仍然是关键挑战。最后，文章讨论了未决问题和未来的研究方向。

</details>

<details>
<summary><b>13. ACES: Specializing Query Engines with AI Agents under Assumption Contracts</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Chenyang Zhang、Baotong Lu、Ruize Tang、Tianzheng Wang、Chen Xu 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-16T16:30:46Z |
| **关键词** | `AI Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.26905v1](http://arxiv.org/abs/2612.26905v1) |

**📝 摘要概括：**

> LLM编码代理使生成针对特定工作负载的快速查询引擎成为现实，而无需进行成本高昂的手动工程设计。然而，现有方法将假设置于隐性状态，并盲目信任代理来决定这些假设，从而导致过度专业化，使正确性面临风险，而专业化不足则会错过优化机会。在 TPC-H 上，对于五种前沿 LLM，ACES 生成的引擎能够正确利用 67.9%–85.8% 的假设，而……

</details>

<details>
<summary><b>14. Constrained Multi-Agent Reinforcement Learning for Airborne Separation Assurance in Free Flight</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Arsyi Aziz、Jan Groot、Alex Zongo、Peng Wei |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-16T16:25:22Z |
| **关键词** | `Multi-Agent` · `Reinforcement Learning` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.26895v1](http://arxiv.org/abs/2612.26895v1) |

**📝 摘要概括：**

> 自由飞行可以支持更加灵活和高效的飞机飞行轨迹，但要求飞机在密集和动态的空中交通中保持安全间隔。本文研究了多智能体强化学习（MARL）是否能够在各种多架飞机相遇的情形下学习到此类行为。这些结果表明，MARL可以学习有效的自由飞行行为，尽管在……之前仍有必要进一步提高间隔的稳健性。

</details>

<details>
<summary><b>15. ReValue: Betting Against the Majority in Prediction Markets Reduces Conformity and Improves Multi-Agent Reasoning</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Justin Chih-Yao Chen、Zaid Khan、Joykirat Singh、Runchu Tian、Hyunji Lee 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-16T16:12:01Z |
| **关键词** | `Multi-Agent` · `Reasoning` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.26870v1](http://arxiv.org/abs/2612.26870v1) |

**📝 摘要概括：**

> 多智能体推理通常通过投票或讨论来汇总来自多个大型语言模型（LLM）智能体的答案。然而，这两种方法都有其局限性，尤其是在处理难题时。最后，我们表明，少量带标签的数据就足以预测市场何时优于简单投票，并且根据这一预测在这两者之间做出选择可进一步提高准确性。

</details>

<details>
<summary><b>16. Control Protocols for Mitigating Covert Malicious Fine-tuning Attacks from Internally Deployed Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Titus Buckworth、Yulia Volkova、Raja Mehta Moreno、Ayush Panda、Tyler Tracy 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-16T16:00:57Z |
| **关键词** | `AI Agent` · `Benchmark` · `Fine-tuning` |
| **原文链接** | [http://arxiv.org/abs/2612.26858v1](http://arxiv.org/abs/2612.26858v1) |

**📝 摘要概括：**

> 人工智能公司正在内部部署前沿人工智能代理，以实现人工智能研发的自动化。恶意开发者或目标不一致的代理可能会破坏内部人工智能研发，以达到自己的目的。我们建议前沿人工智能开发者随着能力提升，跟踪代理利用训练基础设施的能力。

</details>

<details>
<summary><b>17. Weight-Space Response Oracles: Generalizing Program Equilibrium from Code to Neural Weights</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yue Lin、Baoxiang Wang、Wenhao Li、Shaokui Wei、Shuhui Zhu 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT、TRI |
| **发布时间** | 2026-12-16T15:50:49Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.26840v1](http://arxiv.org/abs/2612.26840v1) |

**📝 摘要概括：**

> 行动层面的均衡往往会将自利性代理人困在低效的结果中，而在每一步都查询大型语言模型（LLM）的做法会以重复推理的成本继承这些激励。正如“代码即政策”和程序均衡中所述，采用可检查的程序，通过博弈前检查来维持合作，而无需逐步调用模型，但符号代码会变得臃肿不堪，对未见过的状态的泛化能力较差，并且难以进行直接的数值……

</details>

<details>
<summary><b>18. Towards a medical world model: architecture, roadmap and endgame</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xiaofan Zhang、Hongsheng Li、Qi Dou、Xiangde Luo、Jingsheng Lin 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、CAS、TRI |
| **发布时间** | 2026-12-16T15:33:16Z |
| **关键词** | `AI Agent` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.26808v1](http://arxiv.org/abs/2612.26808v1) |

**📝 摘要概括：**

> 人工智能（AI）系统现在能够解读医学影像，通过对话记录患者病史，并且越来越多地充当代理人。为了从其行为的后果中吸取经验教训，这些代理需要一个能够模拟这些后果的环境。同样的模型也可以作为虚拟人群进行采样，或者填充上医院的患者、医护人员和资源，用于药物和器械的开发、临床医生的培训……

</details>

<details>
<summary><b>19. Silent Failures in Tool-Using LLM Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Adnan Malkani |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-16T15:13:58Z |
| **关键词** | `LLM Agent` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.26750v1](http://arxiv.org/abs/2612.26750v1) |

**📝 摘要概括：**

> 使用工具的 LLM 代理通常看起来很可靠，因为它们的答案很流畅。我测试了当它们的搜索工具出现故障时，它们会如何应对。70.9%，p = 0.170），将规则检查与交叉检查相结合，发现了其中84.7%的错误，同时也将15.0%的正确答案标记为有问题。

</details>

<details>
<summary><b>20. SciProgramBench: Can Coding Agents Rebuild Scientific Software from Scratch?</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yuyang Wu、Qiyao Xue、Zhaoyang Chu、Yueqi Song、Yue Huang 等（共 17 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-16T14:40:02Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.26678v1](http://arxiv.org/abs/2612.26678v1) |

**📝 摘要概括：**

> 科学研究依赖于软件，而编码代理已经开始编写软件。现有的基准测试的是孤立的函数、脚本或补丁，或者它们要求提供整个程序，并且只检查代码是否能够编译、运行并与其接口相匹配。在Opus回答的科学案例中，有16.7%是错误的，并且没有一个产品得到完全重建。

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-11-05 | 13 篇 | [2026-11-05.md](daily/2026-11-05.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-18 01:14 UTC*
