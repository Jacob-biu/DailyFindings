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

## 📅 今日论文 — 2026-12-16　　[→ 查看完整报告](daily/2026-12-16.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-16 09:44 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [ReSight: Agentic Tracking for Referring Video Object Segment…](http://arxiv.org/abs/2612.25148v1) | 参照式视频对象分割旨在对整个视频中由句子描述的对象进行分割和跟踪。跟踪器必须在目标运动、消失以及与类似物体发生交互的过程中保持目标的身份，因为错误的关联可能会持续存在于多个帧中。这一结果凸显了在整个视… | MIT、Mila | Ardalan Aryashad |
| 2 | [PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](http://arxiv.org/abs/2612.25144v1) | 用于实景到模拟（real2sim）的视觉重建工具可以恢复物体的形状，但仅凭外观并不能唯一地确定摩擦力或质量分布等相互作用物理属性。我们推出了PokeBot，这是一个廉价且易于使用的框架，它将带有力读数… | NTU、TRI | Yuze Cai |
| 3 | [CPGLM: An Agentic Workflow for Drafting Clinical Practice Gu…](http://arxiv.org/abs/2612.25099v1) | 临床实践指南需要反复进行证据检索、筛选、评估、综合、建议制定和文件编制。大型语言模型可能会减轻起草负担，但不受约束的生成并不适合指南的制定，因为黑盒输出可能会出现幻觉，模糊证据与建议之间的联系，并使生… | TRI | Xuan Zhong Feng |
| 4 | [AnchorOpt: Structured Runtime Optimization in Agent Harnesse…](http://arxiv.org/abs/2612.25069v1) | Agent 约束机制负责管理与语言模型相关的重大运行时决策，包括工具调用、持久状态修改和错误恢复。共同优化这些决策具有挑战性：干预措施的布置决定了可以观察和执行的内容，信号和策略必须共同设计，局部修改… | MIT | Wei Sun |
| 5 | [Measuring AI Abilities to Conceal and Detect Off Task Action…](http://arxiv.org/abs/2612.25063v1) | 在本文中，我们对 13 个模型作为智能体和 27 个模型作为监视器进行了评估，涵盖了来自 SHUSHCAST 和 LinuxArena 的 491 对主任务和副任务，以跟踪 2024 年 8 月至 2… | MIT、CAS | Neev Parikh |
| 6 | [Lossless Is Not a Benchmark Score: An Occurrence Contract an…](http://arxiv.org/abs/2612.25039v1) | 位于另一个代理框架内的记忆插件并不拥有记录：主机负责重播、重试、合并和重启记录。这样的插件如何证明它不会丢失任何消息，也不会存储任何静默副本？此类得分需要谨慎对待：文本匹配器在所提供的上下文中未找到一… | CAS、TRI | Andrew Ryan |
| 7 | [Multi-Agent Zero Trust Framework for Cyber Attacks Detection…](http://arxiv.org/abs/2612.25038v1) | 零信任架构 (ZTA) 要求持续验证用户、设备和活动会话，以强制实施最低权限访问。然而，大多数现有的访问控制方法仅在初始授权时评估信任，导致活动会话容易受到身份验证后的网络攻击，例如设备状态漂移、凭证… | MIT、HIT | Shovan Roy |
| 8 | [BoRSI: Brain-Oriented Recursive Self-Improvement for Agents](http://arxiv.org/abs/2612.24958v1) | 自我改进使通用型智能体能够积累能力并适应新任务。然而，针对特定任务的学习可能会过度拟合反馈并干扰先验知识，从而限制记忆的泛化能力。结果表明，通过这种受大脑启发的智能体记忆组织方式，可以实现经验的复用。 | MIT、HIT | Yanjing Yang |
| 9 | [Generic Identification of Finite Luce Mixtures from Menu Var…](http://arxiv.org/abs/2612.24954v1) | 本文研究了如何从聚合选择数据中识别Luce规则的有限混合。我考虑由有限多个类型组成的行为主体群体，这些类型的效用和权重未知。该证明是构造性的，并提供了一种从数据中恢复效用和权重的程序。 | NUS、TRI | Elchin Suleymanov |
| 10 | [When Vision Needs a Second Look: Tool-Augmented Iterative Pe…](http://arxiv.org/abs/2612.24920v1) | 地球观测（EO）使用卫星和航空影像来监测地球表面，为基础设施、农业和气候变化等领域的关键应用提供支持。随着政府和行业扩大EO管道的规模，可靠的自动化已变得至关重要。GeoScout-Agent 一贯能… | MIT | Atul Dev |
| 11 | [AMS-LayoutBench: Graded Physical Verification and Mismatch-A…](http://arxiv.org/abs/2612.24915v1) | 如果另一个连接仍处于打开状态，则二进制验证不会对修复断开的连接给予认可。名义模拟可能会漏掉设备不匹配情况下的故障。即使每个电路尝试三次，在不匹配的情况下，每个智能体解决的电路也至少少了三分之一。 | CAS | Tianrun Gou |
| 12 | [Memory-Enabled AI Agents Achieve Continual Improvement in Bi…](http://arxiv.org/abs/2612.24873v1) | 科学研究是一项积累性的工作，每次研究都会产生方法论知识，这些知识应该为下一次研究提供指导。然而，目前的人工智能科学代理大多是从零开始进行每次研究，并且从自身经验中可靠积累能力的能力有限。借助可读、可检… | MIT | Chen Jin |
| 13 | [Forgetting Is Affordable When Information Is Recoverable: Un…](http://arxiv.org/abs/2612.24831v1) | 传统的键值（KV）缓存会随着上下文长度$T$而在线性地占用GPU内存。我们推出了SpillKV，这是一种四层内存架构，适用于混合循环-注意力LLM，其建立在一个原则之上：当信息可恢复时，遗忘是可以承受… | HIT、TRI | Yingming Mao |
| 14 | [Smoke Before Fire: Sequential VLA Failure Detection for Time…](http://arxiv.org/abs/2612.24820v1) | 对于冻结的视觉-语言-动作 (VLA) 策略，早期故障检测仍然是使上级机器人使用代理 (RUA) 能够及时干预的关键挑战，因为现有的监测器依赖于单调累积或随时间变化的保形带，这些保形带在未见过的任务中… | TRI | Guiyi Wu |
| 15 | [ChemLean: Machine-Checked Formalisation and Relation Analysi…](http://arxiv.org/abs/2612.24774v1) | 化学理论的表述往往包含隐含的前提和关系。我们推出了ChemLean，这是一个分布式平台，其中由人类指导的AI代理在Lean 4中将化学理论形式化，并在已接受的形式化之间构建经机器检查的关系。因此，该快… | CAS、TRI | Junyi Gong |
| 16 | [How Communication Resource Disparities Hinder Cooperation an…](http://arxiv.org/abs/2612.24761v1) | 多智能体系统越来越多地采用大型语言模型（LLM）作为自主智能体的决策机制，这些智能体通过相互通信来协同完成任务。这引出了一个问题，即此类智能体是否能够在现实世界环境中轻松建立合作关系。这种整合为未来的… | TRI | Keita Nishimoto |
| 17 | [T$^2$-Cache: Selective Procedural Memory Intervention for Se…](http://arxiv.org/abs/2612.24730v1) | 检索相关的程序性记忆并不能保证将其添加进来就能帮助搜索代理。对于错误的问题，在其他地方行之有效的策略可能会误导智能体，并降低准确性。这些结果表明，决定何时使用检索到的程序与找到该程序同等重要。 | TRI | Yuming Zhuang |
| 18 | [Breaking the Orchestration Monoculture: Training Generalizab…](http://arxiv.org/abs/2612.24687v1) | 强化学习（RL）已成为训练基于大语言模型（LLM）的智能体执行工具使用任务的主导范式，但大多数现有工作在整个强化学习过程中都采用单一的固定编排（如ReAct）进行训练。编排并不是中性的包装：它们在问题… | MIT | Zijing Zhang |
| 19 | [When Theory of Mind Becomes Bargaining Power: Behavioral Pro…](http://arxiv.org/abs/2612.24649v1) | 随着LLM成为谈判代理，模型选择可以决定谁获益、谁让步。我们探讨的是，这些讨价还价的不对称性是否可以通过类似心智理论的功能性行为来预测：不是指模型是否能够描述信念，而是指其行为是否与针对隐藏目标和可能… | TRI | Peter van den Bempt |
| 20 | [SEA: Stateful Execution Environment for Conversational Big D…](http://arxiv.org/abs/2612.24641v1) | 大型语言模型（LLM）代理正越来越多地应用于数据分析，但现有系统通常将每个用户请求独立处理，导致效率低下和多轮交互的碎片化。我们认为，有效的代理必须在编码了领域固有结构的环境中运行。数据： https… | CAS | Rohit Kumar |

### 论文详情

<details>
<summary><b>1. ReSight: Agentic Tracking for Referring Video Object Segmentation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ardalan Aryashad、Parsa Razmara、Tina Khezresmaeilzadeh、Sajjad Ghiasvand、Seyedarmin Azizi |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、Mila |
| **发布时间** | 2026-12-15T18:59:39Z |
| **关键词** | `Agentic` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.25148v1](http://arxiv.org/abs/2612.25148v1) |

**📝 摘要概括：**

> 参照式视频对象分割旨在对整个视频中由句子描述的对象进行分割和跟踪。跟踪器必须在目标运动、消失以及与类似物体发生交互的过程中保持目标的身份，因为错误的关联可能会持续存在于多个帧中。这一结果凸显了在整个视频中重新审视目标身份并根据新的视觉证据采取行动的价值。

</details>

<details>
<summary><b>2. PokeBot: Physics-Ready Digital Twins from a Phone and a Poke</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yuze Cai、Zehao Wen、Justin Ely、Tuhin Basu、Yash Jangir 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NTU、TRI |
| **发布时间** | 2026-12-15T18:59:02Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.25144v1](http://arxiv.org/abs/2612.25144v1) |

**📝 摘要概括：**

> 用于实景到模拟（real2sim）的视觉重建工具可以恢复物体的形状，但仅凭外观并不能唯一地确定摩擦力或质量分布等相互作用物理属性。我们推出了PokeBot，这是一个廉价且易于使用的框架，它将带有力读数的人工推动和单手机捕捉转化为富含交互物理特性的模拟器资产，这些资产对于real2sim2real操作非常有用。我们还展示了……的sim2real迁移。

</details>

<details>
<summary><b>3. CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines with Minimally Important Difference Context</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xuan Zhong Feng、Keying Lyu、Anas H. Alzahrani |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-15T18:44:49Z |
| **关键词** | `Agentic` · `Reasoning` · `Retrieval` · `Benchmark` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.25099v1](http://arxiv.org/abs/2612.25099v1) |

**📝 摘要概括：**

> 临床实践指南需要反复进行证据检索、筛选、评估、综合、建议制定和文件编制。大型语言模型可能会减轻起草负担，但不受约束的生成并不适合指南的制定，因为黑盒输出可能会出现幻觉，模糊证据与建议之间的联系，并使生成文本背后的推理难以核实。这些结果……

</details>

<details>
<summary><b>4. AnchorOpt: Structured Runtime Optimization in Agent Harnesses</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wei Sun、Tenzin Gyaltsen、Ruofeng Liu、Linh Tran |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-15T18:36:47Z |
| **关键词** | `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.25069v1](http://arxiv.org/abs/2612.25069v1) |

**📝 摘要概括：**

> Agent 约束机制负责管理与语言模型相关的重大运行时决策，包括工具调用、持久状态修改和错误恢复。共同优化这些决策具有挑战性：干预措施的布置决定了可以观察和执行的内容，信号和策略必须共同设计，局部修改通过下游轨迹相互作用。最后，我们评估了优化和部署成本，……

</details>

<details>
<summary><b>5. Measuring AI Abilities to Conceal and Detect Off Task Actions</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Neev Parikh、Bruce W. Lee、Thomas Broadley、Kei Nishimura-Gasparian、Reilly Haskins 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS |
| **发布时间** | 2026-12-15T18:34:35Z |
| **关键词** | `Reasoning` |
| **原文链接** | [http://arxiv.org/abs/2612.25063v1](http://arxiv.org/abs/2612.25063v1) |

**📝 摘要概括：**

> 在本文中，我们对 13 个模型作为智能体和 27 个模型作为监视器进行了评估，涵盖了来自 SHUSHCAST 和 LinuxArena 的 491 对主任务和副任务，以跟踪 2024 年 8 月至 2026 年 7 月的进展情况。智能体接收一个主任务和一个副任务，而监视器只被告知主任务，并被要求检测偏离任务的行为。鉴于这些结果以及实验真实性、能力激发和统计建模方面的其他一些局限性，我们建议……

</details>

<details>
<summary><b>6. Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Andrew Ryan |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-15T18:20:59Z |
| **关键词** | `RAG` · `Retrieval` · `Benchmark` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.25039v1](http://arxiv.org/abs/2612.25039v1) |

**📝 摘要概括：**

> 位于另一个代理框架内的记忆插件并不拥有记录：主机负责重播、重试、合并和重启记录。这样的插件如何证明它不会丢失任何消息，也不会存储任何静默副本？此类得分需要谨慎对待：文本匹配器在所提供的上下文中未找到一个 PersonaMem-v2 类别的 509 个开发黄金转录，而在摄取的 3.2 万条历史记录中，只有一条是逐字逐句的。

</details>

<details>
<summary><b>7. Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shovan Roy、Lopamudra Praharaj、Maanak Gupta |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT、TRI |
| **发布时间** | 2026-12-15T18:20:46Z |
| **关键词** | `Multi-Agent` · `LLM Agent` · `Agentic` · `RAG` · `Retrieval` |
| **原文链接** | [http://arxiv.org/abs/2612.25038v1](http://arxiv.org/abs/2612.25038v1) |

**📝 摘要概括：**

> 零信任架构 (ZTA) 要求持续验证用户、设备和活动会话，以强制实施最低权限访问。然而，大多数现有的访问控制方法仅在初始授权时评估信任，导致活动会话容易受到身份验证后的网络攻击，例如设备状态漂移、凭证克隆、内部人员命令注入和传感器遥测数据伪造。在602个评估样本中，Agen…

</details>

<details>
<summary><b>8. BoRSI: Brain-Oriented Recursive Self-Improvement for Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yanjing Yang、Lyuye Zhang、Shi Yan、Wenbo Guo、Bohan Liu 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT、TRI |
| **发布时间** | 2026-12-15T17:38:39Z |
| **关键词** | `Benchmark` · `Chain-of-Thought` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.24958v1](http://arxiv.org/abs/2612.24958v1) |

**📝 摘要概括：**

> 自我改进使通用型智能体能够积累能力并适应新任务。然而，针对特定任务的学习可能会过度拟合反馈并干扰先验知识，从而限制记忆的泛化能力。结果表明，通过这种受大脑启发的智能体记忆组织方式，可以实现经验的复用。

</details>

<details>
<summary><b>9. Generic Identification of Finite Luce Mixtures from Menu Variation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Elchin Suleymanov |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NUS、TRI |
| **发布时间** | 2026-12-15T17:37:00Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.24954v1](http://arxiv.org/abs/2612.24954v1) |

**📝 摘要概括：**

> 本文研究了如何从聚合选择数据中识别Luce规则的有限混合。我考虑由有限多个类型组成的行为主体群体，这些类型的效用和权重未知。该证明是构造性的，并提供了一种从数据中恢复效用和权重的程序。

</details>

<details>
<summary><b>10. When Vision Needs a Second Look: Tool-Augmented Iterative Perception for Earth Observation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Atul Dev、Shivank Garg、Gaurav Kumar Nayak |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-15T17:20:41Z |
| **关键词** | `Agentic` · `Reasoning` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.24920v1](http://arxiv.org/abs/2612.24920v1) |

**📝 摘要概括：**

> 地球观测（EO）使用卫星和航空影像来监测地球表面，为基础设施、农业和气候变化等领域的关键应用提供支持。随着政府和行业扩大EO管道的规模，可靠的自动化已变得至关重要。GeoScout-Agent 一贯能够解决中间故障，提升对地理空间的理解，并且在所评估的任务中，与基线方法相比实现了 17.3% 的相对提升……

</details>

<details>
<summary><b>11. AMS-LayoutBench: Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents for Analog and Mixed-Signal Circuit Layout</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tianrun Gou、Qingyao Yang、Vincent Xu、Charles Chen、Kevin Li 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-15T17:19:13Z |
| **关键词** | `LLM Agent` · `Benchmark` · `Evaluation` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.24915v1](http://arxiv.org/abs/2612.24915v1) |

**📝 摘要概括：**

> 如果另一个连接仍处于打开状态，则二进制验证不会对修复断开的连接给予认可。名义模拟可能会漏掉设备不匹配情况下的故障。即使每个电路尝试三次，在不匹配的情况下，每个智能体解决的电路也至少少了三分之一。

</details>

<details>
<summary><b>12. Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Chen Jin、Kexin Xu、Hossein A. Rahmani、Mozhgan Saeidi、Colleen McGregor 等（共 26 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-15T16:54:03Z |
| **关键词** | `AI Agent` · `Benchmark` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.24873v1](http://arxiv.org/abs/2612.24873v1) |

**📝 摘要概括：**

> 科学研究是一项积累性的工作，每次研究都会产生方法论知识，这些知识应该为下一次研究提供指导。然而，目前的人工智能科学代理大多是从零开始进行每次研究，并且从自身经验中可靠积累能力的能力有限。借助可读、可检查的记忆，DiME 智能体可以在生物医学和其他科学领域积累方法论，而这些领域的确认往往来得较晚。

</details>

<details>
<summary><b>13. Forgetting Is Affordable When Information Is Recoverable: Unbounded-Context Hybrid LLMs with $O(1)$ GPU Memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yingming Mao、Siyuan Feng |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、TRI |
| **发布时间** | 2026-12-15T16:35:52Z |
| **关键词** | `Reinforcement Learning` · `RAG` · `Benchmark` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.24831v1](http://arxiv.org/abs/2612.24831v1) |

**📝 摘要概括：**

> 传统的键值（KV）缓存会随着上下文长度$T$而在线性地占用GPU内存。我们推出了SpillKV，这是一种四层内存架构，适用于混合循环-注意力LLM，其建立在一个原则之上：当信息可恢复时，遗忘是可以承受的。1/9适用于16x YaRN，并在1–10,000个事实之间自适应地将9B 1M查找从0%转移到100%；以及(iii)选择性内存增强了长视野代理，使35B-A3B LongMem……增加了一倍多。

</details>

<details>
<summary><b>14. Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Guiyi Wu、Zhuzi Cheng、Siyuan Xu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-15T16:32:40Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.24820v1](http://arxiv.org/abs/2612.24820v1) |

**📝 摘要概括：**

> 对于冻结的视觉-语言-动作 (VLA) 策略，早期故障检测仍然是使上级机器人使用代理 (RUA) 能够及时干预的关键挑战，因为现有的监测器依赖于单调累积或随时间变化的保形带，这些保形带在未见过的任务中会发生漂移或变得不稳定。相比之下，顺序变点检测会在出现短暂的虚假警报后重置，同时自然地累积持续性异常。实验……

</details>

<details>
<summary><b>15. ChemLean: Machine-Checked Formalisation and Relation Analysis of Chemical Theories in Lean 4</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Junyi Gong、Zijie Qiu、Shuquan Ye、Ben Fei、Zhihui Wang 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-15T16:12:14Z |
| **关键词** | `AI Agent` · `RAG` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.24774v1](http://arxiv.org/abs/2612.24774v1) |

**📝 摘要概括：**

> 化学理论的表述往往包含隐含的前提和关系。我们推出了ChemLean，这是一个分布式平台，其中由人类指导的AI代理在Lean 4中将化学理论形式化，并在已接受的形式化之间构建经机器检查的关系。因此，该快照支持对工作流程进行可行性分析和失败分析，而不是对全面的化学语料库进行独立认证。

</details>

<details>
<summary><b>16. How Communication Resource Disparities Hinder Cooperation and Coordination among Autonomous LLM Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Keita Nishimoto |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-15T16:05:29Z |
| **关键词** | `Multi-Agent` · `LLM Agent` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.24761v1](http://arxiv.org/abs/2612.24761v1) |

**📝 摘要概括：**

> 多智能体系统越来越多地采用大型语言模型（LLM）作为自主智能体的决策机制，这些智能体通过相互通信来协同完成任务。这引出了一个问题，即此类智能体是否能够在现实世界环境中轻松建立合作关系。这种整合为未来的研究指明了新的方向。

</details>

<details>
<summary><b>17. T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yuming Zhuang、Chuyu Fang、Yiqi Tong、Yiming Zhu、Wei Guo 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-15T15:53:18Z |
| **关键词** | `Reinforcement Learning` · `RAG` · `Benchmark` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.24730v1](http://arxiv.org/abs/2612.24730v1) |

**📝 摘要概括：**

> 检索相关的程序性记忆并不能保证将其添加进来就能帮助搜索代理。对于错误的问题，在其他地方行之有效的策略可能会误导智能体，并降低准确性。这些结果表明，决定何时使用检索到的程序与找到该程序同等重要。

</details>

<details>
<summary><b>18. Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zijing Zhang、Xufang Luo、Zhiyuan He、Dongsheng Li、Yuqing Yang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-15T15:35:16Z |
| **关键词** | `LLM Agent` · `Reasoning` · `Reinforcement Learning` · `RAG` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.24687v1](http://arxiv.org/abs/2612.24687v1) |

**📝 摘要概括：**

> 强化学习（RL）已成为训练基于大语言模型（LLM）的智能体执行工具使用任务的主导范式，但大多数现有工作在整个强化学习过程中都采用单一的固定编排（如ReAct）进行训练。编排并不是中性的包装：它们在问题分解和工具使用方面编码了不同的归纳性偏好，从而产生互补的任务类型特定优势。它还在 ALFWorld 和 WebShop 上实现了稳步提升……

</details>

<details>
<summary><b>19. When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Peter van den Bempt、Dennis Chong Yi Wu、Harmen de Weerd、Yftah Ziser |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-15T15:17:55Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.24649v1](http://arxiv.org/abs/2612.24649v1) |

**📝 摘要概括：**

> 随着LLM成为谈判代理，模型选择可以决定谁获益、谁让步。我们探讨的是，这些讨价还价的不对称性是否可以通过类似心智理论的功能性行为来预测：不是指模型是否能够描述信念，而是指其行为是否与针对隐藏目标和可能反应的递归性对手建模相一致。我们的代码已公开，网址为： https://github.com/petervdbempt/Theory-of-Mind-in-LLMs

</details>

<details>
<summary><b>20. SEA: Stateful Execution Environment for Conversational Big Data Analytics</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Rohit Kumar、Ajay Anil Kumar |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-15T15:11:50Z |
| **关键词** | `LLM Agent` · `Planning` · `RAG` · `Benchmark` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.24641v1](http://arxiv.org/abs/2612.24641v1) |

**📝 摘要概括：**

> 大型语言模型（LLM）代理正越来越多地应用于数据分析，但现有系统通常将每个用户请求独立处理，导致效率低下和多轮交互的碎片化。我们认为，有效的代理必须在编码了领域固有结构的环境中运行。数据： https://huggingface.co/datasets/ajay-anil-kumar/Globo-Mart

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-11-03 | 0 篇 | [2026-11-03.md](daily/2026-11-03.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-16 09:44 UTC*
