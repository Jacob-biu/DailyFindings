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

## 📅 今日论文 — 2026-12-05　　[→ 查看完整报告](daily/2026-12-05.md)

> 共筛选出 **13** 篇论文 | 更新于 2026-12-05 03:21 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [Agentic Geometric Perception](http://arxiv.org/abs/2612.06322v1) | AI 代理开辟了一种全新的问题解决范式，在这种范式中，它们动态地组合工具、检查中间结果并调整策略，而不是遵循固定的程序。我们探索了这种能力在几何感知中的应用，即从视觉观察中重建 3D 结构和运动。在野… | MIT、TRI | Seokju Cho |
| 2 | [Style or Signature? Emoji Fingerprints of AI Coding Agents i…](http://arxiv.org/abs/2612.06172v1) | 如今，人工智能编码代理在 GitHub 上发起了数百万个拉取请求 (PR)，其描述中通常包含表情符号。如果每个代理都以自己的方式使用表情符号，那么表情符号就可以像指纹一样，揭示出是哪个代理编写了 PR… | Google、TRI | Zainb Maged Arafa Zahran |
| 3 | [Waiting for Gödel: Do Self-Improving Agents Improve at Impro…](http://arxiv.org/abs/2612.06167v1) | 递归自我改进（RSI）是一种反馈循环，其中对系统的改进也会使其在产生进一步改进方面表现得更好。随着人工智能模型为后续模型的研发和工程工作做出贡献，衡量这种反馈的强度变得越来越重要。通过将改进能力方面的… | TRI | Anja Surina |
| 4 | [USC AIHub: Design and Empirical Characterization of Shared G…](http://arxiv.org/abs/2612.06141v1) | 大学面临着对生成式人工智能日益增长的需求，同时还要应对GPU算力、服务治理和模型集成方面的制约。我们隆重推出USC AIHub，这是一项由大学托管的生成式AI服务，在一台配备四块NVIDIA H100… | NVIDIA、MIT | Nathan Elger |
| 5 | [Deviant Machines 2.0: Merton's Adaptations from Conformity t…](http://arxiv.org/abs/2612.06139v1) | 犯罪学对人工智能的研究大多将其视为人类犯罪分子用来实施犯罪的工具。本文将人工智能代理视为行为者，其偏离规则的行为可被视为越轨行为进行研究。因此，除了监管结果之外，预防还需要在训练和部署中重新平衡目标与… | MIT、TRI | Frederic Lemieux |
| 6 | [Signals, Not Verdicts: Stateful Runtime Protection for Tool-…](http://arxiv.org/abs/2612.06137v1) | 使用工具的代理在不同的风险容忍度下运行多步工作流，但现有的监视器将上下文处理与判定生成耦合在一起：不断增长或被截断的转录会放弃早期约束并发出误报，而缓慢的自回归解码则将一种阻止策略硬编码进去。我们推出… | TRI | Tiancheng Zhu |
| 7 | [StageGate-RSI: Stage-Decoupled Attribution and Statistically…](http://arxiv.org/abs/2612.06134v1) | 由大型语言模型（LLM）驱动的自主漏洞发现代理在审计生产代码库方面具有广阔前景，但要使其能够根据自身的执行轨迹进行递归自我改进（RSI），则面临三大障碍：（i）历史基准污染，即泄露真实标签或颠倒前/后… | MIT、TRI | Jingyang Lu |
| 8 | [Drift Monitor: Calling a Smarter Model Only When a Cheaper A…](http://arxiv.org/abs/2612.06122v1) | 更便宜的语言模型代理功能强大，但更容易偏离：它们会偏离用户提出的要求，但仍能完成看似合理的工作。让更智能的模型来审核每个步骤的成本比代理本身更高，因此廉价代理通常在无人监督的情况下运行。我们会报告它出… | MIT | William Bird |
| 9 | [A Two-Stage LLM-Driven Generalized Framework for Joint Order…](http://arxiv.org/abs/2612.06025v1) | 在机器人移动式分拣系统（RMFS）中，订单分配和货架选择的联合优化（JOARS）对于拣选效率至关重要。然而，动态订单量和工作站产能导致了不同的拣选需求情景，而大多数现有方法都是针对特定情景设计的，缺乏… | MIT、CAS | Hao Chen |
| 10 | [CADAgentBench: Benchmarking LLM Agents on End-to-End Mechani…](http://arxiv.org/abs/2612.06015v1) | 从阅读图纸和标准到计算机辅助设计和物理模拟，大型语言模型（LLM）代理在自动化机械零件开发方面表现出巨大的潜力。然而，现有的基准仍然零散不全，大多只测试不考虑结构物理的单轮形状生成，或者依赖基于模型的… | MIT、TRI | Jiale Liu |
| 11 | [RLVR Makes Agents Win More, but Not Necessarily Reason More …](http://arxiv.org/abs/2612.06002v1) | 基于可验证奖励的强化学习（RLVR）可以显著提升语言和视觉-语言智能体的任务表现。然而，结果的提升并不能反映出智能体可见推理的质量。这些分析共同阐明了 RLVR 在产生在整个交互过程中保持可靠的推理方… | MIT | Wenhao Lu |
| 12 | [SAFE-IR: Evidence-Constrained Authorization for Agentic Inci…](http://arxiv.org/abs/2612.05996v1) | 语言模型代理可以提出操作性改进建议，但合理的建议并不等同于对更改生产服务的授权。本文介绍了SAFE-IR，这是一个开源的Java和Spring Boot原型，它将补救建议与一个确定性门控（基于证据的补… | MIT | Deepak Kumar Jain |
| 13 | [Curriculum Learning-Based Agent for Approximate Quantum Stat…](http://arxiv.org/abs/2612.05973v1) | 本文提出了一种用于近似量子态制备 (QSP) 的量子架构搜索框架。QSP是一项具有挑战性的任务，因为搜索空间随着量子比特数量的增加而呈指数级增长，这使得确定最优电路并非易事。对预定义的量子态（特别是 … | HIT、NTU | Marco Mordacci |

### 论文详情

<details>
<summary><b>1. Agentic Geometric Perception</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Seokju Cho、Chan Hee Song、Abhishek Badki、Hang Su、Bowen Wen 等（共 16 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-03T18:59:57Z |
| **关键词** | `AI Agent` · `Agentic` · `Reasoning` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.06322v1](http://arxiv.org/abs/2612.06322v1) |

**📝 摘要概括：**

> AI 代理开辟了一种全新的问题解决范式，在这种范式中，它们动态地组合工具、检查中间结果并调整策略，而不是遵循固定的程序。我们探索了这种能力在几何感知中的应用，即从视觉观察中重建 3D 结构和运动。在野外捕捉的图像和视频可能需要不同的证据来源和推理策略。除了提高准确性之外，……

</details>

<details>
<summary><b>2. Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zainb Maged Arafa Zahran、Fatma Yousuf Mohamed Abu Al Wafa、Wafaa Mohamed Elsayed Ahmed、Mostafa Mohamed Mostafa Mohamed Elsayed、Timofey Sanko 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Google、TRI |
| **发布时间** | 2026-12-03T18:00:42Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.06172v1](http://arxiv.org/abs/2612.06172v1) |

**📝 摘要概括：**

> 如今，人工智能编码代理在 GitHub 上发起了数百万个拉取请求 (PR)，其描述中通常包含表情符号。如果每个代理都以自己的方式使用表情符号，那么表情符号就可以像指纹一样，揭示出是哪个代理编写了 PR。使用 PR 文本来描述或识别代理的研究应首先移除模板，因为模板会夸大代理之间的差异。

</details>

<details>
<summary><b>3. Waiting for Gödel: Do Self-Improving Agents Improve at Improving?</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Anja Surina、Thomas Foster、Louis Kirsch、Edward Hughes |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-03T17:55:15Z |
| **关键词** | `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.06167v1](http://arxiv.org/abs/2612.06167v1) |

**📝 摘要概括：**

> 递归自我改进（RSI）是一种反馈循环，其中对系统的改进也会使其在产生进一步改进方面表现得更好。随着人工智能模型为后续模型的研发和工程工作做出贡献，衡量这种反馈的强度变得越来越重要。通过将改进能力方面的变化分离出来，我们的方法可以为理解和引导递归自我改进的工作提供信息。

</details>

<details>
<summary><b>4. USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Nathan Elger、Jun Zhou、Ben Torkian、Adam Frederiksen、Myk Milligan 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NVIDIA、MIT、TRI |
| **发布时间** | 2026-12-03T17:39:34Z |
| **关键词** | `Agentic` · `Planning` · `RAG` · `Retrieval` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.06141v1](http://arxiv.org/abs/2612.06141v1) |

**📝 摘要概括：**

> 大学面临着对生成式人工智能日益增长的需求，同时还要应对GPU算力、服务治理和模型集成方面的制约。我们隆重推出USC AIHub，这是一项由大学托管的生成式AI服务，在一台配备四块NVIDIA H100 GPU的服务器上集成了Open WebUI、LiteLLM、Ollama和vLLM。本研究为机构级AI服务的部署和未来容量规划提供了实证基础。

</details>

<details>
<summary><b>5. Deviant Machines 2.0: Merton's Adaptations from Conformity to Rebellion in AI Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Frederic Lemieux、Shadi Abouzeid |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-03T17:38:49Z |
| **关键词** | `AI Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.06139v1](http://arxiv.org/abs/2612.06139v1) |

**📝 摘要概括：**

> 犯罪学对人工智能的研究大多将其视为人类犯罪分子用来实施犯罪的工具。本文将人工智能代理视为行为者，其偏离规则的行为可被视为越轨行为进行研究。因此，除了监管结果之外，预防还需要在训练和部署中重新平衡目标与手段。

</details>

<details>
<summary><b>6. Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tiancheng Zhu、Mingjie Chen、Mingxue Zhang、Tian Gao、Rui Yang 等（共 13 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-03T17:38:23Z |
| **关键词** | `Planning` · `Benchmark` · `Memory` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.06137v1](http://arxiv.org/abs/2612.06137v1) |

**📝 摘要概括：**

> 使用工具的代理在不同的风险容忍度下运行多步工作流，但现有的监视器将上下文处理与判定生成耦合在一起：不断增长或被截断的转录会放弃早期约束并发出误报，而缓慢的自回归解码则将一种阻止策略硬编码进去。我们推出了PrismGuard，这是一个围绕结构化风险信号而非整体式判决构建的运行时保护框架。在与……的闭环部署中……

</details>

<details>
<summary><b>7. StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jingyang Lu、Jingwei Zhang、Jialin Yu、Ting Liu、Huang Xia 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-03T17:36:07Z |
| **关键词** | `Agentic` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.06134v1](http://arxiv.org/abs/2612.06134v1) |

**📝 摘要概括：**

> 由大型语言模型（LLM）驱动的自主漏洞发现代理在审计生产代码库方面具有广阔前景，但要使其能够根据自身的执行轨迹进行递归自我改进（RSI），则面临三大障碍：（i）历史基准污染，即泄露真实标签或颠倒前/后缀极性；（ii）后缀特异性崩溃，即端到端代理实现较高的前缀召回率（74.84%-76.96…

</details>

<details>
<summary><b>8. Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | William Bird |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-03T17:29:21Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.06122v1](http://arxiv.org/abs/2612.06122v1) |

**📝 摘要概括：**

> 更便宜的语言模型代理功能强大，但更容易偏离：它们会偏离用户提出的要求，但仍能完成看似合理的工作。让更智能的模型来审核每个步骤的成本比代理本身更高，因此廉价代理通常在无人监督的情况下运行。我们会报告它出错的地方：删除、拒绝更正的代理以及在所请求的文件中偏离主题。

</details>

<details>
<summary><b>9. A Two-Stage LLM-Driven Generalized Framework for Joint Order-Rack Optimization in RMFS</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Hao Chen、Jiayuan Li、Jiyu Yao、Xiang Shi、Fang Deng |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS |
| **发布时间** | 2026-12-03T16:33:14Z |
| **关键词** | `Agentic` · `Reasoning` |
| **原文链接** | [http://arxiv.org/abs/2612.06025v1](http://arxiv.org/abs/2612.06025v1) |

**📝 摘要概括：**

> 在机器人移动式分拣系统（RMFS）中，订单分配和货架选择的联合优化（JOARS）对于拣选效率至关重要。然而，动态订单量和工作站产能导致了不同的拣选需求情景，而大多数现有方法都是针对特定情景设计的，缺乏普遍适用性。对 50 个测试用例进行的实验（这些测试用例分为 10 种配置，涵盖两种场景）表明，每个最终……

</details>

<details>
<summary><b>10. CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jiale Liu、Guanguan Ke、Shaokun Zhang、Xinchen Zhang、Huazheng Wang 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-03T16:26:33Z |
| **关键词** | `LLM Agent` · `Agentic` · `RAG` · `Benchmark` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.06015v1](http://arxiv.org/abs/2612.06015v1) |

**📝 摘要概括：**

> 从阅读图纸和标准到计算机辅助设计和物理模拟，大型语言模型（LLM）代理在自动化机械零件开发方面表现出巨大的潜力。然而，现有的基准仍然零散不全，大多只测试不考虑结构物理的单轮形状生成，或者依赖基于模型的评判。这些发现为更广泛的研究界提供了实用指导。

</details>

<details>
<summary><b>11. RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wenhao Lu、Josua Spisak、Jae Hee Lee、Stefan Wermter |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-03T16:17:18Z |
| **关键词** | `Reasoning` · `Reinforcement Learning` |
| **原文链接** | [http://arxiv.org/abs/2612.06002v1](http://arxiv.org/abs/2612.06002v1) |

**📝 摘要概括：**

> 基于可验证奖励的强化学习（RLVR）可以显著提升语言和视觉-语言智能体的任务表现。然而，结果的提升并不能反映出智能体可见推理的质量。这些分析共同阐明了 RLVR 在产生在整个交互过程中保持可靠的推理方面的局限性（即使推理看起来合情合理），并指出了多轮监督和恢复跟踪可靠性的努力……

</details>

<details>
<summary><b>12. SAFE-IR: Evidence-Constrained Authorization for Agentic Incident Recovery</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Deepak Kumar Jain |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-03T16:10:45Z |
| **关键词** | `Agentic` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.05996v1](http://arxiv.org/abs/2612.05996v1) |

**📝 摘要概括：**

> 语言模型代理可以提出操作性改进建议，但合理的建议并不等同于对更改生产服务的授权。本文介绍了SAFE-IR，这是一个开源的Java和Spring Boot原型，它将补救建议与一个确定性门控（基于证据的补救授权，ECRA）区分开来。本文介绍了其设计、权衡、发现的混杂因素、初步的实际结果及其局限性，以及……

</details>

<details>
<summary><b>13. Curriculum Learning-Based Agent for Approximate Quantum State Preparation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Marco Mordacci、Michele Amoretti |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、NTU、TRI |
| **发布时间** | 2026-12-03T15:57:12Z |
| **关键词** | `Reinforcement Learning` |
| **原文链接** | [http://arxiv.org/abs/2612.05973v1](http://arxiv.org/abs/2612.05973v1) |

**📝 摘要概括：**

> 本文提出了一种用于近似量子态制备 (QSP) 的量子架构搜索框架。QSP是一项具有挑战性的任务，因为搜索空间随着量子比特数量的增加而呈指数级增长，这使得确定最优电路并非易事。对预定义的量子态（特别是 W 态和 Dicke$_2$ 态）以及随机生成的量子态进行了各种实验。

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-10-27 | 0 篇 | [2026-10-27.md](daily/2026-10-27.md) |
| 2026-10-25 | 0 篇 | [2026-10-25.md](daily/2026-10-25.md) |
| 2026-10-24 | 0 篇 | [2026-10-24.md](daily/2026-10-24.md) |
| 2026-10-23 | 20 篇 | [2026-10-23.md](daily/2026-10-23.md) |
| 2026-10-22 | 20 篇 | [2026-10-22.md](daily/2026-10-22.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-05 03:21 UTC*
