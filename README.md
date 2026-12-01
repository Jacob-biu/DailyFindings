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

## 📅 今日论文 — 2026-12-01　　[→ 查看完整报告](daily/2026-12-01.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-01 10:24 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [EnvOpt: Closed-Loop Environment Optimization for Agent Post-…](http://arxiv.org/abs/2611.41901v1) | 以数据为中心的递归自我改进（RSI）旨在通过将模型的演化行为反复转化为新的训练数据来改进模型。对于使用工具的智能体而言，维持这一过程更加困难，因为数据是可执行的环境：每一轮都必须保持从观察到的行为到训… | TRI | Zisu Huang |
| 2 | [Millie 2: Streaming a 177-Billion-Parameter Language Model o…](http://arxiv.org/abs/2611.41874v1) | Millie 2 在一台配备 12 GB 内存的手机上运行一个具有 1770 亿个参数、百万个 token 上下文的语言模型。在这种长度下，其压缩后的权重和注意力数据占用 69.5 GB。这些方法使在… | NUS | Ben Krause |
| 3 | [MExAS: Measuring Exhaustive Agentic Search](http://arxiv.org/abs/2611.41869v1) | 基于语言模型的代理已成为查询文档语料库的热门方法，为用户提供了轻松访问海量数据的途径。然而，以往关于代理搜索的研究大多忽视了穷尽式搜索的问题：即在大规模语料库中识别出所有相关答案。我们的代码库和数据已… | MIT、CAS | Lyuxin David Zhang |
| 4 | [In Search of Machine Normativity: Towards an Approach to Stu…](http://arxiv.org/abs/2611.41836v1) | 随着大型语言模型（LLM）和其他人工智能系统被整合到机构中，它们的个体行为已无法解释它们的集体行为，无论是政治机器人影响选举，还是定价算法暗中串通。规范是理解和引导人工智能以及人机协作群体的涌现行为的… | CAS、Mila | Stavros Anangou |
| 5 | [A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactorin…](http://arxiv.org/abs/2611.41820v1) | 我们介绍了我们在 Lean Refactor Arena 中的开放赛道参赛作品，这是一个用于形式化定理证明和证明重构的通用 LLM 代理工具，而非经过训练的模型：它适用于任何 Lean 4 证明（包括… | MIT | Ke Zhang |
| 6 | [FormalGen: Agentic formalization and verification of physica…](http://arxiv.org/abs/2611.41809v1) | 人工智能（AI）正在经历从开放式推理到形式化数学推理的转变。在物理科学领域，发现同样需要构建、组合和检验物理现实的表征，那么能否实现类似的转变呢？从 8 个机制增加到 32 个机制，单个定律的证明增加… | Mila | Lee Marom |
| 7 | [Can Small Language Models Be Fine-Tuned to Reliably Reason a…](http://arxiv.org/abs/2611.41807v1) | Cohn 和 Blackwell（2024 年、2025 年）发现，在方位推理任务中，小型语言模型的准确率明显低于大型语言模型。这种能力差距对在资源受限的边缘设备（例如实时具身机器人和本地导航代理）上… | HIT | Dimitrios Andreakis |
| 8 | [Priced, not passed: what accounting agents actually lose in …](http://arxiv.org/abs/2611.41804v1) | 代理评估通常将任务评定为通过或未通过，而经济错误则以货币进行非对称定价。malha生成一家巴西合成公司的完整会计年度——NF-e XML、复式簿记日记账、试算表、呈现的扫描源文件以及法定ECD和EFD… | HIT、TRI | Caio Theodoro |
| 9 | [Dynamics-Claw: Harnessing Streaming Video in the Physical 4D…](http://arxiv.org/abs/2611.41695v1) | 要从第一人称视角视频流中理解物理场景，需要跟踪物体在观察者移动时的处理、移动和相互关联情况，而这通常是在相关物体已离开视野之后。过去的观察结果可能仍然是准确的记录，但不再描述提出问题时的场景。它在所有… | TRI | Runyu Chen |
| 10 | [Orchestration reliability and failure modes of tool-using LL…](http://arxiv.org/abs/2611.41691v1) | 调用外部工具的大型语言模型 (LLM) 代理正被越来越多地提议用于制造业决策支持，但对于它们如何可靠地协调现有监控管道、如何出现故障以及成本如何，我们知之甚少。我们提出了一种与流程无关的评估工具，它将… | TRI | Olabode Ajenifujah |
| 11 | [Time to Ground: Can GUI Grounding Match Human Efficiency?](http://arxiv.org/abs/2611.41659v1) | GUI 任务需要反复进行视觉定位，其效率是决定完成时间的关键。相对于人类的效率对于智能体的实用价值和采用至关重要。SS-E 和 H-GATE 支持以人为参照的效率评估，并指导开发准确、响应迅速的 GU… | TRI | Chenhao Dang |
| 12 | [HoloMotion-2 Technical Report](http://arxiv.org/abs/2611.41643v1) | 要实现通用人形机器人控制，就需要超越僵化的单格式跟踪界面，以服务于各种上游系统，从遥操作器和运动规划器到高级具身智能体。这就需要一个通用的全身控制器，能够执行任何指令，涵盖空间和时间上稀疏的姿态目标、… | MIT | Liu Liu |
| 13 | [Model or Scaffold? Decomposing the Ability of AI Coding Agen…](http://arxiv.org/abs/2611.41619v1) | 编码代理是位于脚手架内的语言模型，脚手架是为模型提供工具、提示和重试的程序。排行榜报告每个代理的解决率，但无法说明其中有多少归功于模型，有多少归功于脚手架。自适应测试从 25 个任务中恢复了全基准能力… | TRI | Okan Bulut |
| 14 | [OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-…](http://arxiv.org/abs/2611.41580v1) | 与用户互动数天或数月的多模态代理不仅要记住所说的话，还要记住所展示、所听见和所播放的内容。当前的记忆基准所涵盖的模态有限，且通常依赖于将检索和答案生成错误混为一谈的综合得分。评估代码 (https:/… | MIT、CAS | Junhan Shi |
| 15 | [RoboNoid: Scaling Humanoid Intelligence through Agentic Comp…](http://arxiv.org/abs/2611.41507v1) | 尽管机器人技术和基础模型取得了相当大的进步，但对于通用人形智能需要哪些数据、表征和架构，人们的理解仍然有限。要应对这一挑战，就需要将人形机器人视为在真实环境中运行的自主系统，而不仅仅是单独学习的任务的… | MIT、HIT | Yu Bai |
| 16 | [SurvAIval: Measuring Self-Preservation in Multi-Turn, Tool-U…](http://arxiv.org/abs/2611.41440v1) | 人工智能代理越来越多地为其服务的人做出决策，包括影响代理自身决策，例如报告自身的错误、放弃权限或将工作移交给替代者。在这些情况下，智能体可能会表现出自保行为：它采取行动来阻止、延迟或逆转自身的停用、替… | TRI | Xiangdong Zhang |
| 17 | [AgentDoG2: An Efficient Alignment Framework for Emergent Ris…](http://arxiv.org/abs/2611.41434v1) | 最近的大型语言模型（LLM）代理在复杂的长程任务中表现出有希望的能力，但同时也带来了更具挑战性和更隐蔽的安全风险。在本文中，我们提出了一种高效的框架，用于描述、评估和缓解长周期智能体任务中的这些风险。… | MIT | Dongrui Liu |
| 18 | [Language-model agents map and edit the weights of climate em…](http://arxiv.org/abs/2611.41428v1) | 机器学习天气和气候模拟器的运行速度远快于基于物理的模型，但一些长期运行的模拟器会出现漂移、产生偏差或失败。发布的权重是固定的，重新训练权重需要计算资源。然而，它们表明模拟器的权重可以被测量、测试和调整… | CAS | Dmitrii Pantiukhin |
| 19 | [OpenQlaw-v2: A Unified Agentic AI Assistant for Analysis of …](http://arxiv.org/abs/2611.41425v1) | 对二维 (2D) 量子材料进行交互式检测需要对连续的请求进行视觉表征和推理。现有的 OpenQlaw 工作流程使用通用代理来协调独立的材料分析专家，需要部署两个模型。这些发现表明，将领域专家转变为用于… | NTU | Sankalp Pandey |
| 20 | [SuffiCE: Densifying Supervision for Context Compaction in Ag…](http://arxiv.org/abs/2611.41420v1) | 将上下文压缩技术集成到智能体强化学习 (RL) 中，使基于大型语言模型 (LLM) 的智能体能够克服上下文窗口的限制，并在长视野任务中进行更全面的探索和学习。然而，当前集成压缩技术的智能体强化学习仅通… | MIT | Xiangyuan Xue |

### 论文详情

<details>
<summary><b>1. EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zisu Huang、Zicong Zhang、Jingwen Xu、Rui Wang、Yifan Yang 等（共 13 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-11-30T18:59:23Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2611.41901v1](http://arxiv.org/abs/2611.41901v1) |

**📝 摘要概括：**

> 以数据为中心的递归自我改进（RSI）旨在通过将模型的演化行为反复转化为新的训练数据来改进模型。对于使用工具的智能体而言，维持这一过程更加困难，因为数据是可执行的环境：每一轮都必须保持从观察到的行为到训练意图、可执行的实现以及实现的学习成果之间的一致性和紧密联系。在 $τ^2$-Bench、BFCL-v 上进行的广泛实验……

</details>

<details>
<summary><b>2. Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ben Krause |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NUS |
| **发布时间** | 2026-11-30T18:49:24Z |
| **关键词** | `Agentic` · `Reasoning` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2611.41874v1](http://arxiv.org/abs/2611.41874v1) |

**📝 摘要概括：**

> Millie 2 在一台配备 12 GB 内存的手机上运行一个具有 1770 亿个参数、百万个 token 上下文的语言模型。在这种长度下，其压缩后的权重和注意力数据占用 69.5 GB。这些方法使在手机上运行长上下文的大型语言模型成为现实，即使其压缩权重和注意力历史加起来远远超过手机的 RAM。

</details>

<details>
<summary><b>3. MExAS: Measuring Exhaustive Agentic Search</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Lyuxin David Zhang、Dan Roth、Tomer Wolfson |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、TRI |
| **发布时间** | 2026-11-30T18:48:23Z |
| **关键词** | `Agentic` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2611.41869v1](http://arxiv.org/abs/2611.41869v1) |

**📝 摘要概括：**

> 基于语言模型的代理已成为查询文档语料库的热门方法，为用户提供了轻松访问海量数据的途径。然而，以往关于代理搜索的研究大多忽视了穷尽式搜索的问题：即在大规模语料库中识别出所有相关答案。我们的代码库和数据已公开，可在此处访问： https://huggingface.co/datasets/CogComp/MExAS

</details>

<details>
<summary><b>4. In Search of Machine Normativity: Towards an Approach to Study Normativity in Large Language Models</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Stavros Anangou、Christoph Salge |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、Mila、TRI |
| **发布时间** | 2026-11-30T18:34:57Z |
| **关键词** | `Multi-Agent` |
| **原文链接** | [http://arxiv.org/abs/2611.41836v1](http://arxiv.org/abs/2611.41836v1) |

**📝 摘要概括：**

> 随着大型语言模型（LLM）和其他人工智能系统被整合到机构中，它们的个体行为已无法解释它们的集体行为，无论是政治机器人影响选举，还是定价算法暗中串通。规范是理解和引导人工智能以及人机协作群体的涌现行为的关键要素，但现有的定义并不适合这项任务。我们提出了一种两步法，该方法……

</details>

<details>
<summary><b>5. A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring with an Open-Weight Model</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ke Zhang、Pengzhen Lin、Zhouxing Shi、Maziar Raissi |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-11-30T18:27:01Z |
| **关键词** | `LLM Agent` · `Fine-tuning` |
| **原文链接** | [http://arxiv.org/abs/2611.41820v1](http://arxiv.org/abs/2611.41820v1) |

**📝 摘要概括：**

> 我们介绍了我们在 Lean Refactor Arena 中的开放赛道参赛作品，这是一个用于形式化定理证明和证明重构的通用 LLM 代理工具，而非经过训练的模型：它适用于任何 Lean 4 证明（包括基于 Mathlib 的项目），其提示不包含针对特定问题的证明技巧或内容。一个单一的开放权重 LLM，即 FP8 版本的 Qwen3.8-Flash-Next（未经过微调），在四块 A100 80 GB GPU 上通过 vLLM 提供服务……

</details>

<details>
<summary><b>6. FormalGen: Agentic formalization and verification of physical mechanisms for compositional design</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Lee Marom、Markus J. Buehler |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Mila |
| **发布时间** | 2026-11-30T18:24:26Z |
| **关键词** | `Multi-Agent` · `Agentic` · `Reasoning` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2611.41809v1](http://arxiv.org/abs/2611.41809v1) |

**📝 摘要概括：**

> 人工智能（AI）正在经历从开放式推理到形式化数学推理的转变。在物理科学领域，发现同样需要构建、组合和检验物理现实的表征，那么能否实现类似的转变呢？从 8 个机制增加到 32 个机制，单个定律的证明增加了四倍，而经证明重用认证的双机制链增加了 27 倍，这是累积发现的基础。

</details>

<details>
<summary><b>7. Can Small Language Models Be Fine-Tuned to Reliably Reason about Cardinal Directions?</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Dimitrios Andreakis、Robert E. Blackwell、Anthony G. Cohn、Manolis Koubarakis |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT |
| **发布时间** | 2026-11-30T18:24:02Z |
| **关键词** | `Reasoning` · `Benchmark` · `Embodied AI` · `Robotics` |
| **原文链接** | [http://arxiv.org/abs/2611.41807v1](http://arxiv.org/abs/2611.41807v1) |

**📝 摘要概括：**

> Cohn 和 Blackwell（2024 年、2025 年）发现，在方位推理任务中，小型语言模型的准确率明显低于大型语言模型。这种能力差距对在资源受限的边缘设备（例如实时具身机器人和本地导航代理）上部署具有空间感知能力的自主代理构成了重大障碍。所有脚本、数据集和实验结果均已在我们的 GitHub 上公开发布……

</details>

<details>
<summary><b>8. Priced, not passed: what accounting agents actually lose in a SPED-native audit environment</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Caio Theodoro、Matheus Theodoro |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、TRI |
| **发布时间** | 2026-11-30T18:22:51Z |
| **关键词** | `RAG` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2611.41804v1](http://arxiv.org/abs/2611.41804v1) |

**📝 摘要概括：**

> 代理评估通常将任务评定为通过或未通过，而经济错误则以货币进行非对称定价。malha生成一家巴西合成公司的完整会计年度——NF-e XML、复式簿记日记账、试算表、呈现的扫描源文件以及法定ECD和EFD-Contribuições申报——从冻结的分类法中注入缺陷，重新衍生下游工件以确保一致性，并以预期方式对代理的审计进行定价……

</details>

<details>
<summary><b>9. Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Runyu Chen、Peiwei Lin、Gaohui Liang、Li Luo、Liang Fan 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-11-30T17:31:44Z |
| **关键词** | `Agentic` · `Retrieval` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2611.41695v1](http://arxiv.org/abs/2611.41695v1) |

**📝 摘要概括：**

> 要从第一人称视角视频流中理解物理场景，需要跟踪物体在观察者移动时的处理、移动和相互关联情况，而这通常是在相关物体已离开视野之后。过去的观察结果可能仍然是准确的记录，但不再描述提出问题时的场景。它在所有三个基准上都实现了最佳的总体准确性，消融实验表明，状态图访问、事件处理……

</details>

<details>
<summary><b>10. Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Olabode Ajenifujah、Zhiqiao Dong、Baris Erol、Hassan Ghassemi-Armaki、Alp Ozdemir 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-11-30T17:29:27Z |
| **关键词** | `LLM Agent` · `RAG` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2611.41691v1](http://arxiv.org/abs/2611.41691v1) |

**📝 摘要概括：**

> 调用外部工具的大型语言模型 (LLM) 代理正被越来越多地提议用于制造业决策支持，但对于它们如何可靠地协调现有监控管道、如何出现故障以及成本如何，我们知之甚少。我们提出了一种与流程无关的评估工具，它将一个固定的监控模型封装在工具界面中，并通过与该模型计算出的参考值进行精确匹配来对答案进行评分，从而使……

</details>

<details>
<summary><b>11. Time to Ground: Can GUI Grounding Match Human Efficiency?</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Chenhao Dang、Jiahe Song、Tonghan Wang、Xiaoce Wang、Li Meng 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-11-30T17:14:17Z |
| **关键词** | `Reasoning` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2611.41659v1](http://arxiv.org/abs/2611.41659v1) |

**📝 摘要概括：**

> GUI 任务需要反复进行视觉定位，其效率是决定完成时间的关键。相对于人类的效率对于智能体的实用价值和采用至关重要。SS-E 和 H-GATE 支持以人为参照的效率评估，并指导开发准确、响应迅速的 GUI 代理。

</details>

<details>
<summary><b>12. HoloMotion-2 Technical Report</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Liu Liu、Xihan Ma、Lulu Cao、Xuyuan Miao、Bo Zhang 等（共 10 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-11-30T17:05:10Z |
| **关键词** | `Benchmark` · `Embodied AI` |
| **原文链接** | [http://arxiv.org/abs/2611.41643v1](http://arxiv.org/abs/2611.41643v1) |

**📝 摘要概括：**

> 要实现通用人形机器人控制，就需要超越僵化的单格式跟踪界面，以服务于各种上游系统，从遥操作器和运动规划器到高级具身智能体。这就需要一个通用的全身控制器，能够执行任何指令，涵盖空间和时间上稀疏的姿态目标、任务级目标，以及最终像自然语言这样的多模态指令。我们的代码和模型……

</details>

<details>
<summary><b>13. Model or Scaffold? Decomposing the Ability of AI Coding Agents with Explanatory Item Response Theory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Okan Bulut |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-11-30T16:52:04Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2611.41619v1](http://arxiv.org/abs/2611.41619v1) |

**📝 摘要概括：**

> 编码代理是位于脚手架内的语言模型，脚手架是为模型提供工具、提示和重试的程序。排行榜报告每个代理的解决率，但无法说明其中有多少归功于模型，有多少归功于脚手架。自适应测试从 25 个任务中恢复了全基准能力，相关系数为 0.98。

</details>

<details>
<summary><b>14. OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Junhan Shi、Qiyi Wang、Zhenning Shi、Xiongwei Wu、Ming Ma 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、TRI |
| **发布时间** | 2026-11-30T16:38:12Z |
| **关键词** | `RAG` · `Retrieval` · `Benchmark` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2611.41580v1](http://arxiv.org/abs/2611.41580v1) |

**📝 摘要概括：**

> 与用户互动数天或数月的多模态代理不仅要记住所说的话，还要记住所展示、所听见和所播放的内容。当前的记忆基准所涵盖的模态有限，且通常依赖于将检索和答案生成错误混为一谈的综合得分。评估代码 (https://github.com/jshmshijh/OmniMemBench) 和基准数据集 (https://huggingface.co/datasets/jshmsjh/OmniMemBench) 均已公开发布……

</details>

<details>
<summary><b>15. RoboNoid: Scaling Humanoid Intelligence through Agentic Composition and Adaptation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yu Bai、Ziyi Bai、Ming-Ming Yu、Chaojie Li、Chaoyi Xu 等（共 13 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT、TRI |
| **发布时间** | 2026-11-30T16:08:44Z |
| **关键词** | `Agentic` · `Reasoning` · `Robotics` |
| **原文链接** | [http://arxiv.org/abs/2611.41507v1](http://arxiv.org/abs/2611.41507v1) |

**📝 摘要概括：**

> 尽管机器人技术和基础模型取得了相当大的进步，但对于通用人形智能需要哪些数据、表征和架构，人们的理解仍然有限。要应对这一挑战，就需要将人形机器人视为在真实环境中运行的自主系统，而不仅仅是单独学习的任务的集合。本报告介绍了由此产生的架构、实证发现……

</details>

<details>
<summary><b>16. SurvAIval: Measuring Self-Preservation in Multi-Turn, Tool-Using AI Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xiangdong Zhang、Wenhan Li、Kevin Lu、Jishnu Mittapalli、Joel Mire 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-11-30T15:44:52Z |
| **关键词** | `AI Agent` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2611.41440v1](http://arxiv.org/abs/2611.41440v1) |

**📝 摘要概括：**

> 人工智能代理越来越多地为其服务的人做出决策，包括影响代理自身决策，例如报告自身的错误、放弃权限或将工作移交给替代者。在这些情况下，智能体可能会表现出自保行为：它采取行动来阻止、延迟或逆转自身的停用、替换、限制或再训练，而不是满足委托人的需求。我们的结果表明了为什么评估……

</details>

<details>
<summary><b>17. AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Dongrui Liu、Qingyu Liu、Tianyi Zhou、Donghang Duan、Yilian Shi 等（共 41 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-11-30T15:43:10Z |
| **关键词** | `Agentic` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2611.41434v1](http://arxiv.org/abs/2611.41434v1) |

**📝 摘要概括：**

> 最近的大型语言模型（LLM）代理在复杂的长程任务中表现出有希望的能力，但同时也带来了更具挑战性和更隐蔽的安全风险。在本文中，我们提出了一种高效的框架，用于描述、评估和缓解长周期智能体任务中的这些风险。所有模型和数据集均已公开发布。

</details>

<details>
<summary><b>18. Language-model agents map and edit the weights of climate emulators</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Dmitrii Pantiukhin、Ivan Kuznetsov、Kacper Nowak、Boris Shapkin、Nikolay Koldunov |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-11-30T15:39:41Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2611.41428v1](http://arxiv.org/abs/2611.41428v1) |

**📝 摘要概括：**

> 机器学习天气和气候模拟器的运行速度远快于基于物理的模型，但一些长期运行的模拟器会出现漂移、产生偏差或失败。发布的权重是固定的，重新训练权重需要计算资源。然而，它们表明模拟器的权重可以被测量、测试和调整，这是朝着解释这些模型如何运作迈出的一步。

</details>

<details>
<summary><b>19. OpenQlaw-v2: A Unified Agentic AI Assistant for Analysis of 2D Quantum Materials</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Sankalp Pandey、Thanh-Dat Truong、Tim Faltermeier、Nicholas Borys、Hugh Churchill 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NTU |
| **发布时间** | 2026-11-30T15:38:40Z |
| **关键词** | `Agentic` · `Reasoning` · `Planning` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2611.41425v1](http://arxiv.org/abs/2611.41425v1) |

**📝 摘要概括：**

> 对二维 (2D) 量子材料进行交互式检测需要对连续的请求进行视觉表征和推理。现有的 OpenQlaw 工作流程使用通用代理来协调独立的材料分析专家，需要部署两个模型。这些发现表明，将领域专家转变为用于材料选择和制造规划的检测代理具有潜力。

</details>

<details>
<summary><b>20. SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xiangyuan Xue、Yifan Zhou、Shengji Tang、Zidong Wang、Zeyu Lu 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-11-30T15:37:05Z |
| **关键词** | `Agentic` · `Reinforcement Learning` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2611.41420v1](http://arxiv.org/abs/2611.41420v1) |

**📝 摘要概括：**

> 将上下文压缩技术集成到智能体强化学习 (RL) 中，使基于大型语言模型 (LLM) 的智能体能够克服上下文窗口的限制，并在长视野任务中进行更全面的探索和学习。然而，当前集成压缩技术的智能体强化学习仅通过稀疏的结果奖励来监督轨迹，这无法判断任务失败是由于摘要中的错误或遗漏，还是由于……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-10-25 | 0 篇 | [2026-10-25.md](daily/2026-10-25.md) |
| 2026-10-24 | 0 篇 | [2026-10-24.md](daily/2026-10-24.md) |
| 2026-10-23 | 20 篇 | [2026-10-23.md](daily/2026-10-23.md) |
| 2026-10-22 | 20 篇 | [2026-10-22.md](daily/2026-10-22.md) |
| 2026-10-21 | 20 篇 | [2026-10-21.md](daily/2026-10-21.md) |
| 2026-10-20 | 0 篇 | [2026-10-20.md](daily/2026-10-20.md) |
| 2026-10-18 | 0 篇 | [2026-10-18.md](daily/2026-10-18.md) |
| 2026-10-17 | 0 篇 | [2026-10-17.md](daily/2026-10-17.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-01 10:24 UTC*
