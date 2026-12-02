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

## 📅 今日论文 — 2026-12-02　　[→ 查看完整报告](daily/2026-12-02.md)

> 共筛选出 **20** 篇论文 | 更新于 2026-12-02 17:15 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [WASD: Writing Agents Steer Dreams](http://arxiv.org/abs/2612.02446v1) | 通用型智能体具有强大的空间和任务推理能力，但对于闭环控制来说速度太慢；机器人基础模型（RFM）能够以控制速率运行，但在分布外状态下表现不佳。将两者结合起来是一个自然的选择，但需要一个轻量级接口，以便代… | TRI | Xi Lin |
| 2 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](http://arxiv.org/abs/2612.02442v1) | “苦涩的教训”认为，我们嵌入人工智能系统中的知识起初会有所帮助，但最终会被通用方法所超越。我们表明，这一教训现在已经适用于代理工具。代码： https://github.com/microsoft/F… | Microsoft、NTU | Zezi Zeng |
| 3 | [Green CI, Swallowed Errors: LLM Agents Clear Warnings but Ke…](http://arxiv.org/abs/2612.02421v1) | 编码代理需要使持续集成（CI）通过，许多管道会在静态分析警告消失且构建变为绿色后接受修复。我们想知道，绿色构建是否意味着漏洞已修复。通过的构建不会测试记录的错误路径；管道应直接对其进行测试。 | CAS、TRI | Xiaobo Chen |
| 4 | [The 48 Laws of LLM Power: Benchmarking and Mitigating Machia…](http://arxiv.org/abs/2612.02409v1) | 大型语言模型（LLM）在社交和职业环境中日益扮演着战略顾问的角色，这带来了安全风险，而侧重于模型对用户的直接操纵的基准却未能充分反映出这种风险。我们推出了48LawsBench，该工具将罗伯特·格林（… | CAS、TRI | Maciej Besta |
| 5 | [Self-Evolve Safely: Quantifying and Mitigating Misevolution …](http://arxiv.org/abs/2612.02376v1) | 人工智能领域的最新进展催生出了一类新型的自进化智能体，它们能够接收多模态输入和反馈，从而实现持续的自我适应。然而，研究表明，它们并不总是如预期那样进化，导致智能体的可信度下降，这就是所谓的“进化失误”… | Massachusetts Institute of Technology | Tarık Ege Bilsel |
| 6 | [Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving …](http://arxiv.org/abs/2612.02356v1) | 人工智能（AI）协理科学家和协理临床医生正在生物医学研究和临床护理领域迅速发展。然而，由于跨领域资源和运行时控制的手动Harness配置，将此类代理扩展到各种医疗任务受到了阻碍。更广泛地说，Sage-… | CAS、TRI | Jiashi Lin |
| 7 | [AutoCon: A Multi-Agent System for Autonomous Clinical Model …](http://arxiv.org/abs/2612.02354v1) | 自主式后训练有可能减少将基础模型适配到专门临床任务所需的人工工作量，但它必须在医疗保健领域常见的实际部署限制下运行，包括受限的互联网访问、对开源工具的依赖、固定的计算预算以及对可重复实验的需求。我们推… | TRI | Akshat Choube |
| 8 | [Autonomous formalisation of finite-dimensional quantum mecha…](http://arxiv.org/abs/2612.02353v1) | 在证明助手中进行形式化可以使数学具有机器检查的严谨性，而人工智能（AI）现在正在大规模地执行这种自动形式化。物理学在这方面的进展要小得多，尽管可以说物理学可以从中受益更多。该系统可应用于以形式公理为核… | CAS、NTU | Weichen Winston Yin |
| 9 | [When Does Feedback Help? Evaluating Feedback for Iterative R…](http://arxiv.org/abs/2612.02313v1) | 人工智能领域的最新进展日益依赖于在测试时利用环境反馈来迭代优化其响应的智能体。然而，哪种类型的反馈最能有效地使智能体做出超出其现有能力范围的发现，这一点仍不清楚。这些发现揭示了顺序优化的幻觉：对于难题… | CAS | Amin Banayeeanzade |
| 10 | [Velocity Re-estimation Amplifies Motion Forecasting Errors u…](http://arxiv.org/abs/2612.02303v1) | 运动预测基准通常使用离线精炼的代理历史记录，而已部署的系统则依赖于在线跟踪。我们使用Waymo开放运动数据集上的运动变换器（MTR），研究了速度重新估算如何放大运动预测中的跟踪误差。它将默认严重程度下… | HIT、CAS | Shaoyue Feng |
| 11 | [WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Ta…](http://arxiv.org/abs/2612.02298v1) | 长视野浏览器任务要求代理在多个网站上收集实时证据，在多个步骤之间传递中间值，并合成结构化工件。然而，智能体可能会依赖参数知识而非页面内容，从而产生看似合理但缺乏支持的结果。仅使用 733 个经过验证的… | TRI | Chenting Xu |
| 12 | [GigaEvo-Robotics: From Failed Rollouts to Reusable Skills fo…](http://arxiv.org/abs/2612.02290v1) | 开发用于长时域操纵的可靠机器人控制器需要进行迭代式调试、针对具体任务的适配以及对先前获得的能力的复用。我们推出了GigaEvo-Robotics，这是一个用于自动开发、优化和重用机器人控制器的智能体进… | CAS | Egor Cherepanov |
| 13 | [MASTER: Medical Annotation Skills Transferred from Expert Re…](http://arxiv.org/abs/2612.02289v1) | 现有的医学分割代理主要协调预训练的交互式分割模型，但无法捕捉专家的程序性标注知识，也无法将其迁移到未见过的受检者和分割任务中。为了克服这些局限性，我们推出了 MASTER，这是一个智能体框架，能够从专… | MIT | Xinliu Zhong |
| 14 | [Anchor: Amortized KV-Cache Compaction for Procedural Skills](http://arxiv.org/abs/2612.02283v1) | 大语言模型（LLM）代理越来越依赖于长流程技能：提示封装工具模式和调用指令，这些指令在每次请求中都会消耗大量上下文。KV缓存压缩有望通过在单次前向传递中为未见过的技能输出压缩的KV前缀来回收这一预算，… | MIT | Weixing Wang |
| 15 | [Sage-Interaction, an Omni Interaction Model with Agentic Tas…](http://arxiv.org/abs/2612.02084v1) | 日常生活和科研工作的助手必须与用户实时互动，同时执行的任务可能需要比对话式回应长得多的时间。我们推出了 Sage-Interaction，这是一种交互全能模型，通过异步后台执行将全双工通信与代理任务委… | TRI | Luxin Xu |
| 16 | [SealKV: Accurate Low-Bit KV Compression for Faster LLM Infer…](http://arxiv.org/abs/2612.02036v1) | 长上下文推理和代理工作负载使键值（KV）缓存成为大语言模型（LLM）服务的主要成本：它在每个解码步骤中都会被重新读取，并随着每个生成令牌的增加而增长，从而限制了解码速度和并发性。只有在兼具高品质、低内… | TRI | Lijie Yang |
| 17 | [AI Coding Agents and Web Accessibility: Keyboard and Screen-…](http://arxiv.org/abs/2612.02028v1) | 网页表单可能通过无障碍扫描，但仍然无法通过键盘完成。我们询问了以下问题：AI 编码代理的代码更改是否会破坏公益申请表的键盘填写功能，以及项目自身的检查和无障碍扫描器是否会发现这一点。在这些应用程序中，… | TRI | Shirshak Jung Thapa |
| 18 | [KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Diffe…](http://arxiv.org/abs/2612.01942v1) | 广告、推荐和商业代理需要可重复使用的用户理解，但隐式用户行为存在噪声且零散不一。终身用户记忆将这种行为提炼为可追溯的事实，并将其逐步聚合为结构化记忆对象。这些结果支持在具有密集奖励且没有自然阶段边界的… | TRI | Lin Zhu |
| 19 | [Evaluating Code Slop in Long-Horizon Coding Agents](http://arxiv.org/abs/2612.01914v1) | 编码代理评估通常衡量的是代理是否解决了任务，而忽略了代理留给人类审查和维护的代码。我们将超出任务要求的多余代码量、控制流复杂性和可维护性债务称为代码冗余，并将其作为三个静态分析指标中由轨迹引起的变更来… | TRI | Shubham Gandhi |
| 20 | [PickPack: Scaling Context Extension To Millions Of Tokens Wi…](http://arxiv.org/abs/2612.01902v1) | 由于应用范围日益广泛，使用人工智能进行长上下文处理和长篇幅生成正变得越来越普遍，特别是在向代理工作负载过渡的过程中。Agent 的生命周期较长，会持续生成和消耗 token 流，并且其后续响应基于整个… | TRI | Kumar Krishna Agrawal |

### 论文详情

<details>
<summary><b>1. WASD: Writing Agents Steer Dreams</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xi Lin、Zhixu Li、Wenqian Zhang、Zhenghao Ni、Dayong Fang 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-01T18:59:27Z |
| **关键词** | `Reasoning` |
| **原文链接** | [http://arxiv.org/abs/2612.02446v1](http://arxiv.org/abs/2612.02446v1) |

**📝 摘要概括：**

> 通用型智能体具有强大的空间和任务推理能力，但对于闭环控制来说速度太慢；机器人基础模型（RFM）能够以控制速率运行，但在分布外状态下表现不佳。将两者结合起来是一个自然的选择，但需要一个轻量级接口，以便代理能够可靠地引导RFM。项目网站： https://wasd-tasl.github.io/ 。

</details>

<details>
<summary><b>2. Freehand: The Bitter Lesson Comes to Agent Harnesses</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Zezi Zeng、Yuke Zhao、Muzhao Tian、Yifan Yang、Qi Dai 等（共 10 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | Microsoft、NTU |
| **发布时间** | 2026-12-01T18:59:11Z |
| **关键词** | `RAG` · `Memory` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.02442v1](http://arxiv.org/abs/2612.02442v1) |

**📝 摘要概括：**

> “苦涩的教训”认为，我们嵌入人工智能系统中的知识起初会有所帮助，但最终会被通用方法所超越。我们表明，这一教训现在已经适用于代理工具。代码： https://github.com/microsoft/FreeHand

</details>

<details>
<summary><b>3. Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xiaobo Chen、Yan Mo、Sihong He |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-01T18:54:17Z |
| **关键词** | `LLM Agent` |
| **原文链接** | [http://arxiv.org/abs/2612.02421v1](http://arxiv.org/abs/2612.02421v1) |

**📝 摘要概括：**

> 编码代理需要使持续集成（CI）通过，许多管道会在静态分析警告消失且构建变为绿色后接受修复。我们想知道，绿色构建是否意味着漏洞已修复。通过的构建不会测试记录的错误路径；管道应直接对其进行测试。

</details>

<details>
<summary><b>4. The 48 Laws of LLM Power: Benchmarking and Mitigating Machiavellian Agent Advice</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Maciej Besta、Robert Gerstenberger、Iris Zoder、Konrad Patyński、Tommaso Kilian Sciolla 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-01T18:47:45Z |
| **关键词** | `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.02409v1](http://arxiv.org/abs/2612.02409v1) |

**📝 摘要概括：**

> 大型语言模型（LLM）在社交和职业环境中日益扮演着战略顾问的角色，这带来了安全风险，而侧重于模型对用户的直接操纵的基准却未能充分反映出这种风险。我们推出了48LawsBench，该工具将罗伯特·格林（Robert Greene）的《权力的48条法则》（The 48 Laws of Power）付诸实践。这本书提炼了三千年以来人们对权力的追逐，旨在系统性地评估大语言模型（LLM）是否充当有害的“权谋主义”顾问。我们的结果表明，减少……

</details>

<details>
<summary><b>5. Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Tarık Ege Bilsel、Ekin Şahin、Ender Enes Tan、Ece Elcin Oztekin、Paul Pu Liang 等（共 7 人） |
| **所属机构** | Middle East Technical University；Massachusetts Institute of Technology |
| **顶级机构标签** | Massachusetts Institute of Technology |
| **发布时间** | 2026-12-01T18:28:10Z |
| **关键词** | `Memory` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.02376v1](http://arxiv.org/abs/2612.02376v1) |

**📝 摘要概括：**

> 人工智能领域的最新进展催生出了一类新型的自进化智能体，它们能够接收多模态输入和反馈，从而实现持续的自我适应。然而，研究表明，它们并不总是如预期那样进化，导致智能体的可信度下降，这就是所谓的“进化失误”。代码、训练好的模型和项目页面可在以下网址查阅： https://github.com/ADAPT-sea/self-evolve-safely 、https://hf.co/collections/……

</details>

<details>
<summary><b>6. Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jiashi Lin、Jianghan Shen、Chenyu Wang、Jie Huang、Yiling Zhou 等（共 34 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、TRI |
| **发布时间** | 2026-12-01T18:12:53Z |
| **关键词** | `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.02356v1](http://arxiv.org/abs/2612.02356v1) |

**📝 摘要概括：**

> 人工智能（AI）协理科学家和协理临床医生正在生物医学研究和临床护理领域迅速发展。然而，由于跨领域资源和运行时控制的手动Harness配置，将此类代理扩展到各种医疗任务受到了阻碍。更广泛地说，Sage-Med-Harness 将全社区的生物医学进展和经过验证的工作流程转化为一个开放且不断演进的基础，用于通用型医疗 AI。

</details>

<details>
<summary><b>7. AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Akshat Choube、Mohsen Sharifi Renani、Meysam Ghaffari、Junda Wang、Varun Mishra 等（共 6 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-01T18:12:05Z |
| **关键词** | `Multi-Agent` · `RAG` · `Workflow` |
| **原文链接** | [http://arxiv.org/abs/2612.02354v1](http://arxiv.org/abs/2612.02354v1) |

**📝 摘要概括：**

> 自主式后训练有可能减少将基础模型适配到专门临床任务所需的人工工作量，但它必须在医疗保健领域常见的实际部署限制下运行，包括受限的互联网访问、对开源工具的依赖、固定的计算预算以及对可重复实验的需求。我们推出了AutoCon，这是一个用于自主式后训练的多智能体框架，它将……

</details>

<details>
<summary><b>8. Autonomous formalisation of finite-dimensional quantum mechanics grounded in axiomatic foundations</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Weichen Winston Yin、Jacob M. Taylor、Dirk R. Englund、Frank H. L. Koppens |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS、NTU |
| **发布时间** | 2026-12-01T18:11:44Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.02353v1](http://arxiv.org/abs/2612.02353v1) |

**📝 摘要概括：**

> 在证明助手中进行形式化可以使数学具有机器检查的严谨性，而人工智能（AI）现在正在大规模地执行这种自动形式化。物理学在这方面的进展要小得多，尽管可以说物理学可以从中受益更多。该系统可应用于以形式公理为核心的任何物理学领域。

</details>

<details>
<summary><b>9. When Does Feedback Help? Evaluating Feedback for Iterative Refinement in Coding Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Amin Banayeeanzade、Mengxuan Hu、Qingchuan Yang、Faisal Hamman、Zhiqi Huang 等（共 7 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-01T17:48:46Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.02313v1](http://arxiv.org/abs/2612.02313v1) |

**📝 摘要概括：**

> 人工智能领域的最新进展日益依赖于在测试时利用环境反馈来迭代优化其响应的智能体。然而，哪种类型的反馈最能有效地使智能体做出超出其现有能力范围的发现，这一点仍不清楚。这些发现揭示了顺序优化的幻觉：对于难题，迭代优化主要有助于智能体从不佳的初始生成中恢复并接近……

</details>

<details>
<summary><b>10. Velocity Re-estimation Amplifies Motion Forecasting Errors under Tracking Noise</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shaoyue Feng、Menglu Wang、Xinyu Chen、HanQin Cai |
| **所属机构** | （详见原文） |
| **顶级机构标签** | HIT、CAS |
| **发布时间** | 2026-12-01T17:45:48Z |
| **关键词** | `Benchmark` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.02303v1](http://arxiv.org/abs/2612.02303v1) |

**📝 摘要概括：**

> 运动预测基准通常使用离线精炼的代理历史记录，而已部署的系统则依赖于在线跟踪。我们使用Waymo开放运动数据集上的运动变换器（MTR），研究了速度重新估算如何放大运动预测中的跟踪误差。它将默认严重程度下的 mAP 从 0.087 提高到 0.163，将所选评估严重程度下的平均 mAP 从 0.196 提高到 0.230，同时与基线干净……相匹配。

</details>

<details>
<summary><b>11. WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Chenting Xu、Chuang Peng、Zilin Guo、Qiang Lin、Yichen Liu 等（共 11 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-01T17:43:32Z |
| **关键词** | `RAG` · `Benchmark` · `Evaluation` · `Fine-tuning` |
| **原文链接** | [http://arxiv.org/abs/2612.02298v1](http://arxiv.org/abs/2612.02298v1) |

**📝 摘要概括：**

> 长视野浏览器任务要求代理在多个网站上收集实时证据，在多个步骤之间传递中间值，并合成结构化工件。然而，智能体可能会依赖参数知识而非页面内容，从而产生看似合理但缺乏支持的结果。仅使用 733 个经过验证的 WebRelay 轨迹对 Qwen3.5-9B 和 Qwen3.5-27B 进行微调，将严格成功率从 10.3% 和 14.7% 提升至 35.0% 和 57.3%，使 27B 模型……

</details>

<details>
<summary><b>12. GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Egor Cherepanov、Nikita Kachaev、Aleksandr Ermakov、Aleksei Staroverov、Anatoly Onishchenko 等（共 17 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | CAS |
| **发布时间** | 2026-12-01T17:38:20Z |
| **关键词** | `Agentic` · `Evaluation` · `Simulation` · `Robotics` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.02290v1](http://arxiv.org/abs/2612.02290v1) |

**📝 摘要概括：**

> 开发用于长时域操纵的可靠机器人控制器需要进行迭代式调试、针对具体任务的适配以及对先前获得的能力的复用。我们推出了GigaEvo-Robotics，这是一个用于自动开发、优化和重用机器人控制器的智能体进化框架。项目网站： https://gigaevo-robotics.github.io

</details>

<details>
<summary><b>13. MASTER: Medical Annotation Skills Transferred from Expert Recordings</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xinliu Zhong、Jialu Liu、Ruiying Liu、Yue Yu、Yifei Wang 等（共 9 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-01T17:37:32Z |
| **关键词** | `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.02289v1](http://arxiv.org/abs/2612.02289v1) |

**📝 摘要概括：**

> 现有的医学分割代理主要协调预训练的交互式分割模型，但无法捕捉专家的程序性标注知识，也无法将其迁移到未见过的受检者和分割任务中。为了克服这些局限性，我们推出了 MASTER，这是一个智能体框架，能够从专家录像中学习可执行的分割技能，并将这些技能迁移到未见过的分割任务中。这些结果凸显了……的潜力。

</details>

<details>
<summary><b>14. Anchor: Amortized KV-Cache Compaction for Procedural Skills</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Weixing Wang、Kexin Wang、Benjamin Bergner、Shayan Jawed、Yinghan Zhao 等（共 8 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | MIT |
| **发布时间** | 2026-12-01T17:35:34Z |
| **关键词** | `LLM Agent` · `Agentic` · `Benchmark` |
| **原文链接** | [http://arxiv.org/abs/2612.02283v1](http://arxiv.org/abs/2612.02283v1) |

**📝 摘要概括：**

> 大语言模型（LLM）代理越来越依赖于长流程技能：提示封装工具模式和调用指令，这些指令在每次请求中都会消耗大量上下文。KV缓存压缩有望通过在单次前向传递中为未见过的技能输出压缩的KV前缀来回收这一预算，但现有方法在程序性技能方面的表现不佳，导致工具调用缺失或不准确。在4倍压缩的情况下，ANCHOR分别恢复了65.1%和58.9%的f…

</details>

<details>
<summary><b>15. Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Luxin Xu、Zhiqiu Zhang、Song Dai、Futing Wang、Yingpeng Ma 等（共 17 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-01T15:48:20Z |
| **关键词** | `Multi-Agent` · `Agentic` · `Planning` · `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.02084v1](http://arxiv.org/abs/2612.02084v1) |

**📝 摘要概括：**

> 日常生活和科研工作的助手必须与用户实时互动，同时执行的任务可能需要比对话式回应长得多的时间。我们推出了 Sage-Interaction，这是一种交互全能模型，通过异步后台执行将全双工通信与代理任务委派相结合。在代理任务方面，它在日常委派任务上实现了最先进的委派F1得分，语音响应时间为……

</details>

<details>
<summary><b>16. SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Lijie Yang、Tri Dao、Ravi Netravali、Rajarshi Saha、Muhammed Fatih Balın |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-01T15:32:00Z |
| **关键词** | `Agentic` · `Reasoning` · `Retrieval` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.02036v1](http://arxiv.org/abs/2612.02036v1) |

**📝 摘要概括：**

> 长上下文推理和代理工作负载使键值（KV）缓存成为大语言模型（LLM）服务的主要成本：它在每个解码步骤中都会被重新读取，并随着每个生成令牌的增加而增长，从而限制了解码速度和并发性。只有在兼具高品质、低内存占用和快速服务的情况下，压缩才会有成效，但现有的量化方法至少会牺牲其中一项：它们需要离线校准，在低位宽下会损失精度……

</details>

<details>
<summary><b>17. AI Coding Agents and Web Accessibility: Keyboard and Screen-Reader Access to Public-Benefit Forms</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shirshak Jung Thapa |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-01T15:28:16Z |
| **关键词** | — |
| **原文链接** | [http://arxiv.org/abs/2612.02028v1](http://arxiv.org/abs/2612.02028v1) |

**📝 摘要概括：**

> 网页表单可能通过无障碍扫描，但仍然无法通过键盘完成。我们询问了以下问题：AI 编码代理的代码更改是否会破坏公益申请表的键盘填写功能，以及项目自身的检查和无障碍扫描器是否会发现这一点。在这些应用程序中，人工智能的更改保留了键盘访问功能，但我们植入的此类缺陷却通过了我们运行的每个项目检查。

</details>

<details>
<summary><b>18. KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Lin Zhu、Jiahao Hui、Junxiu Chen、Xining Ran、Qiujia Ji 等（共 15 人） |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-01T14:44:01Z |
| **关键词** | `RAG` · `Evaluation` · `Memory` |
| **原文链接** | [http://arxiv.org/abs/2612.01942v1](http://arxiv.org/abs/2612.01942v1) |

**📝 摘要概括：**

> 广告、推荐和商业代理需要可重复使用的用户理解，但隐式用户行为存在噪声且零散不一。终身用户记忆将这种行为提炼为可追溯的事实，并将其逐步聚合为结构化记忆对象。这些结果支持在具有密集奖励且没有自然阶段边界的情况下，对长时程记忆构建进行结构化信用分配。

</details>

<details>
<summary><b>19. Evaluating Code Slop in Long-Horizon Coding Agents</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shubham Gandhi、Shyam Agarwal、Nachiket Kotalwar、Atharva Naik |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-01T14:33:01Z |
| **关键词** | `Evaluation` |
| **原文链接** | [http://arxiv.org/abs/2612.01914v1](http://arxiv.org/abs/2612.01914v1) |

**📝 摘要概括：**

> 编码代理评估通常衡量的是代理是否解决了任务，而忽略了代理留给人类审查和维护的代码。我们将超出任务要求的多余代码量、控制流复杂性和可维护性债务称为代码冗余，并将其作为三个静态分析指标中由轨迹引起的变更来加以量化。因此，我们认为，应根据编码代理工作成果的可维护性以及……来评估编码代理。

</details>

<details>
<summary><b>20. PickPack: Scaling Context Extension To Millions Of Tokens With Sparse Attention</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Kumar Krishna Agrawal、Vihaan Thaker、Keshaw Ranjan、Prithvi Dixit、Aditya Desai |
| **所属机构** | （详见原文） |
| **顶级机构标签** | TRI |
| **发布时间** | 2026-12-01T14:25:23Z |
| **关键词** | `Multi-Agent` · `Agentic` |
| **原文链接** | [http://arxiv.org/abs/2612.01902v1](http://arxiv.org/abs/2612.01902v1) |

**📝 摘要概括：**

> 由于应用范围日益广泛，使用人工智能进行长上下文处理和长篇幅生成正变得越来越普遍，特别是在向代理工作负载过渡的过程中。Agent 的生命周期较长，会持续生成和消耗 token 流，并且其后续响应基于整个交互历史；多 Agent 系统可以进一步增加 token 量。与发布 Qwen2.5、Qwen3.5 和 Q… 的方案相比……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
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
| 2026-10-21 | 20 篇 | [2026-10-21.md](daily/2026-10-21.md) |
| 2026-10-20 | 0 篇 | [2026-10-20.md](daily/2026-10-20.md) |
| 2026-10-18 | 0 篇 | [2026-10-18.md](daily/2026-10-18.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot DailyFindings](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-02 17:15 UTC*
