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

## 📅 今日论文 — 2026-12-08　　[→ 查看完整报告](daily/2026-12-08.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-08 07:26 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [Decentralized Planning-Coordination Refinement via Explorati…](http://arxiv.org/abs/2612.11549v1) | 从工厂调度到机器人群，许多人工智能系统都依赖于自主代理，这些代理在追求个体偏好的同时，还要争夺有限的资源。它们的成功不仅取决于智能体之间的协调程度，还取决于它们在协调开始之前所产生的备选方案。研究结果… | MIT | Chuhao Qin |
| 2 | [MiniMax-M4: Scaling Model Intelligence Under Compute Constra…](http://arxiv.org/abs/2612.11484v1) | 我们隆重推出 MiniMax-M4，这是一款开放权重、原生多模态的混合专家（MoE）模型，总参数量为 2.74 万亿，每个 token 的激活参数量为 660 亿，上下文窗口为 100 万个 toke… | MIT | MiniMax |
| 3 | [ACUC-FM: Anchored Contextual UtilityCalibrated Flow Matching…](http://arxiv.org/abs/2612.11458v1) | 在机器人于行人中导航和运动动作分析等应用中，人机交互和群体行为理解借鉴了多智能体轨迹预测。为了捕捉运动预测中的不确定性，流匹配提供了一种生成式框架，用于在交互情境的条件下建模多个合理轨迹。针对三个基准… | MIT、TRI | Yanping Wu |
| 4 | [Valid only where tested: language-model agents revising a pu…](http://arxiv.org/abs/2612.11456v1) | 从反应堆冷却剂回路到冷却水、抽水蓄能和集中供热网络，能源系统的数字孪生随着几何形状、阀门和硬件的变化而发生漂移。我们展示了 TWINE（具有独立证据的数字孪生），这是一个由人监督的工作流程，其中语言模… | TRI | Samrendra Roy |
| 5 | [Towards Collaborative Intelligence: A Roadmap of Multi-Agent…](http://arxiv.org/abs/2612.11426v1) | 由于上下文窗口有限、推理路径狭窄以及自我纠错能力有限，基于大型语言模型（LLM）的智能体在处理复杂、长周期的任务时会遇到困难。多智能体系统通过协作智能来克服这些局限性，协作智能被定义为系统层面的能力，… | MIT、HIT | Yuanyu Fu |
| 6 | [Code2LiveDeck: Agentic Generation of Dynamic Presentations](http://arxiv.org/abs/2612.11425v1) | 现有的演示文稿生成系统侧重于静态幻灯片外观，忽视了现场演示的动画和互动。虽然最近的代码转视频代理使用可执行程序来创建动态视觉效果，但它们生成的是非交互式视频，而不是演讲者和受众可以实时控制的幻灯片。项… | MIT、TRI | Ruize Ma |
| 7 | [VLX-Decide: A System One Model for Multimodal Agents across …](http://arxiv.org/abs/2612.11416v1) | 在数字和物理环境中运行的多模态智能体必须反复在基于当前观察的备选方案中做出选择，这些备选方案包括屏幕上的界面元素和可行的机器人轨迹。我们推出了 VLX-Decide，这是一种系统 1 决策模型，它可以… | TRI | Tiancheng Zhao |
| 8 | [Realistic but Not Reactive? Decomposing How Learned World Mo…](http://arxiv.org/abs/2612.11367v1) | 我们评估了经过学习的世界模型在预测智能体行为对其他行为体的影响方面的准确性。三次模拟器运行共享一个初始状态和噪声序列。代码、模拟器和所有运行均可在https://github.com/gensyn-a… | MIT、Mila | John Donaghy |
| 9 | [Decompile to Learn: Self-Improving 3D Agents via Skill Disti…](http://arxiv.org/abs/2612.11310v1) | 我们推出了“反编译以学习”（Decompile to Learn），这是一个用于在智能体3D建模中实现技能水平递归自我改进的框架。通过长周期反编译，编码代理可以从图像、视频或现有 3D 模型构建可执行… | TRI | Mengqi Zhou |
| 10 | [Silent Unpairing: How Mid-Training Probes Break Same-Seed Co…](http://arxiv.org/abs/2612.11286v1) | 同种子比较旨在控制深度学习中每次运行之间的差异。相反，针对特定分支的训练中期探测可以提前推进稍后由训练所消耗的随机流或数据游标，从而悄然破坏预期的配对。我们建议隔离探测状态，强制执行确定性执行，并使用… | TRI | Mingyu Du |
| 11 | [AgentCR: Self-Improving Agentic Recommendation by Evolving D…](http://arxiv.org/abs/2612.11277v1) | 智能体推荐将显式偏好认知、语义推理和多智能体协作引入推荐系统。然而，对用户的更深入理解并不一定能转化为有效的推荐，这暴露了偏好认知与决策能力之间的根本性差距。行为分析进一步揭示，能力习得将激进的排名修… | TRI | Wei Yang |
| 12 | [Learn to Drive, Then Drive to Learn: Re-Querying World-Model…](http://arxiv.org/abs/2612.11204v1) | 基于学习的驾驶策略通常是在专家演示的基础上离线训练的。然而，在闭环部署中，每个步骤中的微小动作误差都会累积，最终导致状态超出专家数据分布的范围。在五项交互式CARLA任务中，离线蒸馏的平均成功率为76… | NTU、TRI | Yuhang Zhang |
| 13 | [Terminal-Bench-Science: A Task-Level Analysis](http://arxiv.org/abs/2612.11203v1) | 人工智能代理可以帮助研究人员设计更有效的研究，并加速科学发现。Terminal-Bench-Science 0.1 (TBS) 提供了一个基于五个学科研究的通用基准。完整的任务分析和更新可在 http… | MIT | Jiahao Zhao |
| 14 | [SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serv…](http://arxiv.org/abs/2612.11196v1) | 超级计算中心和GPU集群现在为数千名用户提供LLM推理服务，而代理应用程序则向它们发送长时间的多轮会话。前缀缓存使这些会话的成本降低，但会迫使节点的 GPU 内存同时容纳正在运行的请求和加速这些请求的… | MIT、HIT | Jie Dai |
| 15 | [Physics-guided mechanistic weight editing: Resolving dynamic…](http://arxiv.org/abs/2612.11187v1) | 在对中期天气进行预测方面，预训练的AI天气模型可与数值天气预报相媲美，但长期的自回归滚动预测可能会出现季节性漂移、削弱非地转环流、抑制小尺度动能或出现爆炸性增长。使用物理损失进行再训练的成本很高，而使… | CAS | Xiang Zheng |
| 16 | [Universal crystal structure determination from powder diffra…](http://arxiv.org/abs/2612.11138v1) | 通过粉末X射线衍射（PXRD）确定三维晶体结构是化学和材料科学中一个长期存在的反问题，因为一维投影会抹去反射相并使衍射峰重叠。现有的机器学习求解器在化学上仍然是零散的——主要局限于无机晶格或刚性骨架—… | MIT、TRI | Wendi Cai |
| 17 | [Code Currents: Visualizing Drift in How a Codebase Is Produc…](http://arxiv.org/abs/2612.11109v1) | 现在，代码生成代理构建整个代码仓库的速度比逐一读取其更改的速度更快，并且提交的作者不再说明是谁生成了代码。Code Currents将该过程绘制成一个圆盘。在第 172 次提交时，超过复杂度阈值的代码… | MIT、CAS | Camilo Chacón Sartori |
| 18 | [RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Har…](http://arxiv.org/abs/2612.11103v1) | 基于大型语言模型的机器人使用代理 (RUA) 能够在没有针对特定任务的训练的情况下解决各种操纵任务，但速度仍然太慢，无法投入实际使用：单个片段通常需要数十分钟，其中大约 80% 的总时间用于单流令牌解… | HIT | Dongzhan Zhou |
| 19 | [Scaling Long-Horizon Cyber Red-Teaming Capabilities for Fron…](http://arxiv.org/abs/2612.11046v1) | 本文提供了针对前沿大语言模型（LLM）扩展红队演练能力（例如长期系统渗透和漏洞利用）的原则性设计。真正的网络红队演练需要一个自主代理，该代理必须严格以黑盒方式对真实生产系统进行操作，在分段网络中串联漏… | MIT、TRI | Sheng Guo |
| 20 | [EvoSVA: Evolutionary SVA Generation via Skill Learning from …](http://arxiv.org/abs/2612.10971v1) | 基于断言的验证 (ABV) 被广泛用于验证硬件设计的预期行为。然而，编写高质量的 SystemVerilog 断言 (SVA) 仍然是一项劳动密集型工作，需要具备 RTL 语义、时序推理和形式验证方面… | TRI | Wenbin Che |

### 论文详情

<details>
<summary><b>1. Decentralized Planning-Coordination Refinement via Exploration of Temporary Constraint Violations</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Chuhao Qin、Srijoni Majumdar、Evangelos Pournaras |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-07T17:34:03Z |
| **关键词** | `Multi-Agent` · `Planning` |
| **原文链接** | [http://arxiv.org/abs/2612.11549v1](http://arxiv.org/abs/2612.11549v1) |

**📝 摘要概括：**

> 从工厂调度到机器人群，许多人工智能系统都依赖于自主代理，这些代理在追求个体偏好的同时，还要争夺有限的资源。它们的成功不仅取决于智能体之间的协调程度，还取决于它们在协调开始之前所产生的备选方案。研究结果进一步指出了多目标、多智能体优化的总体方向，即规划和协调共同演化决策空间……

</details>

<details>
<summary><b>2. MiniMax-M4: Scaling Model Intelligence Under Compute Constraints</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | MiniMax、:、Alan Shen、An Chen、Aonian Li 等（共 361 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-07T16:59:01Z |
| **关键词** | `Agentic` · `Reinforcement Learning` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.11484v1](http://arxiv.org/abs/2612.11484v1) |

**📝 摘要概括：**

> 我们隆重推出 MiniMax-M4，这是一款开放权重、原生多模态的混合专家（MoE）模型，总参数量为 2.74 万亿，每个 token 的激活参数量为 660 亿，上下文窗口为 100 万个 token。为了继续提升模型智能水平，我们通过深度模型-系统协同设计来最大限度地提高计算效率，同时在更广泛的加速器范围内扩展我们的可用计算能力。与此同时，它还实现了高推理效率——在 Ascend 950 上……

</details>

<details>
<summary><b>3. ACUC-FM: Anchored Contextual UtilityCalibrated Flow Matching for Multi-Agent Interactive Trajectory Prediction</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yanping Wu、Edmond S. L Ho、Dezong Zhao、David Flynn、Chongfeng Wei |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-07T16:47:20Z |
| **关键词** | `Multi-Agent` · `RAG` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.11458v1](http://arxiv.org/abs/2612.11458v1) |

**📝 摘要概括：**

> 在机器人于行人中导航和运动动作分析等应用中，人机交互和群体行为理解借鉴了多智能体轨迹预测。为了捕捉运动预测中的不确定性，流匹配提供了一种生成式框架，用于在交互情境的条件下建模多个合理轨迹。针对三个基准进行的广泛实验表明，ACUC-FM 实现了具有竞争力的……

</details>

<details>
<summary><b>4. Valid only where tested: language-model agents revising a pumped-loop digital twin for energy systems</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Samrendra Roy、Yoon Pyo Lee、Kazuma Kobayashi、Souvik Chakraborty、Syed Bahauddin Alam |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-07T16:46:44Z |
| **关键词** | `RAG` · `Simulation` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.11456v1](http://arxiv.org/abs/2612.11456v1) |

**📝 摘要概括：**

> 从反应堆冷却剂回路到冷却水、抽水蓄能和集中供热网络，能源系统的数字孪生随着几何形状、阀门和硬件的变化而发生漂移。我们展示了 TWINE（具有独立证据的数字孪生），这是一个由人监督的工作流程，其中语言模型代理将测量、模拟、门控物理实验和模型修订联系起来，同时由人负责批准每项物理操作。该回路是等温的，并且不受……

</details>

<details>
<summary><b>5. Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yuanyu Fu、Ruicheng Ma、Yuyuan Feng、Nanqing Wang、Chenyang Wang 等（共 16 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT、CAS |
| **发布时间** | 2026-12-07T16:32:40Z |
| **关键词** | `Multi-Agent` · `Reasoning` · `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.11426v1](http://arxiv.org/abs/2612.11426v1) |

**📝 摘要概括：**

> 由于上下文窗口有限、推理路径狭窄以及自我纠错能力有限，基于大型语言模型（LLM）的智能体在处理复杂、长周期的任务时会遇到困难。多智能体系统通过协作智能来克服这些局限性，协作智能被定义为系统层面的能力，能够通过专门的角色、并行探索和交叉验证来解决复杂任务。本综述对协作……提供了结构化的理解。

</details>

<details>
<summary><b>6. Code2LiveDeck: Agentic Generation of Dynamic Presentations</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Ruize Ma、Haosheng Zuo、Mingyu Pei、Yilei Jiang、Zheng Ma 等（共 19 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-07T16:32:26Z |
| **关键词** | `Agentic` · `Fine-tuning` |
| **原文链接** | [http://arxiv.org/abs/2612.11425v1](http://arxiv.org/abs/2612.11425v1) |

**📝 摘要概括：**

> 现有的演示文稿生成系统侧重于静态幻灯片外观，忽视了现场演示的动画和互动。虽然最近的代码转视频代理使用可执行程序来创建动态视觉效果，但它们生成的是非交互式视频，而不是演讲者和受众可以实时控制的幻灯片。项目页面网址为 https://ruize-ma.github.io/Code2LiveDeck/。

</details>

<details>
<summary><b>7. VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tiancheng Zhao、Peng Liu、Yibo Ma、Chunxin Fang、Kyusong Lee |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-07T16:28:11Z |
| **关键词** | `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.11416v1](http://arxiv.org/abs/2612.11416v1) |

**📝 摘要概括：**

> 在数字和物理环境中运行的多模态智能体必须反复在基于当前观察的备选方案中做出选择，这些备选方案包括屏幕上的界面元素和可行的机器人轨迹。我们推出了 VLX-Decide，这是一种系统 1 决策模型，它可以在一次前向传递中将指令和多模态上下文映射到所提供候选项的概率分布。VLX-Decide-2B 得分为 80.4，超过了最强的基准……

</details>

<details>
<summary><b>8. Realistic but Not Reactive? Decomposing How Learned World Models Predict the Effects of an Agent's Actions on Other Actors</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | John Donaghy |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、Mila |
| **发布时间** | 2026-12-07T16:06:31Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.11367v1](http://arxiv.org/abs/2612.11367v1) |

**📝 摘要概括：**

> 我们评估了经过学习的世界模型在预测智能体行为对其他行为体的影响方面的准确性。三次模拟器运行共享一个初始状态和噪声序列。代码、模拟器和所有运行均可在https://github.com/gensyn-ai/realistic-not-reactive上找到。

</details>

<details>
<summary><b>9. Decompile to Learn: Self-Improving 3D Agents via Skill Distillation from Long-Horizon Trajectories</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Mengqi Zhou、Youtian Lin、Yikang Yang、Zhanpeng Hu、Leyi Xu 等（共 9 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-07T15:32:10Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.11310v1](http://arxiv.org/abs/2612.11310v1) |

**📝 摘要概括：**

> 我们推出了“反编译以学习”（Decompile to Learn），这是一个用于在智能体3D建模中实现技能水平递归自我改进的框架。通过长周期反编译，编码代理可以从图像、视频或现有 3D 模型构建可执行的 3D 程序，并记录其编辑内容、收到的反馈以及用于验证结果的标准。项目页面网址为 https://spatiaos.github.io/projects/decompile-to-learn/。

</details>

<details>
<summary><b>10. Silent Unpairing: How Mid-Training Probes Break Same-Seed Comparisons and Can Enable Selection Bias</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Mingyu Du、Lu Han、Zhaoqi He、Jingyao Zhang、Junming Huang 等（共 9 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-07T15:19:39Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.11286v1](http://arxiv.org/abs/2612.11286v1) |

**📝 摘要概括：**

> 同种子比较旨在控制深度学习中每次运行之间的差异。相反，针对特定分支的训练中期探测可以提前推进稍后由训练所消耗的随机流或数据游标，从而悄然破坏预期的配对。我们建议隔离探测状态，强制执行确定性执行，并使用明确的指标、权重和全状态验证范围来检查存在重大差异的执行路径。

</details>

<details>
<summary><b>11. AgentCR: Self-Improving Agentic Recommendation by Evolving Decision Competence</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wei Yang、Zihan Lin、Yiqun Chen、Xiao Zhang、Rui Zhong 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-07T15:14:56Z |
| **关键词** | `Multi-Agent` · `Agentic` · `Reasoning` |
| **原文链接** | [http://arxiv.org/abs/2612.11277v1](http://arxiv.org/abs/2612.11277v1) |

**📝 摘要概括：**

> 智能体推荐将显式偏好认知、语义推理和多智能体协作引入推荐系统。然而，对用户的更深入理解并不一定能转化为有效的推荐，这暴露了偏好认知与决策能力之间的根本性差距。行为分析进一步揭示，能力习得将激进的排名修订转化为有选择的干预……

</details>

<details>
<summary><b>12. Learn to Drive, Then Drive to Learn: Re-Querying World-Model Experts for One Closed-Loop Policy</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Yuhang Zhang、Shiyu Fang、Chengkai Xu、Yiming Cui、Jiaqi Liu 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | NTU、TRI |
| **发布时间** | 2026-12-07T14:38:40Z |
| **关键词** | `Reinforcement Learning` |
| **原文链接** | [http://arxiv.org/abs/2612.11204v1](http://arxiv.org/abs/2612.11204v1) |

**📝 摘要概括：**

> 基于学习的驾驶策略通常是在专家演示的基础上离线训练的。然而，在闭环部署中，每个步骤中的微小动作误差都会累积，最终导致状态超出专家数据分布的范围。在五项交互式CARLA任务中，离线蒸馏的平均成功率为76.8%；OPD将这一比例提高到90.4%，而在匹配更新下继续进行离线蒸馏，成功率则降至68.5%。

</details>

<details>
<summary><b>13. Terminal-Bench-Science: A Task-Level Analysis</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jiahao Zhao、Fengwei Teng、Haoran Zhang、Jinyi Bai、Chenwei He 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-07T14:38:11Z |
| **关键词** | `AI Agent` · `Reasoning` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.11203v1](http://arxiv.org/abs/2612.11203v1) |

**📝 摘要概括：**

> 人工智能代理可以帮助研究人员设计更有效的研究，并加速科学发现。Terminal-Bench-Science 0.1 (TBS) 提供了一个基于五个学科研究的通用基准。完整的任务分析和更新可在 https://bubble65.github.io/Terminal-Bench-Science-Analysis/ 查看。

</details>

<details>
<summary><b>14. SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jie Dai、Meng Hao、Weizhe Zhang、Jiaxi Li、Hongwei Yang 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、HIT |
| **发布时间** | 2026-12-07T14:34:07Z |
| **关键词** | `Agentic` · `RAG` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.11196v1](http://arxiv.org/abs/2612.11196v1) |

**📝 摘要概括：**

> 超级计算中心和GPU集群现在为数千名用户提供LLM推理服务，而代理应用程序则向它们发送长时间的多轮会话。前缀缓存使这些会话的成本降低，但会迫使节点的 GPU 内存同时容纳正在运行的请求和加速这些请求的缓存。与 CONCUR 和 Basin 的停放相比，它在首个 token 延迟目标范围内启动的会话数量是前者的 2.5-3.4 倍。

</details>

<details>
<summary><b>15. Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xiang Zheng、Ning Xu |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-07T14:29:33Z |
| **关键词** | `LLM Agent` · `Fine-tuning` |
| **原文链接** | [http://arxiv.org/abs/2612.11187v1](http://arxiv.org/abs/2612.11187v1) |

**📝 摘要概括：**

> 在对中期天气进行预测方面，预训练的AI天气模型可与数值天气预报相媲美，但长期的自回归滚动预测可能会出现季节性漂移、削弱非地转环流、抑制小尺度动能或出现爆炸性增长。使用物理损失进行再训练的成本很高，而使用实用的短视距反向传播进行梯度微调则难以抑制缓慢漂移。代码可在 github.com/AGI-2030/WSP-Weather 获取。

</details>

<details>
<summary><b>16. Universal crystal structure determination from powder diffraction via deep learning and a closed-loop agentic framework</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wendi Cai、Fanyang Mo |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-07T13:58:59Z |
| **关键词** | `Agentic` · `Reasoning` · `RAG` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.11138v1](http://arxiv.org/abs/2612.11138v1) |

**📝 摘要概括：**

> 通过粉末X射线衍射（PXRD）确定三维晶体结构是化学和材料科学中一个长期存在的反问题，因为一维投影会抹去反射相并使衍射峰重叠。现有的机器学习求解器在化学上仍然是零散的——主要局限于无机晶格或刚性骨架——并且依赖于开环预测，这使得正向衍射物理学无法得到充分利用……

</details>

<details>
<summary><b>17. Code Currents: Visualizing Drift in How a Codebase Is Produced</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Camilo Chacón Sartori |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、CAS、TRI |
| **发布时间** | 2026-12-07T13:52:01Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.11109v1](http://arxiv.org/abs/2612.11109v1) |

**📝 摘要概括：**

> 现在，代码生成代理构建整个代码仓库的速度比逐一读取其更改的速度更快，并且提交的作者不再说明是谁生成了代码。Code Currents将该过程绘制成一个圆盘。在第 172 次提交时，超过复杂度阈值的代码文件在重定向分支中的占比为 2.1%，在另一个分支中的占比为 80.6%。

</details>

<details>
<summary><b>18. RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Dongzhan Zhou、Xinchi Zhou、Ming Yang、Gang Wu、Wanli Ouyang 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT |
| **发布时间** | 2026-12-07T13:50:16Z |
| **关键词** | `Simulation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.11103v1](http://arxiv.org/abs/2612.11103v1) |

**📝 摘要概括：**

> 基于大型语言模型的机器人使用代理 (RUA) 能够在没有针对特定任务的训练的情况下解决各种操纵任务，但速度仍然太慢，无法投入实际使用：单个片段通常需要数十分钟，其中大约 80% 的总时间用于单流令牌解码。仅靠优化代理框架，如果没有专门的低延迟服务，就无法实现可部署的速度。结合 RUAcc-3D，每个成功任务的推理时间……

</details>

<details>
<summary><b>19. Scaling Long-Horizon Cyber Red-Teaming Capabilities for Frontier LLMs</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Sheng Guo、Sheng He、Shuo Li、Liming Yan、Liangchi Yang 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT、TRI |
| **发布时间** | 2026-12-07T13:24:56Z |
| **关键词** | `Agentic` · `Reinforcement Learning` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.11046v1](http://arxiv.org/abs/2612.11046v1) |

**📝 摘要概括：**

> 本文提供了针对前沿大语言模型（LLM）扩展红队演练能力（例如长期系统渗透和漏洞利用）的原则性设计。真正的网络红队演练需要一个自主代理，该代理必须严格以黑盒方式对真实生产系统进行操作，在分段网络中串联漏洞，无视非生产性诱饵面，将漏洞利用 адаптировать到特定于部署的逻辑，并持续执行数小时……

</details>

<details>
<summary><b>20. EvoSVA: Evolutionary SVA Generation via Skill Learning from Verification Trajectories</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Wenbin Che、Hongce Zhang |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-07T12:39:07Z |
| **关键词** | `Multi-Agent` · `Reasoning` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.10971v1](http://arxiv.org/abs/2612.10971v1) |

**📝 摘要概括：**

> 基于断言的验证 (ABV) 被广泛用于验证硬件设计的预期行为。然而，编写高质量的 SystemVerilog 断言 (SVA) 仍然是一项劳动密集型工作，需要具备 RTL 语义、时序推理和形式验证方面的专业知识。代码可在 https://github.com/WBChe/EvoSVA 获取。

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-10-27 | 0 篇 | [2026-10-27.md](daily/2026-10-27.md) |
| 2026-10-25 | 0 篇 | [2026-10-25.md](daily/2026-10-25.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-08 07:26 UTC*
