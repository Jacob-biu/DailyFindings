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

## 📅 今日论文 — 2026-12-23　　[→ 查看完整报告](daily/2026-12-23.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-23 01:59 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [LLM Agents Can Beat Commercial EDA Tool from Scratch](http://arxiv.org/abs/2612.35488v1) | 在电子设计自动化 (EDA) 中，物理设计在很大程度上决定了芯片的功耗、性能和面积 (PPA)。虽然一些 AI-for-EDA 方法可以调整流程参数，但我们想知道，大型语言模型 (LLM) 代理是否能… | CAS、TRI | Ming Chen |
| 2 | [DexWLA: Scaling Embodied Foundation Models for Agentic Dexte…](http://arxiv.org/abs/2612.35449v1) | 智能体机器人将视觉-语言模型（VLM）的能力从数字领域扩展到物理世界。然而，直接依赖 VLM 进行物理执行通常会产生高昂的计算开销，并导致开环控制，这在灵巧操作中尤为棘手。在存在外部干扰的拼图游戏中，… | HIT、CAS | Sharpa |
| 3 | [BeyondDRC: Stress-Testing LLM Agents Against Human Experts i…](http://arxiv.org/abs/2612.35410v1) | 通过涵盖 DRC、LVS、寄生参数提取和后布局 SPICE 仿真的基本验证，是 LLM 生成的模拟 IC 布局的标准成功标准。然而，“已验证”的代理布局在布局相关影响和可靠性影响下仍可能失败或严重退化… | MIT、TRI | Xintian Li |
| 4 | [Agentic AI in System Identification: An Extensive Benchmark …](http://arxiv.org/abs/2612.35346v1) | 从文献综述到实验和数据分析，基于大型语言模型的代理正被越来越多地用于自动化科学工作流程。在系统辨识领域，最近开发的自主系统辨识代理（ASIA）在自动化动态模型的设计和训练方面表现出了广阔的前景。由此产… | HIT | Matteo Rufolo |
| 5 | [From AI/machine learning to governed action: a datadriven mi…](http://arxiv.org/abs/2612.35342v1) | 数字孪生 (DT) 越来越多地与人工智能/机器学习 (AI/ML) 相结合。使用这些智能 DT 来追求的一个核心目标是，在社会、工业和环境应用中实现预测、适应和决策。本文为在社会技术生态系统间实现群体… | HIT、TRI | Eric Guiffo Kaigom |
| 6 | [Autonomous Agentic Learning of Manipulation Skills from a Si…](http://arxiv.org/abs/2612.35284v1) | 代理操纵策略 (AMP) 近期取得了出色的成果。在这种策略中，前沿模型始终处于控制回路中，并通过代码和工具来指挥机器人。借助持久记忆，这些模型能够从经验中学习，而无需更新权重。我们将此类智能体应用于一… | MIT、TRI | Jing Liu |
| 7 | [Evaluating Direct and Latent Fallback Predictors in Budget-C…](http://arxiv.org/abs/2612.35256v1) | 模拟问答（QA）测试一种方法预测未来状态、对象交互和反事实结果的准确性。专用工具计算精确的目标动态。预测器的排名会随着架构、解码器、采集策略以及评估是否同等重视调用或环境而发生变化。 | HIT、CAS | Yuxin Zi |
| 8 | [From Imagining Questions to Imagining Tools: Building Execut…](http://arxiv.org/abs/2612.35255v1) | 模拟问答（QA）测试的是，智能体可以从部分观察中预测模拟结果的哪些属性。如果智能体在看到问题之前只能获得少数工具，它应该准备哪些计算？因此，仅凭最终的问答准确性并不能揭示出智能体是否构建并使用了预测规… | CAS、TRI | Ashraf Abdul-Muumin |
| 9 | [NetPilot: A Tool-Augmented LLM Agent for Gate-Level Netlist …](http://arxiv.org/abs/2612.35246v1) | 大型语言模型 (LLM) 已展示出通过自然语言交互和工具辅助推理来自动化复杂工程任务的巨大潜力。然而，由于门级网表的结构复杂性、对精确电路操作的需要以及多步指令之间的依赖关系，将基于 LLM 的代理应… | CAS | Yonghao Wang |
| 10 | [Keep Moving, Robot](http://arxiv.org/abs/2612.35234v1) | 视觉-语言模型（VLM）已成为原生的机器人使用代理（RUA）。在给定摄像头视图、机器人状态和语言指令的情况下，RUA 可以在每次推理时直接生成一个端执行器 (EEF) 命令。项目页面网址为 https… | CAS | Shihua Zhang |
| 11 | [Testing the Test Oracles of Enterprise Agents: An Execution-…](http://arxiv.org/abs/2612.35219v1) | EnterpriseOps-Gym 中的 SQL 检查是否能捕捉到企业用户要求客服代表执行的操作，以及这些检查中的错误如何影响报告的分数？我们通过机械筛选、人工执行和对记录的跟踪的审核，对所有 649… | TRI | Jhih-ci Chao |
| 12 | [Embodied Agents of Chaos: Characterizing Interaction Vulnera…](http://arxiv.org/abs/2612.35217v1) | 多模态基础模型实现了开放式人机交互，但它们对对话、感知和环境线索的敏感性可能会暴露交互漏洞，从而带来实际后果。我们通过情境化红队演练来研究这些漏洞。情境化红队演练是一种审计方法，由人类攻击者在实时任务… | TRI | Tuğçe Nur Pekçetin |
| 13 | [The Winner's Curse in Recursive Self-Improvement](http://arxiv.org/abs/2612.35155v1) | 自我改进型代码代理在对$m$个任务进行评估的$K$个编辑中进行选择。将观察到的最大增益作为编辑的证据，可能会高估其价值。与单分割留出法直接比较，交叉拟合在 $K = 8$ 时将确认MSE降低了28--… | MIT | Erfan Darzi |
| 14 | [Hydra: Scaling Multi-Agent Reinforcement Learning for Resear…](http://arxiv.org/abs/2612.35149v1) | 开放式研究是推理代理的下一个前沿领域。在实时网络上，智能体必须应对模糊性，权衡相互矛盾的证据，并在严格的成本和延迟限制下进行深入调查。将强化学习 (RL) 扩展应用于研究还揭示了标准文本推理方法所忽视… | TRI | Arnav Gudibande |
| 15 | [When Agent Records Cannot Identify an Origin: Observational …](http://arxiv.org/abs/2612.35142v1) | 基于大型语言模型的自主多智能体系统会委派任务、衍生下级智能体、交换中间断言并传播受损状态。事件发生后，幸存的记录可能不完整、相互依赖、虚假或在加密上完好无损，但未保留事件的因果起源。所有定量结果都是所… | TRI | Zeno Geradts |
| 16 | [A Cross-Embodiment Agent for Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.35138v1) | 我们研究单个智能体如何在模拟的双足人形机器人和轮式机器人上协调运动和操作。根据机载观测结果，GPT-6.3 Astra 会发出直接指令或编写对传感器反馈做出响应的程序。我们将成功的运送与失败的抓取进行… | TRI | Jun Xue |
| 17 | [BranchMem: A Shared Page Pool for Efficient Reads in Branchi…](http://arxiv.org/abs/2612.35121v1) | LLM代理正越来越多地通过分叉数据库状态来探索替代操作，而解耦数据库通过在存储中跨分支共享未更改的页面，使此类分叉的成本变得很低。然而，读取分支的成本仍然很高。它在约4$μ$s内提供一次命中，而不是在… | Huawei、HIT | Arsalan Khan |
| 18 | [Senior SWE-bench: Evaluating Coding Agents as Senior Softwar…](http://arxiv.org/abs/2612.35119v1) | 编码代理应具备与高级工程师相当的表现：它们的任务是根据未充分明确的要求构建功能，根据用户报告的症状调查并修复缺陷，以及编写符合更广泛代码库标准的高质量代码。然而，主流基准将代理视为“初级”软件工程师进… | MIT | Henry R. Ehrenberg |
| 19 | [CLS-RSI: Complementary Learning Systems for Recursive Self-I…](http://arxiv.org/abs/2612.35114v1) | 递归自我改进（RSI）代理通过更新其模型权重，或者在模型冻结的情况下更新其框架的提示、技能和代码，从而从自身经验中学习。大多数控制层级方法会在每次提高基准均值时保留编辑，但从几次失败中学习到的编辑会作… | MIT | Ziyang Zhou |
| 20 | [A Unified Perspective on Cooperative Multi-Agent Reinforceme…](http://arxiv.org/abs/2612.35016v1) | 合作多智能体强化学习已经产生了各种各样的目标、价值分解和更新计划，用于协调分散的智能体。在本文中，我们展示了一个单一的策略投影方程如何统一了许多看似截然不同的方法。它还产生了一种简单的两阶段投影，该投… | TRI | Zhiyuan Li |

### 论文详情

<details>
<summary><b>1. LLM Agents Can Beat Commercial EDA Tool from Scratch</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ming Chen、Chengrui Gao、Rong-Xi Tan、Peng Xie、Ruo-Tong Chen 等（共 12 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-21T18:53:11Z |
| **关键词** | `LLM Agent` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.35488v1](http://arxiv.org/abs/2612.35488v1) |

**📝 摘要概括：**

> 在电子设计自动化 (EDA) 中，物理设计在很大程度上决定了芯片的功耗、性能和面积 (PPA)。虽然一些 AI-for-EDA 方法可以调整流程参数，但我们想知道，大型语言模型 (LLM) 代理是否能够在没有现有 EDA 引擎的情况下，从头开始设计和实现布局和布线算法。这些结果共同表明，LLM 代理正在缩小学术 EDA 和商业 EDA 之间的差距，并为……开辟了一条新途径。

</details>

<details>
<summary><b>2. DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Sharpa、:、Shuai Chen、Yiming Chen、Yiyang Chen 等（共 30 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、CAS、TRI |
| **发布时间** | 2026-12-21T18:44:21Z |
| **关键词** | `Agentic` · `Reasoning` · `RAG` · `Fine-tuning` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.35449v1](http://arxiv.org/abs/2612.35449v1) |

**📝 摘要概括：**

> 智能体机器人将视觉-语言模型（VLM）的能力从数字领域扩展到物理世界。然而，直接依赖 VLM 进行物理执行通常会产生高昂的计算开销，并导致开环控制，这在灵巧操作中尤为棘手。在存在外部干扰的拼图游戏中，它完成了 92.1% 的拼图，而“代码即策略”基线仅完成了 55.6%。

</details>

<details>
<summary><b>3. BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xintian Li、Zhishuai Zhang、Lu Jie |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-21T18:23:37Z |
| **关键词** | `LLM Agent` · `Benchmark` · `Evaluation` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.35410v1](http://arxiv.org/abs/2612.35410v1) |

**📝 摘要概括：**

> 通过涵盖 DRC、LVS、寄生参数提取和后布局 SPICE 仿真的基本验证，是 LLM 生成的模拟 IC 布局的标准成功标准。然而，“已验证”的代理布局在布局相关影响和可靠性影响下仍可能失败或严重退化。相比之下，简洁的布局指南在零应力求解器成本的情况下大幅减少了这些损失。

</details>

<details>
<summary><b>4. Agentic AI in System Identification: An Extensive Benchmark Study</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Matteo Rufolo、Dario Piga、Marco Forgione |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT |
| **发布时间** | 2026-12-21T17:55:06Z |
| **关键词** | `Agentic` · `Benchmark` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.35346v1](http://arxiv.org/abs/2612.35346v1) |

**📝 摘要概括：**

> 从文献综述到实验和数据分析，基于大型语言模型的代理正被越来越多地用于自动化科学工作流程。在系统辨识领域，最近开发的自主系统辨识代理（ASIA）在自动化动态模型的设计和训练方面表现出了广阔的前景。由此产生的模型在几乎所有基准测试中都实现了与最先进技术相媲美的性能，这表明 ASIA……

</details>

<details>
<summary><b>5. From AI/machine learning to governed action: a datadriven microservice-based architecture for cognitive agentic digital twins</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Eric Guiffo Kaigom |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、TRI |
| **发布时间** | 2026-12-21T17:54:07Z |
| **关键词** | `Agentic` · `Reasoning` · `RAG` · `Evaluation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.35342v1](http://arxiv.org/abs/2612.35342v1) |

**📝 摘要概括：**

> 数字孪生 (DT) 越来越多地与人工智能/机器学习 (AI/ML) 相结合。使用这些智能 DT 来追求的一个核心目标是，在社会、工业和环境应用中实现预测、适应和决策。本文为在社会技术生态系统间实现群体智能提供了架构基础。

</details>

<details>
<summary><b>6. Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jing Liu、Toshiaki Koike-Akino、Ye Wang、Alexander Schperberg、Kei Suzuki 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-21T17:25:56Z |
| **关键词** | `Agentic` · `Simulation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.35284v1](http://arxiv.org/abs/2612.35284v1) |

**📝 摘要概括：**

> 代理操纵策略 (AMP) 近期取得了出色的成果。在这种策略中，前沿模型始终处于控制回路中，并通过代码和工具来指挥机器人。借助持久记忆，这些模型能够从经验中学习，而无需更新权重。我们将此类智能体应用于一项人形机器人任务：将一张面朝下的桌面在长凳上旋转，同时保持其平整且有支撑。所习得的技能还可以推广到未曾练习过的反向旋转……

</details>

<details>
<summary><b>7. Evaluating Direct and Latent Fallback Predictors in Budget-Constrained, Anticipatory Tool-Based Simulation Question Answering</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yuxin Zi、Ashraf Abdul-Muumin、Kaushik Roy |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、CAS |
| **发布时间** | 2026-12-21T17:16:30Z |
| **关键词** | `Evaluation` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.35256v1](http://arxiv.org/abs/2612.35256v1) |

**📝 摘要概括：**

> 模拟问答（QA）测试一种方法预测未来状态、对象交互和反事实结果的准确性。专用工具计算精确的目标动态。预测器的排名会随着架构、解码器、采集策略以及评估是否同等重视调用或环境而发生变化。

</details>

<details>
<summary><b>8. From Imagining Questions to Imagining Tools: Building Executable World Models for Simulation Question Answering</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ashraf Abdul-Muumin、Yuxin Zi、Kaushik Roy |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-21T17:16:30Z |
| **关键词** | `RAG` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.35255v1](http://arxiv.org/abs/2612.35255v1) |

**📝 摘要概括：**

> 模拟问答（QA）测试的是，智能体可以从部分观察中预测模拟结果的哪些属性。如果智能体在看到问题之前只能获得少数工具，它应该准备哪些计算？因此，仅凭最终的问答准确性并不能揭示出智能体是否构建并使用了预测规则。

</details>

<details>
<summary><b>9. NetPilot: A Tool-Augmented LLM Agent for Gate-Level Netlist Analysis and Transformation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yonghao Wang、Zebang Zhou、Yutao Wang、Chengxi Li |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-21T17:15:12Z |
| **关键词** | `LLM Agent` · `Reasoning` · `Planning` |
| **原文链接** | [http://arxiv.org/abs/2612.35246v1](http://arxiv.org/abs/2612.35246v1) |

**📝 摘要概括：**

> 大型语言模型 (LLM) 已展示出通过自然语言交互和工具辅助推理来自动化复杂工程任务的巨大潜力。然而，由于门级网表的结构复杂性、对精确电路操作的需要以及多步指令之间的依赖关系，将基于 LLM 的代理应用于电子设计自动化 (EDA) 仍然具有挑战性。67项测试的实验结果……

</details>

<details>
<summary><b>10. Keep Moving, Robot</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shihua Zhang、Zhenxiong Tan、Shizun Wang、Qiuhong Shen、Xinchao Wang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-21T17:07:21Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.35234v1](http://arxiv.org/abs/2612.35234v1) |

**📝 摘要概括：**

> 视觉-语言模型（VLM）已成为原生的机器人使用代理（RUA）。在给定摄像头视图、机器人状态和语言指令的情况下，RUA 可以在每次推理时直接生成一个端执行器 (EEF) 命令。项目页面网址为 https://suhzhang.github.io/AsyncRUA/。

</details>

<details>
<summary><b>11. Testing the Test Oracles of Enterprise Agents: An Execution-Grounded Audit of EnterpriseOps-Gym</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jhih-ci Chao、Win Moe、Aung San Khaing |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-21T16:59:39Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.35219v1](http://arxiv.org/abs/2612.35219v1) |

**📝 摘要概括：**

> EnterpriseOps-Gym 中的 SQL 检查是否能捕捉到企业用户要求客服代表执行的操作，以及这些检查中的错误如何影响报告的分数？我们通过机械筛选、人工执行和对记录的跟踪的审核，对所有 649 个公开任务进行了调查。任务说明或工具的变更需要重新执行。

</details>

<details>
<summary><b>12. Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tuğçe Nur Pekçetin、Michael F. Xu、Bilge Mutlu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-21T16:59:23Z |
| **关键词** | `AI Agent` · `Embodied AI` |
| **原文链接** | [http://arxiv.org/abs/2612.35217v1](http://arxiv.org/abs/2612.35217v1) |

**📝 摘要概括：**

> 多模态基础模型实现了开放式人机交互，但它们对对话、感知和环境线索的敏感性可能会暴露交互漏洞，从而带来实际后果。我们通过情境化红队演练来研究这些漏洞。情境化红队演练是一种审计方法，由人类攻击者在实时任务中反复探测已部署的机器人。这项工作为实时交互提供了一种实证性审计协议……

</details>

<details>
<summary><b>13. The Winner's Curse in Recursive Self-Improvement</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Erfan Darzi、Buse Demir |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-21T16:34:38Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.35155v1](http://arxiv.org/abs/2612.35155v1) |

**📝 摘要概括：**

> 自我改进型代码代理在对$m$个任务进行评估的$K$个编辑中进行选择。将观察到的最大增益作为编辑的证据，可能会高估其价值。与单分割留出法直接比较，交叉拟合在 $K = 8$ 时将确认MSE降低了28--51%（所有 $K \in \{2, 4, 8, 16\}$ 的平均经验比率为0.62），将保持精度从45.7--58.0%提高到64.3--84.4%，并将留出求解率提高了+4.30至+5.92个百分点（……

</details>

<details>
<summary><b>14. Hydra: Scaling Multi-Agent Reinforcement Learning for Research</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Arnav Gudibande、Maksim Gaiduk、Jiayu Tang、Mark Tenenholtz、Arnav Dalal 等（共 10 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-21T16:32:31Z |
| **关键词** | `Multi-Agent` · `Reasoning` · `Reinforcement Learning` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.35149v1](http://arxiv.org/abs/2612.35149v1) |

**📝 摘要概括：**

> 开放式研究是推理代理的下一个前沿领域。在实时网络上，智能体必须应对模糊性，权衡相互矛盾的证据，并在严格的成本和延迟限制下进行深入调查。将强化学习 (RL) 扩展应用于研究还揭示了标准文本推理方法所忽视的关键见解：(i) 经过训练的低投入模型在最大投入下可以优于未经训练的基础模型；(ii) 联合延迟和工具成本的惩罚会降低多……

</details>

<details>
<summary><b>15. When Agent Records Cannot Identify an Origin: Observational Equivalence, Evidence Dependency and Evaluative Reporting in Multi-Agent Incident Forensics</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zeno Geradts |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-21T16:29:59Z |
| **关键词** | `Multi-Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.35142v1](http://arxiv.org/abs/2612.35142v1) |

**📝 摘要概括：**

> 基于大型语言模型的自主多智能体系统会委派任务、衍生下级智能体、交换中间断言并传播受损状态。事件发生后，幸存的记录可能不完整、相互依赖、虚假或在加密上完好无损，但未保留事件的因果起源。所有定量结果都是所陈述假设的分析结果，而非对运营绩效的估算。

</details>

<details>
<summary><b>16. A Cross-Embodiment Agent for Humanoid Loco-Manipulation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jun Xue、Wei Zhang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-21T16:28:02Z |
| **关键词** | `Benchmark` · `Simulation` |
| **原文链接** | [http://arxiv.org/abs/2612.35138v1](http://arxiv.org/abs/2612.35138v1) |

**📝 摘要概括：**

> 我们研究单个智能体如何在模拟的双足人形机器人和轮式机器人上协调运动和操作。根据机载观测结果，GPT-6.3 Astra 会发出直接指令或编写对传感器反馈做出响应的程序。我们将成功的运送与失败的抓取进行比较，以探究接触时机、视觉反馈和全身支撑在何时起作用。

</details>

<details>
<summary><b>17. BranchMem: A Shared Page Pool for Efficient Reads in Branching Databases</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Arsalan Khan、Hamid Alian、Denghong Liao、Yifei Qi、Xi Chen |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Huawei、HIT |
| **发布时间** | 2026-12-21T16:21:45Z |
| **关键词** | `LLM Agent` · `RAG` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.35121v1](http://arxiv.org/abs/2612.35121v1) |

**📝 摘要概括：**

> LLM代理正越来越多地通过分叉数据库状态来探索替代操作，而解耦数据库通过在存储中跨分支共享未更改的页面，使此类分叉的成本变得很低。然而，读取分支的成本仍然很高。它在约4$μ$s内提供一次命中，而不是在约237$μ$s内提供一次提取，并且在存储中有20000个内存的情况下，它将完整树的执行时间缩短了24%。

</details>

<details>
<summary><b>18. Senior SWE-bench: Evaluating Coding Agents as Senior Software Engineers</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Henry R. Ehrenberg、Vincent Sunn Chen、Austin W. Hanjie、Gabriel Orlanski、Devjeet Raj Roy 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-21T16:21:22Z |
| **关键词** | `RAG` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.35119v1](http://arxiv.org/abs/2612.35119v1) |

**📝 摘要概括：**

> 编码代理应具备与高级工程师相当的表现：它们的任务是根据未充分明确的要求构建功能，根据用户报告的症状调查并修复缺陷，以及编写符合更广泛代码库标准的高质量代码。然而，主流基准将代理视为“初级”软件工程师进行评估，提供高度具体的指令，且仅关注行为的正确性。更广泛地说，我们表明，对于……

</details>

<details>
<summary><b>19. CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ziyang Zhou、Fangzhou Xie、Ziqi Liu、Kun Wang、Yang Liu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-21T16:18:36Z |
| **关键词** | `RAG` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.35114v1](http://arxiv.org/abs/2612.35114v1) |

**📝 摘要概括：**

> 递归自我改进（RSI）代理通过更新其模型权重，或者在模型冻结的情况下更新其框架的提示、技能和代码，从而从自身经验中学习。大多数控制层级方法会在每次提高基准均值时保留编辑，但从几次失败中学习到的编辑会作用于之后的每个输入，因此可能会破坏该智能体已经答对的答案，并且无法迁移到未见过的任务。它通过了 83.33% 的 Terminal-Be……

</details>

<details>
<summary><b>20. A Unified Perspective on Cooperative Multi-Agent Reinforcement Learning</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zhiyuan Li |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-21T15:27:17Z |
| **关键词** | `Multi-Agent` · `Reinforcement Learning` |
| **原文链接** | [http://arxiv.org/abs/2612.35016v1](http://arxiv.org/abs/2612.35016v1) |

**📝 摘要概括：**

> 合作多智能体强化学习已经产生了各种各样的目标、价值分解和更新计划，用于协调分散的智能体。在本文中，我们展示了一个单一的策略投影方程如何统一了许多看似截然不同的方法。它还产生了一种简单的两阶段投影，该投影将乐观性应用于不确定的队友，同时对环境的随机性采取普通的期望。

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-11-25 | 20 篇 | [2026-11-25.md](daily/2026-11-25.md) |
| 2026-11-24 | 20 篇 | [2026-11-24.md](daily/2026-11-24.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-23 01:59 UTC*
