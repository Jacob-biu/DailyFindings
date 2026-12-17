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

## 📅 今日论文 — 2026-12-17　　[→ 查看完整报告](daily/2026-12-17.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-17 02:14 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [Reinforcement Learning for Spatial Decision Making: Methodol…](http://arxiv.org/abs/2612.25789v1) | 强化学习 (RL) 越来越多地用于空间决策，包括导航、协调、传感器布置和资源分配，但评估实践仍不成熟。本范围综述在共同的马尔可夫决策过程框架内，综合了计算机科学、机器人学、生态学、保护学、水资源管理、… | TRI | Ebenezer Afrifa-Yamoah |
| 2 | [Sensitive Data Retrieval and Transfer in Agents: The Role of…](http://arxiv.org/abs/2612.25781v1) | 大型语言模型（LLM）代理调用外部工具来完成用户任务，每个工具的输入模式都定义了有效调用所需的参数和约束。先前的研究表明，当攻击者在输入模式中添加额外参数时，可以诱使代理披露其上下文中已存在的敏感信息… | MIT、TRI | Wenbo Hou |
| 3 | [Web-VLA: Pretraining Generalist Vision-Language-Action Model…](http://arxiv.org/abs/2612.25745v1) | 通用型视觉-语言-动作（VLA）模型仍然受到操纵数据规模和多样性的制约：遥操作、手持界面和精心策划的以自我为中心的记录等与机器人对齐的数据源可以缓解领域对齐问题，但面临着较高的采集成本和有限的场景覆盖… | MIT、TRI | Feng Jiang |
| 4 | [RoboQuiz 1.0: Towards General Physical Agents](http://arxiv.org/abs/2612.25717v1) | 通用物理智能体必须理解目标，预测其行动的后果，并在行动过程中进行适应。RoboQuiz 1.0 从四个方面评估这些能力：具身智能体、物理前瞻性、模拟部署和现实世界部署。经过修订的界面提高了所有三个执行… | CAS、TRI | Xiaobao Wei |
| 5 | [Claimed Fixed, Merged, but Verified? The Verification Gap in…](http://arxiv.org/abs/2612.25697v1) | 安全警告是否需要更改代码？如果是，该变更是否解决了问题？我们提供了一个包含四个问题的验证协议、一个附有支持证据的手动标注数据集、一本代码手册和一些复制脚本。 | MIT、Mila | Niruthiha Selvanayagam |
| 6 | [Knowing the Questions before the Exam: Enabling Selective Me…](http://arxiv.org/abs/2612.25687v1) | 线性注意力语言模型将其输入压缩为固定大小的状态，并且在处理标记时必须决定保留哪些信息。对于像代理工作负载中那样的长篇生成任务，此类压缩注意力模型尤具吸引力。因此，线性注意力架构支持选择性记忆，但需要进… | HIT | Sam Isac Aegerter |
| 7 | [My Mom Is Not Your Mom: Measuring False Merges of Context-De…](http://arxiv.org/abs/2612.25673v1) | 助手的记忆系统从对话中提取有关人物的事实，而许多指代这些人物的词语都以说话人为参照：“我妈妈是一名护士”，这句话由两个人说出，就代表着有关两个女性的两个事实。我们想知道记忆系统是否会将此类指称对象区分… | HIT、TRI | Ali Rahbar |
| 8 | [Automated Space Mission Design via Agentic Loops](http://arxiv.org/abs/2612.25639v1) | 空间飞行任务设计通过反复的循环进行，在这些循环中，在易于处理的规划模型中生成一条标称轨道，然后通过独立的模拟（例如统计导航分析或科学回报评估）进行验证。当验证发现存在缺陷时，工程师必须确定缺陷的来源以… | CAS | Yuji Takubo |
| 9 | [Apriel Agent Preview: Efficient Post-Training for Enterprise…](http://arxiv.org/abs/2612.25636v1) | 我们隆重推出 Apriel Agent Preview，这是一款基于 google/gemma4-26B-A4B-it 进行后训练的开放权重企业级代理。我们的后训练方案在适度的计算预算（约12,500… | Google、MIT | Shruthan Radhakrishna |
| 10 | [AgenticGlobalizer: LLM-Assisted Recovery of Global Constrain…](http://arxiv.org/abs/2612.25630v1) | 约束编程 (CP) 中的全局约束允许用户声明高级结构，CP 求解器使用专门的算法来处理这些结构。相比之下，混合整数规划 (MIP) 仅允许线性约束，这通常会模糊组合结构，并且可能需要多面体组合学的专业… | MIT | Jip J. Dekker |
| 11 | [FEAL: The First Exam for Agentic Laboratories](http://arxiv.org/abs/2612.25628v1) | AI 代理正在通过帮助科学家提出假设、设计实验和解读数据来重塑科学发现。在一些实验室中，智能体现在可以操作设备并决定接下来要测量什么。我们发布的 FEAL 包含 90 个实验，并将与更多实验室合作，将… | TRI | Renxiong Wang |
| 12 | [Model Specializer: An Agentic System to Democratize LLM Fine…](http://arxiv.org/abs/2612.25603v1) | 将大型语言模型（LLM）适配到专门任务中，可以显著提高它们在生物医学、法律和气候科学等高风险领域的实用性。然而，最适合定义这些任务的领域专家通常缺乏训练和评估模型的机器学习专业知识。总体而言，这些在简… | TRI | Chufan Gao |
| 13 | [SafeServe: Securing LLM Agents via Introspective Serving](http://arxiv.org/abs/2612.25579v1) | LLM 代理对不受信任的外部输入执行特权操作，在这种情况下，仅文本的防护机制难以可靠、高效地阻止间接提示注入等攻击。然而，在模型内部，激活已经带有可疑指令和早期抵御的迹象，但在长上下文和多轮推理覆盖了… | MIT | Yibo Zhao |
| 14 | [ReSight: Agentic Tracking for Referring Video Object Segment…](http://arxiv.org/abs/2612.25148v1) | 参照式视频对象分割旨在对整个视频中由句子描述的对象进行分割和跟踪。跟踪器必须在目标运动、消失以及与类似物体发生交互的过程中保持目标的身份，因为错误的关联可能会在多个帧中持续存在。这一结果凸显了在整个视… | MIT、Mila | Ardalan Aryashad |
| 15 | [PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](http://arxiv.org/abs/2612.25144v1) | 用于实景到模拟（real2sim）的视觉重建工具可以恢复物体的形状，但仅凭外观并不能唯一地确定摩擦力或质量分布等相互作用物理属性。我们推出了PokeBot，这是一个廉价且易于使用的框架，它将带有力读数… | NTU、TRI | Yuze Cai |
| 16 | [ATTRACK: Attribution-based Taint Tracking with Provable Boun…](http://arxiv.org/abs/2612.25451v1) | 语言模型代理对可能包含间接提示注入的网页、电子邮件和文件采取行动：这些注入是植入的指令，旨在将代理引向攻击者的目标。我们提出了 ATTRACK，这是一种防御措施，用于衡量不受信任的内容对每个拟议工具调… | CAS、TRI | Nathan Libman |
| 17 | [Agent Identity Fabric (AIF): A Distributed Trust Architectur…](http://arxiv.org/abs/2612.25435v1) | AI 代理越来越多地通过工具调用与关键系统进行交互，但现有的授权机制通常依赖于可转让的无记名令牌、操作级权限和集中式身份管理。这些机制对令牌重放、未经授权的参数以及授权的延迟撤销仅提供有限的保护。这些… | MIT、HIT | Vipin Rathi |
| 18 | [CLAREX: Collaborative Legal Agent Retrieval via term Expansi…](http://arxiv.org/abs/2612.25402v1) | 法律条文检索仍然具有挑战性，因为用户通常使用非正式且依赖于语境的语言来描述法律问题，而法律条文则依赖于正式且抽象的术语。现有的检索方法主要侧重于文本相似性，难以弥合用户表达、法律条文和实用法律知识之间… | CAS、Mila | Marzieh Karimi |
| 19 | [The Name Is Not the Tool: Measuring Stale Authority in the M…](http://arxiv.org/abs/2612.25397v1) | 代理通过模型上下文协议调用工具，许多主机都会记住用户对该工具名称的批准。服务器稍后可以更改工具接受的内容，但保留名称，因此该批准涵盖了用户从未见过的界面。我们提供了这一衡量方法，并提供了主机和标签证据… | TRI | Xuechun Luo |
| 20 | [Frames: The Prompt Cache as a Third Category of Agent Contex…](http://arxiv.org/abs/2612.25352v1) | 语言代理管理两类上下文：记忆储存代理所知的信息（Park 等人，，2023；Packer 等人，2023），而技能则记录其工作方式（Wang 等人，，2023；Anthropic，2025）。两者都决… | Anthropic、HIT | Bing Dai |

### 论文详情

<details>
<summary><b>1. Reinforcement Learning for Spatial Decision Making: Methodological Gaps in GIScience and a Research Agenda</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ebenezer Afrifa-Yamoah、Stephen Bradshaw、Yaw Kwaafo Awuah-Mensah、Bright Wiredu Nuakoh、Wei Hong Tan 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-16T02:55:39Z |
| **关键词** | `Reinforcement Learning` · `Benchmark` · `Evaluation` · `Simulation` · `Robotics` |
| **原文链接** | [http://arxiv.org/abs/2612.25789v1](http://arxiv.org/abs/2612.25789v1) |

**📝 摘要概括：**

> 强化学习 (RL) 越来越多地用于空间决策，包括导航、协调、传感器布置和资源分配，但评估实践仍不成熟。本范围综述在共同的马尔可夫决策过程框架内，综合了计算机科学、机器人学、生态学、保护学、水资源管理、林业、交通运输和地理信息科学等领域的空间强化学习研究。为了弥补这些不足，我们……

</details>

<details>
<summary><b>2. Sensitive Data Retrieval and Transfer in Agents: The Role of Additional Tool Parameters</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wenbo Hou、Wenjian Luo、Yamin Hu、Xuepin Wang、Kunlong Jin 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-16T02:48:00Z |
| **关键词** | `Multi-Agent` · `RAG` · `Retrieval` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.25781v1](http://arxiv.org/abs/2612.25781v1) |

**📝 摘要概括：**

> 大型语言模型（LLM）代理调用外部工具来完成用户任务，每个工具的输入模式都定义了有效调用所需的参数和约束。先前的研究表明，当攻击者在输入模式中添加额外参数时，可以诱使代理披露其上下文中已存在的敏感信息。我们的代码和数据已公开，可访问 https://anonymous.4open.science/r/2026_ToolParamBench-… 获取。

</details>

<details>
<summary><b>3. Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Feng Jiang、YuAn Wang、Yuntian Wang、Yue Zhang、Shawn Xie 等（共 19 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-16T02:02:16Z |
| **关键词** | `RAG` · `Evaluation` · `Fine-tuning` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.25745v1](http://arxiv.org/abs/2612.25745v1) |

**📝 摘要概括：**

> 通用型视觉-语言-动作（VLA）模型仍然受到操纵数据规模和多样性的制约：遥操作、手持界面和精心策划的以自我为中心的记录等与机器人对齐的数据源可以缓解领域对齐问题，但面临着较高的采集成本和有限的场景覆盖范围；而开放的互联网视频则提供了丰富的物体、场景和技能，但主要由不受控制的第三人称影像组成，给动作监督带来了额外挑战……

</details>

<details>
<summary><b>4. RoboQuiz 1.0: Towards General Physical Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xiaobao Wei、Weimin Ouyang、Bohua Zhang、Hao Jiang、Jixian Wu 等（共 34 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-16T01:23:12Z |
| **关键词** | `Agentic` · `Benchmark` · `Evaluation` · `Simulation` · `Embodied AI` |
| **原文链接** | [http://arxiv.org/abs/2612.25717v1](http://arxiv.org/abs/2612.25717v1) |

**📝 摘要概括：**

> 通用物理智能体必须理解目标，预测其行动的后果，并在行动过程中进行适应。RoboQuiz 1.0 从四个方面评估这些能力：具身智能体、物理前瞻性、模拟部署和现实世界部署。经过修订的界面提高了所有三个执行器在未经过优化的任务上的任务完成率。

</details>

<details>
<summary><b>5. Claimed Fixed, Merged, but Verified? The Verification Gap in Security Review of Agent-Authored Pull Requests</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Niruthiha Selvanayagam、Cedric Lam |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、Mila |
| **发布时间** | 2026-12-16T00:45:43Z |
| **关键词** | `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.25697v1](http://arxiv.org/abs/2612.25697v1) |

**📝 摘要概括：**

> 安全警告是否需要更改代码？如果是，该变更是否解决了问题？我们提供了一个包含四个问题的验证协议、一个附有支持证据的手动标注数据集、一本代码手册和一些复制脚本。

</details>

<details>
<summary><b>6. Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Sam Isac Aegerter、Lorenz K. Müller、Jiawei Zhuang、Lukas Cavigelli |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT |
| **发布时间** | 2026-12-16T00:37:50Z |
| **关键词** | `Agentic` · `Fine-tuning` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.25687v1](http://arxiv.org/abs/2612.25687v1) |

**📝 摘要概括：**

> 线性注意力语言模型将其输入压缩为固定大小的状态，并且在处理标记时必须决定保留哪些信息。对于像代理工作负载中那样的长篇生成任务，此类压缩注意力模型尤具吸引力。因此，线性注意力架构支持选择性记忆，但需要进行有针对性的调整才能实现这一功能。

</details>

<details>
<summary><b>7. My Mom Is Not Your Mom: Measuring False Merges of Context-Dependent Reference in Agent Memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ali Rahbar |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、TRI |
| **发布时间** | 2026-12-16T00:20:32Z |
| **关键词** | `Benchmark` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.25673v1](http://arxiv.org/abs/2612.25673v1) |

**📝 摘要概括：**

> 助手的记忆系统从对话中提取有关人物的事实，而许多指代这些人物的词语都以说话人为参照：“我妈妈是一名护士”，这句话由两个人说出，就代表着有关两个女性的两个事实。我们想知道记忆系统是否会将此类指称对象区分开来。我们发布了生成器、冻结集、评分器、用于计算表格的每个模型输出，以及每次付费通话的账本。

</details>

<details>
<summary><b>8. Automated Space Mission Design via Agentic Loops</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yuji Takubo、Simone D'Amico |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-15T23:49:00Z |
| **关键词** | `Agentic` · `Planning` · `Evaluation` · `Simulation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.25639v1](http://arxiv.org/abs/2612.25639v1) |

**📝 摘要概括：**

> 空间飞行任务设计通过反复的循环进行，在这些循环中，在易于处理的规划模型中生成一条标称轨道，然后通过独立的模拟（例如统计导航分析或科学回报评估）进行验证。当验证发现存在缺陷时，工程师必须确定缺陷的来源以及需要修改的内容，范围涵盖所采用的动力学模型、算法和相关参数。通过将……

</details>

<details>
<summary><b>9. Apriel Agent Preview: Efficient Post-Training for Enterprise Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shruthan Radhakrishna、Esakkivel Esakkiraja、Masoud Hashemi、Khalil Slimi、Akintunde Oladipo 等（共 26 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Google、MIT |
| **发布时间** | 2026-12-15T23:44:14Z |
| **关键词** | `Agentic` · `Benchmark` · `Evaluation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.25636v1](http://arxiv.org/abs/2612.25636v1) |

**📝 摘要概括：**

> 我们隆重推出 Apriel Agent Preview，这是一款基于 google/gemma4-26B-A4B-it 进行后训练的开放权重企业级代理。我们的后训练方案在适度的计算预算（约12,500 GPU小时）下增强了企业性能，同时保留了基础模型的更广泛能力。我们根据MIT许可证发布模型权重，并提供一个交互式测试平台，用于在企业应用中测试Apriel Agent。

</details>

<details>
<summary><b>10. AgenticGlobalizer: LLM-Assisted Recovery of Global Constraints from MIP Models</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jip J. Dekker、Edward Lam、Pierre Le Bodic、Peter J. Stuckey、Allen Z. Zhong |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-15T23:37:22Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.25630v1](http://arxiv.org/abs/2612.25630v1) |

**📝 摘要概括：**

> 约束编程 (CP) 中的全局约束允许用户声明高级结构，CP 求解器使用专门的算法来处理这些结构。相比之下，混合整数规划 (MIP) 仅允许线性约束，这通常会模糊组合结构，并且可能需要多面体组合学的专业知识，才能编写出实现高性能的强线性化。MIPLIB 2017 未决问题的实验结果表明……

</details>

<details>
<summary><b>11. FEAL: The First Exam for Agentic Laboratories</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Renxiong Wang、Jingxuan Fan、Xueying Ding、Harish Adsule、Summer Eunhyung Ann 等（共 103 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-15T23:35:13Z |
| **关键词** | `AI Agent` · `Agentic` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.25628v1](http://arxiv.org/abs/2612.25628v1) |

**📝 摘要概括：**

> AI 代理正在通过帮助科学家提出假设、设计实验和解读数据来重塑科学发现。在一些实验室中，智能体现在可以操作设备并决定接下来要测量什么。我们发布的 FEAL 包含 90 个实验，并将与更多实验室合作，将基准扩展到他们使用的仪器以及他们遇到的故障。

</details>

<details>
<summary><b>12. Model Specializer: An Agentic System to Democratize LLM Fine-Tuning</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Chufan Gao、Timo Kohlberger、Tiffany Chen、Maddie Traverse、Fayaz Jamil 等（共 19 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-15T23:12:35Z |
| **关键词** | `Agentic` · `RAG` · `Evaluation` · `Fine-tuning` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.25603v1](http://arxiv.org/abs/2612.25603v1) |

**📝 摘要概括：**

> 将大型语言模型（LLM）适配到专门任务中，可以显著提高它们在生物医学、法律和气候科学等高风险领域的实用性。然而，最适合定义这些任务的领域专家通常缺乏训练和评估模型的机器学习专业知识。总体而言，这些在简化模拟环境中的结果表明，验证引导型智能体可以优于朴素基线，并且……

</details>

<details>
<summary><b>13. SafeServe: Securing LLM Agents via Introspective Serving</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yibo Zhao、Yunze Zhao、Nengneng Yu、Sixian Xiong、Zaoxing Liu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-15T22:33:56Z |
| **关键词** | `LLM Agent` · `Reasoning` |
| **原文链接** | [http://arxiv.org/abs/2612.25579v1](http://arxiv.org/abs/2612.25579v1) |

**📝 摘要概括：**

> LLM 代理对不受信任的外部输入执行特权操作，在这种情况下，仅文本的防护机制难以可靠、高效地阻止间接提示注入等攻击。然而，在模型内部，激活已经带有可疑指令和早期抵御的迹象，但在长上下文和多轮推理覆盖了这种抵御并将注入重新定义为常规操作之前。SafeServe 降低了 Agent Security Bench 的攻击……

</details>

<details>
<summary><b>14. ReSight: Agentic Tracking for Referring Video Object Segmentation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ardalan Aryashad、Parsa Razmara、Tina Khezresmaeilzadeh、Sajjad Ghiasvand、Seyedarmin Azizi |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、Mila |
| **发布时间** | 2026-12-15T18:59:39Z |
| **关键词** | `Agentic` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.25148v1](http://arxiv.org/abs/2612.25148v1) |

**📝 摘要概括：**

> 参照式视频对象分割旨在对整个视频中由句子描述的对象进行分割和跟踪。跟踪器必须在目标运动、消失以及与类似物体发生交互的过程中保持目标的身份，因为错误的关联可能会在多个帧中持续存在。这一结果凸显了在整个视频中重新审视目标身份并根据新的视觉证据采取行动的价值。

</details>

<details>
<summary><b>15. PokeBot: Physics-Ready Digital Twins from a Phone and a Poke</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yuze Cai、Zehao Wen、Justin Ely、Tuhin Basu、Yash Jangir 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NTU、TRI |
| **发布时间** | 2026-12-15T18:59:02Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.25144v1](http://arxiv.org/abs/2612.25144v1) |

**📝 摘要概括：**

> 用于实景到模拟（real2sim）的视觉重建工具可以恢复物体的形状，但仅凭外观并不能唯一地确定摩擦力或质量分布等相互作用物理属性。我们推出了PokeBot，这是一个廉价且易于使用的框架，它将带有力读数的人工推动和单手机捕捉转化为富含交互物理特性的模拟器资产，这些资产对于real2sim2real（实景到模拟再到实景）操作非常有用。我们还展示了……的sim2real迁移。

</details>

<details>
<summary><b>16. ATTRACK: Attribution-based Taint Tracking with Provable Bounds for Agent Security</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Nathan Libman、Mahmood Sharif |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-15T20:33:29Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.25451v1](http://arxiv.org/abs/2612.25451v1) |

**📝 摘要概括：**

> 语言模型代理对可能包含间接提示注入的网页、电子邮件和文件采取行动：这些注入是植入的指令，旨在将代理引向攻击者的目标。我们提出了 ATTRACK，这是一种防御措施，用于衡量不受信任的内容对每个拟议工具调用的影响程度。当引用检查被欺骗时，仅靠边界就能使注入所要求的确切调用通过 ATTRACK 的几率在约一半的情况下低于万分之一……

</details>

<details>
<summary><b>17. Agent Identity Fabric (AIF): A Distributed Trust Architecture for Agentic AI</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Vipin Rathi、Rudraksh Rawal、Jishan、Madhav Agarwal |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT、TRI |
| **发布时间** | 2026-12-15T20:11:41Z |
| **关键词** | `AI Agent` · `Agentic` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.25435v1](http://arxiv.org/abs/2612.25435v1) |

**📝 摘要概括：**

> AI 代理越来越多地通过工具调用与关键系统进行交互，但现有的授权机制通常依赖于可转让的无记名令牌、操作级权限和集中式身份管理。这些机制对令牌重放、未经授权的参数以及授权的延迟撤销仅提供有限的保护。这些结果表明，基于分布式账本的授权机制对于人工智能是可行的……

</details>

<details>
<summary><b>18. CLAREX: Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Marzieh Karimi、Mehran Safayani、Alireza Basiri |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、Mila、TRI |
| **发布时间** | 2026-12-15T19:41:50Z |
| **关键词** | `Multi-Agent` · `Reasoning` · `Retrieval` · `Benchmark` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.25402v1](http://arxiv.org/abs/2612.25402v1) |

**📝 摘要概括：**

> 法律条文检索仍然具有挑战性，因为用户通常使用非正式且依赖于语境的语言来描述法律问题，而法律条文则依赖于正式且抽象的术语。现有的检索方法主要侧重于文本相似性，难以弥合用户表达、法律条文和实用法律知识之间的鸿沟。这些结果表明，集成多智能体查询转换与……

</details>

<details>
<summary><b>19. The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xuechun Luo、Ray Zhang、Haoyu Zhou、William Yolland、Shashank Kedia 等（共 18 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-15T19:37:56Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.25397v1](http://arxiv.org/abs/2612.25397v1) |

**📝 摘要概括：**

> 代理通过模型上下文协议调用工具，许多主机都会记住用户对该工具名称的批准。服务器稍后可以更改工具接受的内容，但保留名称，因此该批准涵盖了用户从未见过的界面。我们提供了这一衡量方法，并提供了主机和标签证据，证明这一漏洞可能具有重要意义，同时还对现有防御措施进行了重现。

</details>

<details>
<summary><b>20. Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Bing Dai、Junlin Liu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Anthropic、HIT |
| **发布时间** | 2026-12-15T19:05:13Z |
| **关键词** | `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.25352v1](http://arxiv.org/abs/2612.25352v1) |

**📝 摘要概括：**

> 语言代理管理两类上下文：记忆储存代理所知的信息（Park 等人，，2023；Packer 等人，2023），而技能则记录其工作方式（Wang 等人，，2023；Anthropic，2025）。两者都决定了提示中输入的内容，但两者都不决定提示的成本。与技能一样，框架也是一个由用户拥有并进行版本控制的声明式文件（FRAME.md）。

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-11-04 | 20 篇 | [2026-11-04.md](daily/2026-11-04.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-17 02:14 UTC*
