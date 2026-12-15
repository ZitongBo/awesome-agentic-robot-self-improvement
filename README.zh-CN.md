<div align="center">

# Awesome Robot-Use Agents (RUA) & Agentic Self-Improvement [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

**人工审核的双轨清单：一轨收录驱动物理机器人的 robot-use agent，另一轨按能力分级收录具身自我改进系统。**

[English](./README.md) · **中文**

> **轨道 1 — Robot-Use Agents (RUA)：** 前沿 MLLM/VLM 作为智能体，通过 Code-as-Policy、工具调用或 VLM+VLA/WAM 混合 harness 驱动物理机器人；作为能力参考归档，多数为固定 harness / 冻结权重、无留存改进闭环，不评 L 级。
> **轨道 2 — RSI / 自我改进：** 系统从自身交互经验出发改变自身（策略 / 记忆 / 技能 / harness / 诊断机制），按下列准则归入 **L1–L4**。
> **交叉收录：** 同时留存并演化工具/技能/playbook 的 RUA 工作进入两轨；其 L1–L4 等级按 RSI 判据评定。纯离线训练、无自我改进的端到端 VLA/WAM 不在 RSI 轨范围内。

![Scope](https://img.shields.io/badge/scope-robot--use--agent%20%2F%20self--improvement%20%2F%20physical--AI-blue?style=flat-square)
![Grading](https://img.shields.io/badge/grading-L1%E2%80%93L4%20by%20executable--action%20delta-f97316?style=flat-square)
![Verified](https://img.shields.io/badge/entries-arXiv%20verified-2ea44f?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)

**25** 篇核心 RUA 工作 ｜ **6** 篇邻近路线边界对照  ·  **56** 项 agentic 自我改进工作（L1 · 8 ｜ L1–L2 · 1 ｜ L2 · 20 ｜ L3 · 24 ｜ L4 · 1 + 2 项触及下沿）  ·  **5** 个 RSI 审计基准  ·  **16** 篇 survey  ·  2 项软件域对照

**RUA 轨：** [RUA 归档](#轨道-1--robot-use-agentsrua参考归档) · [RUA 笔记](./notes/README.md) · [基准与结果](./BENCHMARKS.md)  ·  **RSI 轨：** [判级口径](#track-2--rsi-判级口径一句话决策) · [L1–L4 清单](#清单) · [按改进对象索引](#按改进对象索引正交视图) · [逐篇详表](./PAPERS.md) · [分级说明](./CLASSIFICATION.md)
- **[SURVEY.md](./SURVEY.md)**（待撰写）— 完整的机制分级综述文章（12 节）：历史脉络、L1–L4 判据、系统解剖（软件改进机制 ⊕ 具身底座）、真伪验证、使能技术缺口、物理 L4/L5 结论，含两张图。
- **SURVEY.zh-CN.md**（待撰写）— 上述综述的中文版。
- **[OPEN_SOURCE.md](./OPEN_SOURCE.md)**（待撰写）— 逐工作开源情况（全开源 FULL / 部分 PARTIAL / 未开源 NONE），仅计作者官方发布，附证据。
- **[BENCHMARKS.md](./BENCHMARKS.md)** — 各方法报告的 benchmark 结果，按 benchmark 分组（LIBERO / RoboCasa / 单基准），附显著的"不可比"提醒；是阅读辅助、非排行榜。

</div>

| RUA 轨（参考归档，不评 L 级） | | | RSI 轨（L1–L4 分级） |
|---|---|---|---|
| 🤖 **[RUA 笔记](./notes/README.md)**<br/>逐篇：骨干模型、接口、结果 | 📊 **[基准结果](./BENCHMARKS.md)**<br/>逐工作基准、指标、头条结果 | 🔎 **[逐篇详表](./PAPERS.md)**<br/>判级+理由 | 🧭 **[判级口径](#track-2--rsi-判级口径一句话决策)**<br/>一句话决策 |
| 🗂️ **[按级别](#清单)**<br/>L1 · L2 · L3 · L4 | 🎯 **[按改进对象](#按改进对象索引正交视图)**<br/>想改哪一层 | 📑 **[分级说明](./CLASSIFICATION.md)**<br/>判级重新推导 | 🤝 **[贡献](./CONTRIBUTING.md)**<br/>收录标准 |

---

## 这是什么

本清单刻意分成两条轨：一条记录**机器人智能体怎么搭建、表现如何**，另一条分级评估**一个具身系统在多大程度上改变了自身**。

### 轨道 1 · Robot-Use Agents (RUA)

前沿 MLLM/VLM 作为智能体驱动物理机器人——写可执行策略代码（Code-as-Policy）、调用感知/原子动作工具，或跑 VLM+VLA/WAM 混合 harness。这些作为**能力参考**归档：骨干模型、接口、报告的基准结果。多数 RUA 系统是固定 harness、冻结权重，没有留存改进的闭环，因此**不评 L 级**。逐篇笔记见 [`notes/`](./notes/README.md)；基准结果汇总在 [`BENCHMARKS.md`](./BENCHMARKS.md)。

### 轨道 2 · 具身自我改进 (RSI)

一张**人工审核、按能力分级**的具身自我改进工作地图。每一项都已核到一手出处（arXiv / 会议），并按一条单一、可判定、无灰带的判据归入 **L1–L4**。目标：让从业者一眼看清**一个系统的自我改进到底强在哪一级**，而不是被"self-evolving / RSI"这类自称干扰。

**收录规则——改进的决定权必须在一个 agent 手里。** 改进者应当是一个在自己观测上闭环的 agent：它诊断、决定改什么、并产出这个改动（代码、工具、技能、记忆、prompt，或一个训练决策）。改动**只经由优化器落进权重**、没有任何 agent 决定*改什么*的（RL 自训练、在线微调、世界模型联合训练），**不在收录范围**——哪怕它看起来很像自我改进。这条规则把清单锚在 agentic 自我改进上（也正是仓库名的意思），排除纯 continual-learning 那条线。agent 决定、再把执行交给优化器的工作是收录的（见下方 FIND、ESI）。

### 两轨边界

同时留存并演化工具/技能/playbook 的 RUA 工作进入 L1–L4 表，等级按"新增可执行单元"判据评定；无留存改进闭环的纯 RUA harness 只留在 RUA 轨。纯离线训练、无自我改进的端到端 VLA/WAM 不在 RSI 轨。

## 轨道 1 · Robot-Use Agents（RUA）参考归档

前沿 MLLM/VLM 作为智能体，通过 Code-as-Policy、工具调用或 VLM+VLA/WAM 混合 harness 驱动物理机器人。这些作为**能力参考**归档：多数为固定 harness / 冻结权重、无部署后改进闭环，因此不评 L 级。25 篇核心工作 + 6 篇边界对照，按研究问题分五组：

- **A. 闭源前沿模型 + 固定 harness** — Reins · CARIO · ANCHOR · EVA · LEAP · Compass · Obs-Guided Coordination · HexaShell · Emerge-ICL
- **B. 开源权重 / 可重训 RUA** — Uni-Robot-Agent · ORA · PyRUA-Coder 1.0 · Emerge-Harness · Fast-RUA
- **C. Harness / 工具自动构造** — Harness² · URAI · Kinex · MAESTRO
- **D. 大规模诊断与基准** — X-Harness · JustRUA · EBench · Astranomy · Embo-Harness · ToaSt · Trajectory Diagnosis
- **E. 邻近路线（仅作边界）** — [RoboLive](./notes/boundary/robolive.md) · [EmboEagle](./notes/boundary/emboeagle.md) · [Cairn](./notes/boundary/cairn.md) · [RobotUse](./notes/boundary/robotuse.md) · [VLA cross-embodiment](./notes/boundary/vla-cross-embodiment.md) · [Praxis-1](./notes/boundary/praxis-1.md)

逐篇完整表（骨干、接口、环境、基准、头条结果、笔记链接）见 [`notes/README.md`](./notes/README.md)。

### 维度 1 · 动作权限：一个「动作」是什么

轨道 2 判的是*一个系统改了自己多少*。本轨问的是另一个问题——**智能体怎么碰到机器人**——因为这正是全档结果的实际预测变量：一个动作是什么、谁把它解析成运动、谁闭合回路。

| 权限 | 一个动作是…… | 谁闭合回路 | 这个契约的代价 | 工作 |
|---|---|---|---|---|
| **S · 选技能** | 从固定技能/策略集合里挑一个，不写新东西 | 被选中技能自己的回路 | 每个技能都得有人训练并服务 | Emerge-Harness（技能专属 VLA 专家）｜仅边界：EmboEagle |
| **T · 调工具** | 一次带 schema 的调用，返回可测量的结果 | 智能体，调用之间 | 要写工具 schema，要一个逐动作校验的 supervisor | Reins · ANCHOR · Uni-Robot-Agent · ORA · Embo-Harness · Fast-RUA（3D 感知工具） |
| **C · 写代码** | 一段可执行程序，自己组合感知、规划与控制 | 智能体，在它写出的程序里 | 得有基元可组合 | CARIO · LEAP · Compass · Obs-Guided Coordination · Harness² · URAI · Kinex · MAESTRO |
| **P · 发位姿** | 一个末端位姿或动作 chunk，由 IK 解析 | 智能体，每一轮 | 按步付费，付的是 agent 轮次与 token | EVA · Emerge-ICL（路径预检 + 几何覆盖） |
| **D · 打原生栈** | 对着机器人自带 API/CLI 写代码（ROS 2、厂商 SDK） | 智能体，在机器人上跑的代码里 | 免费——机器人本来就带这个接口 | HexaShell · PyRUA-Coder |

*RoboAgentLab*（[arXiv:2611.39431](https://arxiv.org/abs/2611.39431)）把同一件事形式化为「动作权限（固定执行器 / 工具编排 / 代码合成）× 观测网格（原始传感器 / 提供的感知工具 / 特权状态）」。上面的 S–D 就是它的动作轴，从机器人一侧读，把「发位姿」和「原生栈」单独拆出来，因为这两档在实际系统里行为差异很大。

### 维度 2–6：这份档还在哪些维度上分化

| 维度 | 取值 | 它决定什么 | 25 篇核心工作的分布 |
|---|---|---|---|
| **观测通道** | 仅原始 RGB(-D) / 提供的感知工具（标定深度、三角化、触觉转文本）/ 特权仿真状态 | 感知缺口有多少得靠智能体自己推理补 | 几乎都提供感知工具；仅原始通道的是 EVA；ToaSt 加了触觉通道 |
| **骨干与学习** | 闭源冻结 / 开源冻结 / 开源后训练（仿真 RL）/ 直接调用策略模型 | 天花板在哪，以及增益是否有任何部分进了权重 | 闭源 19 ｜ 开源冻结 2 ｜ 开源后训练 2 ｜ 未披露 2（Emerge-ICL、Emerge-Harness）⚠️ |
| **任务类型** | 操作 / 移动操作 / 导航 / 混合 | 结论能迁到哪种物理形态 | 操作 17 ｜ 另含移动操作 3 ｜ 另含导航 1 ｜ 混合 4 ｜ ⚠️ 1（Fast-RUA，摘要级）（类别有重叠） |
| **验证环境** | 仅仿真 / 仅真机 / 两者都有 | 主张有多少是物理落地的 | 两者 12 ｜ 仅仿真 11 ｜ 仅真机 2 |
| **与轨道 2 的关系** | 无 / L1 / L2 / L3 / 离线训练 | 同一个系统是否也留存了改进 | 无 8 ｜ L1 7 ｜ L2 6 ｜ L3 2 ｜ 离线 2 |

前两维描述**系统长什么样**，后三维描述**证据有多硬**。前两维全绿、后三维很薄，是这份档里最常见的形态——也正是下面那条边界规则存在的理由。

### 25 篇核心工作的分类表

| 工作 | 权限 | 骨干与学习 | 任务类型 | 验证环境 | 与轨道 2 的关系 |
|---|---|---|---|---|---|
| Reins | T | 闭源冻结（GPT-6.1 Sol） | 操作，真机私有 | 仅真机 | L1 |
| ANCHOR | T | 闭源，planner 可互换 | 导航 + 移动操作 | 仅仿真 | L2 |
| Uni-Robot-Agent | T（另支持 C 模式） | 开源冻结（Qwen3.8-FlashNext） | 操作 | 仿真 + 真机 | L1 |
| ORA | T | 开源冻结（DeepSeek-V4.1-Flash） | 操作 | 仅仿真 | L1 |
| Embo-Harness | T + P | 闭源冻结（Astra） | 操作 | 仿真 + 真机 | 诊断 |
| CARIO | C | 闭源 coding agent | 移动操作 | 仿真 + 真机 | L1 |
| LEAP | C | 闭源（LM 写 Lean 4） | 操作 + 混合 | 仿真 + 真机 | L2 |
| Compass | C → 门控冻结 VLA | 闭源（Astra 经 Codex CLI） | 操作，真机私有 | 仅真机 | L1/L2 边界 |
| Obs-Guided Coordination | C → 门控冻结 VLA | 闭源 | 操作 | 仅仿真 | L2 |
| Harness² | C | 闭源 coding agent | 操作 | 仿真 + 真机 | L3 ⚠️ |
| URAI | C | 闭源（GPT-6 / Claude） | 操作 | 仿真 + 真机 | L2 |
| Kinex | C | 闭源 | 操作 + 混合 | 仿真 + 真机 | L3 ⚠️ |
| MAESTRO | C | 闭源（大 VLM） | 操作 + 移动操作 | 仿真 + 真机 | L2 |
| EVA | P | 闭源 VLM 冻结 + 本地 IK | 操作 | 仿真 + 真机 | L1 |
| HexaShell | D | 闭源（Codex + Astra） | 操作 | 仿真 + 真机 | L2 |
| PyRUA-Coder | D | 开源，27B 仿真 RL 后训练 | 操作 | 仿真 + 真机 | 离线训练（不入级） |
| X-Harness | S / T / C / P 全扫 | 6 个 VLM，不动权重 | 操作 + 混合 | 仅仿真 | 诊断 |
| JustRUA | 动作接口消融 | 闭源（GPT-6） | 操作 | 仅仿真 | 诊断 |
| EBench | P vs T 受控对照 | 闭源（Astra） | 操作 | 仅仿真 | 诊断 |
| Astranomy | 三角色（direct / agentic / orchestrated） | 闭源（Astra） | 操作 | 仅仿真 | 诊断 |
| ToaSt | P + C | 闭源（Astra、Fable 5.2） | 触觉操作 | 仅仿真 | 诊断（感知工具） |
| Trajectory Diagnosis | 无——只产出报告 | 闭源冻结 | 混合（Casa365） | 仅仿真 | L4 组件 |
| Emerge-ICL | P + 监督（路径预检、几何覆盖） | 冻结 agent + VLA，未披露 ⚠️ | 操作 | 仅仿真 | L1（上下文内） |
| Emerge-Harness | S（技能请求 q=(k,l,b)） | 未披露；LoRA VLA 专家 ⚠️ | 操作 | 仿真 + 真机 | 无（自动回训飞轮，无 agent 决策） |
| Fast-RUA | T（3D 感知工具） | 开源，后训练（SFT + 仿真 RL） | ⚠️（摘要级） | 仅仿真 | 离线训练（不定级） |

6 篇边界对照刻意不放进这张表：RoboLive（隐动作路由）、EmboEagle（子任务条件化 WAM + 门控）、Cairn（轨迹先验引导冻结 VLA）、RobotUse（意图 harness）、VLA 跨本体研究、Praxis-1（策略模型，不是 agent）。收它们是因为这是 RUA 最容易被混淆的几条路线，各自笔记里都写明了边界。

### 横向阅读得到的四条

**1. 改接口比换骨干模型更能抬高分数。** 固定策略、只改它能看见什么和能做什么：JustRUA 在 RoboDojo 上从 29.7 提到 50.3（改的是 harness、动作接口、经验复用与场景几何）；X-Harness 用一套参考 harness 在 47 万次 rollout 上拿到 +42.8；ToaSt 把触觉变成代码可判读的文本，不动权重就把 code-as-policy 成功率从 73.6 抬到 85.3（Astra）、78.9 到 96.7（Fable 5.2）；Compass 靠编译出的 task field 在四个真机双臂任务上从 6.7% 做到 76.7%；Reins 在五个真机双臂任务上 88%，去掉 harness 后猜杯类任务直接全败、耗时 8×。

**2. 好 harness 能让开源权重打赢裸的闭源前沿模型。** ORA 用 DeepSeek-V4.1-Flash + ReAct harness，RoboTwin 69.2%、LIBERO-Pro 81.4%，约 $0.35/解出任务；Robo-Harness K1 把 Gemini 3.7 Flash 抬到 LIBERO-PRO 77.8%，高于 GPT-6 Astra 仅 RGB harness 的 61.1%，并把 Astra 本身抬到 88.9%；Uni-Robot-Agent 的 Qwen3.8-FlashNext 在 RoboDojo 拿 31.39，对 Astra-RoboProbe 的 28.97。骨干质量仍决定天花板，但 harness 决定这个天花板有多少够得着。

**3. 真正的瓶颈是延迟与 token 成本，不是准确率。** Astranomy 实测每次推理调用 18.56 s；PyRUA-Coder 单张 4090 上约 1 s/轮，token 比 CoT 原生的对手少 18–45×；Kinex 靠 harness 蒸馏做到墙钟 −32%、成本 −49%；EBench 发现 harness-with-policy 以低得多的 token 匹配最强裸策略，但短程任务上直接控制仍占优。

**4. 这些数字不可比，归档本身也承认。** 成功率在协议、工具集、记忆预算、成功判定器上都不同。全档唯一一处受控对照是 EBench 的「直接控制 vs harness-with-policy、共享观测协议」——它是例外而非默认。上面的数字读方向，不读幅度。

### 各基准压的是什么

| 基准 | 压什么 | 为何在本轨反复出现 |
|---|---|---|
| **RoboDojo** | 双臂、42 个任务、五个维度 | RUA 默认榜；A/C/D 组多数工作都报它 |
| **LIBERO / Pro / Plus / Shift / Mem** | 扰动轴：位置、任务、语义、长程、记忆 | 区分「成功过一次」与「场景变了还能成」 |
| **RoboTwin 2.0 / C2R** | clean→randomized、跨本体 | 测接口能不能迁移，而不只是策略 |
| **RoboCasa / 365** | 长程家务、多任务 × 多回合 | 给 harness 与技能库工作提供廉价体量 |
| **RoboLab-120** | 同一任务集上的 agentic 与 policy 两种角色 | 唯一按*角色*（direct / agentic / orchestrated）排序的榜 |
| **CaP-Bench** | code-as-policy 成功率 | B、D 两族的原生度量 |
| **BEHAVIOR-1K / OmniGibson** | 跨本体的长程**移动操作** | 本档的移动操作压力测试（CARIO、ANCHOR） |
| **EBench** | 直接控制 vs harness，同一观测协议 | 全档其他地方缺的受控消融 |

逐工作的基准、环境、指标与头条结果汇总在 [`BENCHMARKS.md`](./BENCHMARKS.md)，该文件还按任务类型（操作 / 导航 / 移动操作 / 混合）标注了每个仿真条目。

**边界规则：** 本轨记录*智能体如何搭建、表现如何*。一篇同时留存并演化工具/技能/playbook 的 RUA 工作进入下方 L1–L4 表，按"新增可执行单元"判据定级——目前 Harness²、URAI、Kinex、MAESTRO 是这样跨过来的，Trajectory Diagnosis 提供了 L4 回路所需的证据化诊断环节。

## Track 2 · RSI 判级口径（一句话决策）

> **这次自我改进之后，系统能执行的「动作/技能集合」有没有多出一个它之前执行不出来的动作？** — 没有 → **L2**；有 → **L3**。reset 后清零 → **L1**。改进「产生改进」的机制本身 → **L4**。

<details>
<summary><b>完整判据、副轴标签与图例</b>（点击展开）</summary>

**主轴**：自我改进落在系统的哪一层。

| 级别 | 判据 | 一句话 |
|:--:|---|---|
| **L1** | 改进 **reset 后清零** | 只改当前 episode 的 prompt/计划/约束；场景复位即回到起点 |
| **L2** | 持久，但**可执行动作集合不变** | 优化"**怎么用**"现有能力：记忆/文本规则/路由/纯监测 critic/已有原语重排/参数 |
| **L3** | 持久，且**新增一个之前做不出的可执行动作/技能** | 扩张"**有哪些能力**"：新抓取合成/新放置/新运动原语/新计算图节点/新符号谓词 |
| **L4** | 改进的是**产生改进的那套机制**本身 | 修改自己的诊断 / 验证 / 晋升逻辑 |

**不参与判级的副轴（仅作标签）**：验证严格度（写入即用 / 当轮 / held-out 泛化闸门）、是否触及底模权重。
**原则**：机制优先于自称；同一系统内部混有 L2 与 L3 时，只要出现任一真·新增可执行单元即归 L3，并把 L2 部分单独标注；无法核验的标 ⚠️。

**标签图例**：`🤖real` 有真机实验 ｜ `🧪sim` 仿真 ｜ `code-as-policy` 策略是 LLM/VLM 写/组合的可执行代码或技能（控制层没有学出来的 VLA）｜ `🧊frozen` 冻结核心策略模型 ｜ `🔥weights` 更新核心策略模型权重——即产生动作/决策的那个模型（可能是 VLA，也可能是 agent 调用的 LLM/VLM，取决于架构；黑箱 LLM API 只能冻结）｜ `📂open` 有代码。`🧊frozen`/`🔥weights` 仅用于有 VLA / 学出来的策略的工作；纯 `code-as-policy` 的工作没有这样的模型可冻结或更新。每条还标注**会议 + 年份**。

</details>

**当前领域状态**：前沿集中在 **L3**。物理 **L4 下沿只被一篇工作触及**——PhysEvo，其 meta-agent 在真机上跨轮**改进并复用自己的诊断工具**；但它的 Revise→Test→Select 元流程骨架固定，因此**"递归改进选择逻辑本身"的完整 physical-AI L4 仍不存在**。

## 全文精读揭示了什么

每个条目都核到一手来源，更深的工作读了全文。四条观察是人工评审能看出、而自动爬取清单写不出的：

1. **代码正在取代权重，成为自改进的载体。** 真正更新模型权重的是少数（SEES、RoboClaw、带训练的 ENPIRE）；多数系统 **冻结底层 VLA/VLM，只演化外面那层代码/技能/harness**（HarnessPAI、EmbodiedRSI、AdaHVLA、RPG、RegenHarness）。共识很清晰：robot data 贵、fine-tune 窄化泛化，而代码可诊断、可回滚、可跨任务迁移、无灾难性遗忘。
2. **一行判据经受住了全文检验。** 精读最强的那批工作后，全文复核共下调七篇（SEES、RoboClaw、Criticality-WM、AdaHVLA、Skill-Space Shooting、EmbodiRSI、RegenHarness，均为 L3→L2）、无一上调——说明"是否新增一个先前不可行的可执行动作"这一问可操作、抗自我宣传。爱用"self-evolving / RSI"大词的论文，全文一看常露出更朴素的机制（如 ETA/OpenETA 的自改进实验**零晋升**，作者自称结论是关于 control 而非 performance）。
3. **L3 拥挤，物理 L4 几乎空白。** 前沿能稳定产出新技能/新程序，但那个"产生技能的循环"本身仍是人手设计、固定不动。在真机上跨越 L3→L4——PhysEvo 只是触及下沿——是领域的下一个真问题。
4. **"诚实验证"是强论文的隐性主线。** 最好的系统把大量工程花在"不骗自己"上——区分"工具返回成功/到达位姿/agent 自称完成"与"任务真的完成"（ETA 四道晋升门、RegenHarness 的 evidence-gated commit、RPG 的跨任务 merge 门、AdaHVLA 的 behavioral-attribution 门）。本清单秉持同样精神：不只收录谁**声称**自改进，而是记录谁的机制可验证、以及在本文证据里到底落地没有。

---

## 按改进对象索引（正交视图）

主清单按**能力级别 L1–L4** 组织（"进化到多强"）。很多从业者更关心"**我想改系统的哪一层**"。下面给一个正交索引：按**改进对象**分组。同一工作可能跨多类，列在其**主要**改进对象下。

下面的矩阵按**改进对象** × **能力级别**组织——空格标示某交叉点目前公开 physical-AI 工作稀缺（潜在空白）。

### 能力级别 × 改进对象 二维速查矩阵

行=改进对象，列=能力级别；格内为代表工作。**空格 = 该交叉点目前公开 physical-AI 工作稀缺**（潜在研究空白）。

| 改进对象 \ 级别 | L1 | L2 | L3 | L4（下沿） |
|---|---|---|---|---|
| **Model & Policy** | — | Axiom-0, FIND, Compounding Physical RSI, ESI, SEES, RoboClaw, Criticality-WM, EmbodiRSI, Skill-Space Shooting | AdaRSI | — |
| **Memory & Knowledge** | — | ABot-AgentOS, ME-Brain, SafeMem, BATON | — | — |
| **Skills & Behaviors** | — | EmbodiSkill, Harness VLA | ASPIRE, RATs, RoboSkill, LRLL, Voyager, Skill-RSI, HERO | — |
| **Harness & System** | EmbodiedSkills | AdaHVLA, RegenHarness | Zetta, SHAPER, RoboHarness, GaP, RoboFoundry, HarnessPAI, CaP-X, ETA, ENPIRE, AgenticRobotics, EmbodiedRSI, RPG | — |
| **Control Interface / Observation** | Inner Monologue, DoReMi, COME-robot, CAPE, REFLECT, CycleVLA, AgentChord, Intrinsic Reward | — | PhysEvo | — |
| **Diagnostic / Meta 机制** | — | — | — | **PhysEvo（最弱）** |
| **Embodiment（形态 / 硬件）** | — | — | — | — |

> 最右列说明：**L4（下沿）**只有 PhysEvo 一个——其 meta-agent 改进自身诊断机器（刚跨过门槛）。自称"迈向 RSI"的那几篇（ENPIRE、AgenticRobotics、RegenHarness、EmbodiedRSI、RPG）够到 meta 层但改进协议本身固定，因此判为 **L3**，不在 L4。

> **两个明显空白**：① **Embodiment（本体形态自改）在各级近乎空白**——真机形态/传感器的部署后自适应仍是开放方向；② **Diagnostic/Meta 层只有 PhysEvo 以最弱形态触及**——"递归改进选择逻辑本身"的完整 physical-AI L4 仍是空白。

## 清单

## L1 — Episode 内反馈恢复（改进 reset 后清零）

> 利用视觉 / 工具报错 / 执行反馈改当前 prompt/计划/约束并重试；**reset 后回到起点，不积累、不扩能力**。是闭环纠错，不是留存式进化。

- **Inner Monologue: Embodied Reasoning through Planning with Language Models** · [arXiv:2207.05608](https://arxiv.org/abs/2207.05608) · `CoRL 2022` · `L1` `🤖real` `code-as-policy` — 把成功检测/场景描述/人类交互反馈喂回 LLM，形成"内心独白"式闭环重规划。 · [📄 笔记](notes/rsi/inner-monologue.md)
- **CAPE: Corrective Actions from Precondition Errors using LLMs** · [arXiv:2211.09935](https://arxiv.org/abs/2211.09935) · `arXiv 2022` · `L1` `🧪sim` `code-as-policy` — 前置条件出错时重新提示 LLM 抽取可执行的纠正动作。 · [📄 笔记](notes/rsi/cape.md)
- **DoReMi: Grounding LM by Detecting and Recovering from Plan-Execution Misalignment** · [arXiv:2307.00329](https://arxiv.org/abs/2307.00329) · `IROS 2024` · `L1` `🤖real` `code-as-policy` — VQA 定期检测 plan–execution 失配并即时恢复。 · [📄 笔记](notes/rsi/doremi.md)
- **REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction** · [arXiv:2306.15724](https://arxiv.org/abs/2306.15724) · `CoRL 2023` · `L1` `🤖real` `code-as-policy` — 多模态失败摘要→LLM 定位原因→纠正计划；配套 RoboFail 数据集。 · [📄 笔记](notes/rsi/reflect.md)
- **COME-robot: Closed-Loop Open-Vocabulary Mobile Manipulation with GPT-4V** · [arXiv:2404.10220](https://arxiv.org/abs/2404.10220) · `ICRA 2025` · `L1` `🤖real` `code-as-policy` — 用 GPT-4V 的闭环开放词汇移动操作框架；靠反馈迭代更新计划/从失败恢复，成功率较先前 SOTA ~+35%。 · [📄 笔记](notes/rsi/come-robot.md)
- **CycleVLA: Proactive Self-Correcting VLA via Subtask Backtracking & MBR Decoding** · [arXiv:2601.02295](https://arxiv.org/abs/2601.02295) · `arXiv 2026` · `L1` `🤖real` `📂open` — 在子任务边界预判失败、回溯并用 MBR 解码重试（推理时自纠）。 · [📄 笔记](notes/rsi/cyclevla.md)
- **AgentChord: Proactive Failure Recovery through an Agentic Task Graph** · [arXiv:2605.11951](https://arxiv.org/abs/2605.11951) · `RSS 2026` · `L1` `🤖real` `code-as-policy` `📂open` — 预建带预设恢复分支的任务图，低延迟监测触发纠正。 · [📄 笔记](notes/rsi/agentchord.md)
- **Intrinsic Robot Rewarding: Reusing VLA Representations for Autonomous Evaluation** · [arXiv:2609.17115](https://arxiv.org/abs/2609.17115) · `arXiv 2026` · `L1` `🤖real` — 复用冻结 VLA 编码器做自主评分以减少人工标注；尚未连到持久策略改进。 · [📄 笔记](notes/rsi/intrinsic-rewarding.md)
- **EmbodiedSkills: A Unified Framework for Orchestrating/Training/Deploying VLA Agents** · [arXiv:2609.01281](https://arxiv.org/abs/2609.01281) · `arXiv 2026` · `L1~L2` `🧪sim` `code-as-policy` — 固定技能接口做前置校验/结果验证；记录轨迹供可选在线适应。 · [📄 笔记](notes/rsi/embodiedskills.md)

---

## L2 — 经验留存（改进持久，但可执行动作集合不变）

> 系统"**知道得更多 / 调度得更准**"，但"**会做的动作集合不变**"。分两小类：**内容型**（改记忆/文本/声明式策略）与**权重型**（由 agent 决定改什么、优化器落进权重，且不新增可点名的新可执行动作）。没有 agent 参与的纯优化器回路，按上面的收录规则不收。

### 内容型 L2

- **Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents** · [arXiv:2607.08448](https://arxiv.org/abs/2607.08448) · `arXiv 2026` · `L2` `🧊frozen` — 冻结 VLA + 固定原语库（部署期不扩）；Task/Global Memory 存成功轨迹、成功规则与失败模型。LIBERO-Pro 82.4%。 · [📄 笔记](notes/rsi/harness-vla.md)
- **EmbodiSkill: Skill-Aware Reflection for Self-Evolving Embodied Agents** · [arXiv:2605.10332](https://arxiv.org/abs/2605.10332) · `arXiv 2026` · `L2` `🧪sim` `📂open` — 把轨迹分四类→对**文本** procedural skill 的 body/appendix 做定向编辑；不合成新可执行技能。ALFWorld 93.28%。 · [📄 笔记](notes/rsi/embodiskill.md)
- **ABot-AgentOS: A General Robotic Agent OS with Lifelong Multi-modal Memory** · [arXiv:2607.10350](https://arxiv.org/abs/2607.10350) · `arXiv 2026` · `L2`（边界样本）`🤖real` — failure-driven loop 把诊断出的记忆失败转成**声明式 JSON-DSL** evo-asset，经 split-wise held-out 闸控晋升；明确**不执行生成代码**，只改内容管线。 · [📄 笔记](notes/rsi/abot-agentos.md)
- **ABot-Claw: Persistent, Cooperative, and Self-Evolving Robotic Agents** · [arXiv:2604.10096](https://arxiv.org/abs/2604.10096) · `arXiv 2026` · `L2` `🤖real` `📂open` — 能力驱动多机调度 + 跨本体多模态记忆 + critic 反馈。 · [📄 笔记](notes/rsi/abot-claw.md)
- **ME-Brain-1.0: Memory, Cognition and Action for Evolving Embodied Intelligence** · [arXiv:2609.24271](https://arxiv.org/abs/2609.24271) · `arXiv 2026` · `L2` `🤖real` — 经验获取 + 分层记忆巩固 + 技能抽象，不重训。 · [📄 笔记](notes/rsi/me-brain.md)
- **SafeMem: Safe Task Planning with Long-Term Graph Memory** · [arXiv:2609.08444](https://arxiv.org/abs/2609.08444) · `CoRL 2026` · `L2` `🤖real` — 增量语义图记忆 + LLM 风险预测触发保守重规划。 · [📄 笔记](notes/rsi/safemem.md)
- **SimplEvo: Review the Episodes, Refine the Lessons — Simple Memory Evolution for Embodied Agents** · [arXiv:2611.11509](https://arxiv.org/abs/2611.11509) · `arXiv 2026` · `L2` `🧪sim` — MLLM 直接控机器人，只保留自写的文本记忆（单次 demo 的任务记忆 + 每个训练 episode 后改写的工作记忆，测试时冻结）。EBench 上把 GPT-6-Astra 从 46.7% 拉到 81.7%，RoboDojo 69.63% SR——"纯记忆进化能到多少"的强基线 · [📄 笔记](./notes/rsi/simplevo.md)
- **SERA: From VLM Planners to Robotic Agents — Self-Evolving Harnesses for History-Dependent Manipulation** · [arXiv:2610.29560](https://arxiv.org/abs/2610.29560) · `arXiv 2026` · `L2` `🧪sim` `🧊frozen` — VLM 规划器 + 可编辑 harness，执行器固定；由 rollout 提议并挑选 harness 修订，专攻依赖历史的长程操作。RoboMME 44.38%→51.38% · [📄 笔记](./notes/rsi/sera.md)
- **BATON: Long-Horizon Manipulation via Agentic Subtask Exploration & Transition-aware Memory** · [arXiv:2608.16889](https://arxiv.org/abs/2608.16889) · `arXiv 2026` · `L2` `code-as-policy` `🤖real｜🧪sim` — 冻结 VLA，把可复用子任务解存入语言记忆；无参数更新。 · [📄 笔记](notes/rsi/baton.md)

### 权重型 L2（agent 决定改什么，优化器落进权重，且不新增可执行动作）

- **Axiom-0: Hierarchical Self-Refinement for Vision-Language-Action Policies** · [arXiv:2610.14155](https://arxiv.org/abs/2610.14155) · `arXiv 2026` · `L2` `🤖real` `🔥weights` — VLM 内部表征精修（IVRR）+ 递归的 VLM-动作接口精修（VAIR），只是把已有策略用得更好，不新增可执行动作。RoboCasa365 62.32%。 · [📄 笔记](notes/rsi/axiom-0.md)
- **FIND: Find Something You Can't Do — Agentic Real-World RL for Self-Improving VLA Models** · [arXiv:2609.32069](https://arxiv.org/abs/2609.32069) · `arXiv 2026` · `L2` `🤖real` `🔥weights` — VLM agent 按场景从预定义任务库里挑"可行但成功率低"的任务，用前后视图判成败，在冻结 π0.5 上训残差 RL。真机 8 任务 55%→71.9%；6 小时 456 个自主 episode、仅 30 次人工恢复 · [📄 笔记](./notes/rsi/find.md)
- **Compounding Physical RSI: Turning Execution Failure into Inherited Capability** · [arXiv:2611.06654](https://arxiv.org/abs/2611.06654) · `arXiv 2026` · `L2` `🧪sim` `🔥weights` — 把失败追到"哪一段崩的"，用行为正则离线 RL 局部精修，再在新旧权重间插值防遗忘。自称 RSI，实际是改进已有任务。RoboDojo-Sim 42 任务 score 26.15、约 20% SR · [📄 笔记](./notes/rsi/compounding-rsi.md)
- **ESI: An Embodied Self-Improvement Flywheel for LLM-VLA Agents** · [arXiv:2611.18176](https://arxiv.org/abs/2611.18176) · `arXiv 2026` · `L2`（贴近 L3 边界）`🧪sim` `🔥weights` — prompt、共享技能接口、VLA 参数三处一起精修，LLM 的纠正同时当"恢复"和"交接"的监督。RoboDojo 10 任务 score 62.03、49.41% SR · [📄 笔记](./notes/rsi/esi.md)
- **SEES: Self-Evolving Embodied System via Failure-Guided VLA Policy Adaptation** · [arXiv:2609.32698](https://arxiv.org/abs/2609.32698) · `arXiv 2026` · `L3`（偏权重）`🧪sim` `🔥weights` — 对重复失败的原子技能在仿真重建→在线 RL 更新共享 VLA adapter。 · [📄 笔记](notes/rsi/sees.md)
- **RoboClaw: Agentic Framework for Scalable Long-Horizon Robotic Tasks** · [arXiv:2603.11558](https://arxiv.org/abs/2603.11558) · `arXiv 2026` · `L3`（偏权重）`🤖real` `📂open` — 正逆配对自重置采集 + 真机上迭代策略精炼。 · [📄 笔记](notes/rsi/roboclaw.md)
- **Policy-Level RSI with a Criticality World Model** · [arXiv:2607.28251](https://arxiv.org/abs/2607.28251) · `arXiv 2026` · `L3`（偏权重）`🤖real｜🧪sim` `🔥weights` — 用执行结果训临界性世界模型，其风险分指导场景采集→重训专精策略；五个具身域失败率降 59–67%（移动/操作）与 8–25%（VLA）。 · [📄 笔记](notes/rsi/criticality-wm.md)

- **EmbodiRSI: Recursive Self-Improvement for Data-Efficient Robot Adaptation** · [arXiv:2609.38905](https://arxiv.org/abs/2609.38905) · `arXiv 2026` · `L2` (权重型) `🤖real｜🧪sim` — real-to-sim-to-real：从部署场景建专属仿真，用执行反馈引导"纠错轨迹生成 + 定向采数据"；每子任务仅 10 条真机轨迹就达 83.1% 真机成功率（vs 200 条真机演示的 75.0%）。agent 决定采什么经验，但学习配方固定、改进落在策略权重里。 · [📄 笔记](notes/rsi/embodirsi.md)
- **Skill-Space Shooting for Autonomous Robot Policy Improvement** · [arXiv:2609.38178](https://arxiv.org/abs/2609.38178) · `arXiv 2026` · `L2` (权重型) `🤖real` `code-as-policy` — 在**固定的、人教的技能空间**里找纠正，把验收通过的修补段转成策略训练信号（DAgger 式）跨任务共享；技能库本身不增长。 · [📄 笔记](notes/rsi/skill-space-shooting.md)

### 协调代码 / 配置型 L2（agent 修订协调代码或 harness 配置，动作集不变）
- **AdaHVLA: Adaptive Harnesses for Long-Horizon VLA Execution** · [arXiv:2609.29204](https://arxiv.org/abs/2609.29204) · `arXiv 2026` · `L2` (协调代码) `🤖real` `code-as-policy` `🧊frozen` — 多 agent 做**代码级 harness 修订**，保留 hypothesis-revision-效果图；补丁只修订四类固定协调决策（喂什么观测 / 何时推进 / 怎么纠偏 / 算不算完成），不新增可调用单元。 · [📄 笔记](notes/rsi/adahvla.md)
- **RegenHarness: Robot Agent Harness with Evidence-Gated Recursive Self-Improvement** · [arXiv:2609.27612](https://arxiv.org/abs/2609.27612) · `arXiv 2026` · `L2` (配置型) `🤖real` `code-as-policy` — 修订 task template/routing/recovery 这层 **harness 配置**，技能提供者集合固定；自称 recursive 但未证"改进改进"这一步。 · [📄 笔记](notes/rsi/regenharness.md)

---

## L3 — Agent 主导的能力扩张（新增一个之前做不出的可执行动作）

> 自我改进**往系统里加了至少一个之前执行不出来的可执行单元**（新技能/新抓取合成/新放置/新运动原语/新计算图节点/新符号谓词）。多数保持底层策略冻结。**当前 physical AI 的真实前沿。**

- **ASPIRE: Agentic Skills Discovery for Robotics**（NVIDIA GEAR）· [arXiv:2607.00272](https://arxiv.org/abs/2607.00272) · `arXiv 2026` · `L3` `🤖real` `📂open` — 从 per-primitive trace 诊断→写/修 code-as-policy→蒸馏成**新可复用技能**入库（如 Multi-Angle Approach）；LIBERO-90 → LIBERO-Pro Long **zero-shot 31% vs 4%**。 · [📄 笔记](notes/rsi/aspire.md)
- **Zetta: Closed-Loop Embodied Harness for Self-Evolving Physical Intelligence** · [arXiv:2608.16590](https://arxiv.org/abs/2608.16590) · `arXiv 2026` · `L3`（含 L2 调度）`🧪sim` `🧊frozen` `📂open` — 在线演化 code critic/recovery/tool；合成 **GraspGen 重抓 / CAP 稳定放置 / 阻抗控制**（"beyond the base VLA's capabilities"）；LIBERO-Pro 34.5%→90.8%，11.1× 加速。 · [📄 笔记](notes/rsi/zetta.md)
- **SHAPER: Self-Evolving Embodied Agents via Skill-Harness Evolution** · [arXiv:2608.11350](https://arxiv.org/abs/2608.11350) · `arXiv 2026` · `L3` `🧪sim` `code-as-policy` — train-free 演化可复用技能与 context-code harness。 · [📄 笔记](notes/rsi/shaper.md)
- **RoboHarness: Memory-Driven Orchestration of Heterogeneous Robot Policies**（华为诺亚）· [arXiv:2607.18060](https://arxiv.org/abs/2607.18060) · `arXiv 2026` · `L3`（变体）`🤖real` `🔥partial weights` — PDDLLM 学**新符号谓词** + Memory-Bridge 合成**衔接动作**；SIMPACT 另调底层 grasp 位姿。LIBERO-Plus 91.9%。 · [📄 笔记](notes/rsi/roboharness.md)
- **GaP: Graph-as-Policy Multi-Agent Self-Learning Harness** · [arXiv:2607.05369](https://arxiv.org/abs/2607.05369) · `arXiv 2026` · `L3` `🤖real` `code-as-policy` `📂open` — 从模块化技能库生成**新有向计算图**（感知/规划/控制节点）；仿真自改进后上真机跑图。 · [📄 笔记](notes/rsi/gap.md)
- **RoboFoundry: System-as-Policy Evolution for Self-Learning Embodied Agents** · [arXiv:2609.32862](https://arxiv.org/abs/2609.32862) · `arXiv 2026` · `L3`（含 L2）`🤖real` `code-as-policy` — hierarchical skill 面新增原子技能/组合（`pick_and_place_sim_object`）；能力条件化 held-out 晋升。EmbodiedBench 把 GPT-5.5 提升 27.8%。 · [📄 笔记](notes/rsi/robofoundry.md)
- **RATs: Playful Agentic Robot Learning** · [arXiv:2606.19419](https://arxiv.org/abs/2606.19419) · `arXiv 2026` · `L3` `🤖real` `code-as-policy` `📂open` — 自导玩耍提任务→执行诊断 code policy→蒸馏成**持久技能库**，迁移到下游真机任务。 · [📄 笔记](notes/rsi/rats.md)
- **RoboSkill: A Skill Acquisition and Reuse Loop for Embodied Agents** · [arXiv:2609.37810](https://arxiv.org/abs/2609.37810) · `arXiv 2026` · `L3` `🤖real` `code-as-policy` — Explore-Execute-Evolve 循环**演化技能库**；LIBERO-10 首回合 +12.5~25pt。 · [📄 笔记](notes/rsi/roboskill.md)
- **CaP-X: Benchmarking and Improving Coding Agents for Robot Manipulation** · [arXiv:2603.22435](https://arxiv.org/abs/2603.22435) · `arXiv 2026` · `L3`（CaP-RL 变体动权重）`🤖real` `code-as-policy` `📂open` — CaP-Agent0 用执行反馈**合成新技能**；CaP-RL 另有权重级更新。 · [📄 笔记](notes/rsi/cap-x.md)
- **HarnessPAI: An Evolving Harness for Physical AI** · [arXiv:2609.29166](https://arxiv.org/abs/2609.29166) · `arXiv 2026` · `L3` `🧪sim` `🧊frozen` — 从执行反馈修订**可执行任务程序**并留存失败修复知识；LIBERO-PRO +61.6pt（vs pi0.5）。 · [📄 笔记](notes/rsi/harnesspai.md)
- **ETA / OpenETA: A New Agentic Paradigm for Embodied Tasks** · [arXiv:2608.03924](https://arxiv.org/abs/2608.03924) · `arXiv 2026` · `L3` `🤖real` `code-as-policy` `📂open` — Planner-Interface-World 环把交互转成**可复用技能/经验**。 · [📄 笔记](notes/rsi/eta.md)
- **LRLL: Lifelong Robot Library Learning** · [arXiv:2406.18746](https://arxiv.org/abs/2406.18746) · `ICRA 2024` · `L3` `🤖real` `code-as-policy` — 提任务→存经验→蒸馏成**可复用策略/技能**（无梯度；经 LLM 编码生成新技能）。 · [📄 笔记](notes/rsi/lrll.md)
- **Voyager: An Open-Ended Embodied Agent with LLMs**（Minecraft）· [arXiv:2305.16291](https://arxiv.org/abs/2305.16291) · `TMLR 2024` · `L3` `🧪sim` `code-as-policy` `📂open` — 自动课程 + 不断增长的可执行代码技能库 + 迭代自我验证（具身数字世界的奠基工作）。 · [📄 笔记](notes/rsi/voyager.md)
- **AdaRSI: On-Demand Recursive Self-Improvement for Embodied Agents** · [arXiv:2610.20474](https://arxiv.org/abs/2610.20474) · `arXiv 2026` · `L3`（按需动权重）`🤖real` `🔥partial weights` — coding agent 先改技能/harness，再把持久失败归因为"怎么调"还是"能不能做"，只微调仍不可靠的子步骤；在 RoboCasa365 上新增可执行子步骤（未见组合任务 4.6%→13.8%），只用全量微调 28% 的 GPU 时间。 · [📄 笔记](notes/rsi/adarsi.md)
- **Compile Once, Run Cheap（Skill-RSI）：Frozen, Portable Skills for Embodied Agents** · [arXiv:2610.25114](https://arxiv.org/abs/2610.25114) · `arXiv 2026` · `L3` `🧪sim` `code-as-policy` `📂open` — 强模型离线当"作者"写/跑/诊断/修一个技能，直到在**冻结后才抽取的布局**上通过考核，之后冻结技能纯代码运行；提出 Skill-RSI 及带防篡改账本的 compile 协议。冻结技能在新布局上 148/150 成功、无需模型。 · [📄 笔记](notes/rsi/skill-rsi.md)
- **Practice Makes Policies（HERO）：Bootstrapping Robotic Capabilities from Zero Human Demonstrations** · [arXiv:2607.26809](https://arxiv.org/abs/2607.26809) · `arXiv 2026` · `L3` `🤖real` — 零人工演示下自主演化能力：自助采集经验、积累可复用行为，并把反复出现的交互**固化成新的闭环 visuomotor 策略**，采数据与执行耦合。 · [📄 笔记](notes/rsi/hero.md)
- **PyRUA-REAL: Robot Exploration and Adaptive Learning through RSI in the Real World** · [arXiv:2611.06768](https://arxiv.org/abs/2611.06768) · `arXiv 2026` · `L3` `🤖real` `code-as-policy` `🧊frozen` — 研究员 agent + 工程师 agent 在真机双臂 Franka 上反复开发程序，留下事实、失败记录与可复用代码；最终程序不调 LLM。7/8 真机任务产出无模型程序；堆叠周期 285→156 s；RoboDojo 84.42%（种子与基线不同）；技能迁移 40.0% vs 21.3% · [📄 笔记](./notes/rsi/pyrua-real.md)
- **ReSkill: Selective Self-Improvement for Robot Manipulation** · [arXiv:2611.10510](https://arxiv.org/abs/2611.10510) · `arXiv 2026` · `L3` `🤖real` `code-as-policy` — 建物体中心任务图、定位失败节点，只改那一段（阶段组织/交接/恢复），改动须过全任务配对比较。RoboDojo 10 任务 30.0%→86.2%（开发集）；真机 62/80 · [📄 笔记](./notes/rsi/reskill.md)
- **TinyAstral: Transferring Self-Evolving Harnesses to Tiny Generalist Manipulation Agents** · [arXiv:2610.41216](https://arxiv.org/abs/2610.41216) · `arXiv 2026` · `L3` `🧪sim` — 前沿 LLM 改冻结教师的 harness，每次编辑过配对统计检验；收敛后蒸馏进 4B 学生。RoboTwin 33.4%→63.6%，学生 62.8% · [📄 笔记](./notes/rsi/tinyastral.md)
- **EmbodiedEvo: Self-Evolving Coding Agent for Physical Intelligence** · [arXiv:2610.18867](https://arxiv.org/abs/2610.18867) · `arXiv 2026` · `L3` `🧪sim` `code-as-policy` `📂open` — 每个任务在单个 playground 场景上把物理反馈蒸馏成可复用代码技能与诊断经验，随后冻结去未见场景。低层抓取可调 π0.5 · [📄 笔记](./notes/rsi/embodiedevo.md)

---

## L4 — RSI（改进"产生改进的机制"本身）

> 系统不仅改进自身能力，还**改进产生这些改进的那套诊断/验证/晋升机制本身**。**physical AI 仅被最弱触及，尚无成熟实例。**

- **PhysEvo: Astra Can Act, Let It** · [arXiv:2610.08995](https://arxiv.org/abs/2610.08995) · `arXiv 2026` · **`L3` + 首个触及 `L4` 下沿（physical）** · `🤖real` `🧊frozen` — 单一冻结模型兼 task-agent 与 meta-agent 两角色。L3：关节级控制 / 主动+回溯观察工具 / 可复用技能。**L4 要害**：meta-agent **改进并复用自己的诊断工具**（"inherits a way to improve, not only a way to act"）。**仍是最弱实例**：Revise→Test→Select 元流程骨架固定，改的是诊断工具而非选择逻辑。RoboDojo 62% SR；真机 84% SR。 · [📄 笔记](notes/rsi/physevo.md)
- **RPSI-Nav: Improve How You Improve — Recursive Policy Self-Improvement for Zero-Shot Open-Vocabulary Multi-Object Navigation** · [arXiv:2611.23774](https://arxiv.org/abs/2611.23774) · `arXiv 2026` · **`L4`** `🤖real`（定性）`🧪sim` `🧊frozen` — 同时保留导航程序与改进程序（诊断、主动取观测、修订规划），后者也被改写；直接检验"改进者是否变强"：演化 100 轮后比初始 improver 多 +2.5 SR。HM3D 54.20%→63.14% · [📄 笔记](./notes/rsi/rpsi-nav.md)
- **RoboACE: Adversarial Co-Evolution for Robot Self-Improvement** · [arXiv:2611.13034](https://arxiv.org/abs/2611.13034) · `arXiv 2026` · **`L3` + `L4` 下沿** `🧪sim` `🧊frozen` `📂open` — 课程 harness（练什么）与执行 harness 对抗交替更新，"练什么"的选择程序本身被修订，外部优化器固定。LIBERO-PRO 74.0%（+15.0 / +13.5 over π0.5），LIBERO-X 30.5% · [📄 笔记](./notes/rsi/roboace.md)

### 够到 meta 层的 L3 工作（自称"迈向 RSI"，机制上仍是 L3）

- **ENPIRE: Agentic Robot Policy Self-Improvement in the Real World** · [arXiv:2606.19980](https://arxiv.org/abs/2606.19980) · `CoRL 2026` · `L3` `🤖real` `code-as-policy` — 自动重置/验证/rollout + 演化训练基础设施与算法代码（跨机群）。 · [📄 笔记](notes/rsi/enpire.md)
- **You Don't Need To Stay in The Loop (AgenticRobotics)** · [arXiv:2608.07555](https://arxiv.org/abs/2608.07555) · `arXiv 2026` · `L3` `🧪sim` `code-as-policy` — 把 coding-agent 循环移植到机器人策略改进：LLM controller 跑证据门控、可审计晋升的 train-evaluate-improve 事务。作者明确它并不比人挑的 checkpoint 更好——价值在于让循环安全到人可以离开（误晋升 0.001/run；6/6 类篡改被抓）。 · [📄 笔记](notes/rsi/agentic-robotics.md)
- **EmbodiedRSI: Active Continual Robot Learning via Hypothesis-Guided Co-Evolution** · [arXiv:2610.10498](https://arxiv.org/abs/2610.10498) · `arXiv 2026` · `L3` `🤖real` `code-as-policy` `🧊frozen` — 自主决定下一步探索，把物理交互转成更好的代码/技能。 · [📄 笔记](notes/rsi/embodiedrsi.md)
- **RPG: Reconstruct, Practice, Go Real — Guided Self-Improvement** · [arXiv:2610.02204](https://arxiv.org/abs/2610.02204) · `arXiv 2026` · `L3` `🤖real` — 无权重更新自改；develop 新 symbolic skills + refine + 改 system prompt；22 任务 28.6%→95.0%。 · [📄 笔记](notes/rsi/rpg.md)

### 软件域 L4 对照（非 physical AI，仅供参照）

- **Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents** · [arXiv:2505.22954](https://arxiv.org/abs/2505.22954) · `arXiv 2025` · `L4（软件/编码域）` `📂open` — 自改自身代码并改进"改代码的能力"；SWE-bench 20%→50%。 · [📄 笔记](notes/rsi/darwin-godel-machine.md)
- **Hyperagents** · [arXiv:2603.19461](https://arxiv.org/abs/2603.19461) · `arXiv 2026` · `L4（仿真/软件域）` `🧪sim` `📂open` — task agent + **可编辑 meta agent**，让产生未来修改的机制自身演化；机器人证据仅为仿真奖励设计。 · [📄 笔记](notes/rsi/hyperagents.md)

---

## 🧪 Benchmarks & Datasets

### 专门审计「自改进 / 自进化能力」本身的基准

这些评测的是**"改进的能力"而非单纯任务成功**——与本清单判据直接对齐。其共同洞见：**保存的记忆或成功的最终动作本身，不证明获得了可复用能力；评测必须把真正的能力变化，与携带进来的资源、源暴露不均、重复尝试、特权状态、预算、运气分离开。**

- **MC-EvoBench: Auditing Experience-Driven Self-Improvement in Minecraft Agents** · [arXiv:2610.13829](https://arxiv.org/abs/2610.13829) · `arXiv 2026` — 受控 Minecraft 基准，19 条注册「演化链」；每个任务表示为 task-state graph，带阶段级验证器、匹配的 source/target 角色、重置的目标世界，且只允许**声明的 agent artifact** 带过去——使"迁移"度量的是习得能力而非偷带资源。其审计口径正是本清单"看机制不看自述"规则的基准化身。
- **SEAR: Self-Evolving Agentic Robotics（框架 + 基准）** · [arXiv:2610.18792](https://arxiv.org/abs/2610.18792) · `arXiv 2026` — 问了本清单同样关心的两问：*agent 是真在学习，还是只是多试几次？* 以及 *学到的东西能否迁移到新任务、新模拟器、真机？* 带控制项分离"留存经验 vs 重复尝试/熟悉任务/特权模拟器状态/更大预算/运气"；7 个前沿 LM、330 仿真 + 5 真机。agent 以 code-as-policy / agent-as-policy / auto-research（微调 VLA）三种模式运行。它还把现有自进化系统（CaP-X、ASPIRE、RATs、ENPIRE、RPG、RoboRSI…）归到一张对照表里，发现**几乎没有一个同时报告预算对齐的重启对照和空库对照**——这是"可比性断层"的具体度量。由此提炼的验证清单见 [GRADING §6](./GRADING.md#6-verifying-self-improvement-is-real-not-an-illusion)。
- **EvoNav-Bench: Benchmarking Lifelong Navigation in Evolving Environments** · [arXiv:2609.08292](https://arxiv.org/abs/2609.08292) · `arXiv 2026` — 把 GOAT-Bench 式终身导航扩展到**随时间演化的环境**（基于 ProcTHOR），暴露 agent 把过时先验观测与新观测错误融合的失败模式——这是静态基准无法揭示的。
- **Continual IL grounded? A Language-Perturbed Benchmark for Robotic Task Retention** · [arXiv:2610.00542](https://arxiv.org/abs/2610.00542) · `arXiv 2026` — 在 LIBERO 各套件上构造保义/改义指令变体，**把任务能力与语言 grounding 分离**，测持续模仿学习留存的行为是否仍跟随语言而非记住的场景线索。
- **Benchmarking World Models for Continual Learning on Compositional Tasks** · [arXiv:2609.22055](https://arxiv.org/abs/2609.22055) · `arXiv 2026` — 组合式持续学习基准，为机器人操作的世界模型**隔离"知识复用"与"学新任务"**两种能力。

### 被上述工作借用的通用评测场

- **EmbodiedMemory-Bench** · [arXiv:2609.28236](https://arxiv.org/abs/2609.28236) `📂open` — 测早期观测/交互构建的记忆是否支撑后续动作（2,554 episodes）。
- **EmbodiedGovBench** · [arXiv:2604.11174](https://arxiv.org/abs/2604.11174) — 治理向评测：能力边界、运行时漂移、恢复、升级安全、人工接管、审计完整性。
- **RoboDojo / LIBERO-Pro / RoboCasa / EmbodiedBench / RMBench** — 上述多篇工作的评测场（见各条目）。

## 📚 Surveys

- **Towards Agentic Robots: Model, Data, Environment, and Harness** · [arXiv:2610.20442](https://arxiv.org/abs/2610.20442) — 第一篇把 **harness** 与 model / data / environment 平级的全景综述（4 域 17 类）。其 harness 章逐系统的 *update mechanism* 列（"Skill-library revision"、"Registry promotion: live use untested"、"Code frozen at deployment"）正是本库"新增可执行单元"列的综述级镜像。 · [📄 笔记](notes/surveys/towards-agentic-robots.md)
- **Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches** · [arXiv:2612.01746](https://arxiv.org/abs/2612.01746) — 21 个 RUA 框架 × 5 设计维度对比。硬事实：**11/21 用基础模型判成败、仅 1 篇报判定准确率；无任何两框架共用 benchmark**——这是本库验证严格性标签的直接证据，另附一份值得照抄的对照协议。 · [📄 笔记](notes/surveys/agentic-ai-long-horizon.md)
- **Beyond the Model: A Survey of Harness Software for Embodied Agents** · [preprints.org 202611.1642](https://www.preprints.org/manuscript/202611.1642) ⚠️ 非归档 — 把具身 agent **harness** 定义为模型之外的软件层，五职责（planning / skill acquisition / memory / monitoring / **self-evolution**，最后者即 RSI 接口位）。引用须标注非归档预印本。 · [📄 笔记](notes/surveys/beyond-the-model-harness.md)
- **Envisioning Agentic Robotics: A New Era of Robotic Systems** · [arXiv:2611.18359](https://arxiv.org/abs/2611.18359) — 给 RUA 形态命名的立场 + 路线图：**Embodied System 2 = 基座模型 + embodied harness**；主张双轨评测（模型能力 ⊕ 闭环系统性能），终点是 sustained autonomy。 · [📄 笔记](notes/surveys/envisioning-agentic-robotics.md)
- **Towards Embodied Agentic AI: Review and Classification of LLM- and VLM-Driven Robot Autonomy and Interaction** · [arXiv:2508.05294](https://arxiv.org/abs/2508.05294) — 工程生态地图（ROSA / RAI / BUMBLE / OM1 / MCP 系），按集成方式四分（protocol / interface / orchestration / embedded）；Table II 的 Adaptation 列与本库"改进载体"列同构。 · [📄 笔记](notes/surveys/embodied-agentic-ai.md)
- **Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show** · [arXiv:2612.06775](https://arxiv.org/abs/2612.06775) — 与本库定位最像的 RSI 侧综述：每个 reported gain 追溯到改动工件 / 反馈来源 / 评估对照。给出本库 L4 判据所需的可操作评测协议：配对设计 Δ(B)、预算作向量、三重对照（fresh retries / 冻结修订 / 相同 logged 轨迹）。 · [📄 笔记](notes/surveys/rsi-robot-experiments.md)

- **Self-Evolving AI for Humanoids: Mechanisms, Safety, and Evaluation of Post-Deployment Self-Improvement** · [arXiv:2609.13236](https://arxiv.org/abs/2609.13236) — 人形部署后自进化综述：policy/perception/memory/workflow/body 五维，自学习→自适应→自优化→自生成四机制。 · [📄 笔记](notes/surveys/self-evolving-humanoids.md)
- **The Last AI Built by Humans: Toward Genuine Recursive Self-Improvement** · [arXiv:2609.11873](https://arxiv.org/abs/2609.11873) — 跨科学/具身/软件的 RSI 路线图，强调评估与人类控制。 · [📄 笔记](notes/surveys/last-ai.md)
- **Self-evolving Embodied AI** · [arXiv:2602.04411](https://arxiv.org/abs/2602.04411) — 记忆更新/任务切换/环境预测/本体适应/模型演化。 · [📄 笔记](notes/surveys/self-evolving-embodied-ai.md)
- **Who Improves the Robot? Toward Physical Recursive Self-Improvement** · [arXiv:2610.18842](https://arxiv.org/abs/2610.18842) — 立场 + 分类综述，提出 **L0–L5 框架**，区分 capability-level 与 meta-level 更新、within-task 与 across-task 增益，并把 **L5 保留给"经独立验证的递归增益"**。与本清单 L1–L4 判据正交互补；它同样强调对 meta 层主张的*独立验证*。 逐工作、基于全文的 L0–L5 ↔ 本库 L1–L4 对照见 CROSSWALK.md。 · [📄 笔记](notes/surveys/who-improves-the-robot.md)
- **Recursive Self-Improvement in Physical AI: Mechanisms, Evidence, and Evaluation** · [arXiv:2610.38266](https://arxiv.org/abs/2610.38266) — 从"持久能力"与"其改进过程"的关系综述 physical AI，区分 learner 更新与 improver。提出 **L0–L3 分级**（任务内适应 → 持久能力增益 → 继承的流程修订 → 经验证的 improver 增益），并给出把"用经验"与"采经验"分开的 common-data / 交互对照。又一套独立的 physical-AI 分级；见 CROSSWALK.md。 · [📄 笔记](notes/surveys/rsi-physical-ai.md)
- **Weights or Skills? A Survey of Robot-Learning Techniques: from Action-Predicting Weights to Robots that Write their Own Skills** · [arXiv:2608.01851](https://arxiv.org/abs/2608.01851) — 上面第 1 条全文发现的综述级佐证：领域正从权重级动作预测，转向能自己编写并复用可执行技能的 agent。 · [📄 笔记](notes/surveys/weights-or-skills.md)
- **A Comprehensive Survey of Self-Evolving AI Agents** · [arXiv:2508.07407](https://arxiv.org/abs/2508.07407) — 软件侧自进化全景（对照用）。 · [📄 笔记](notes/surveys/comprehensive-self-evolving-agents.md)
- **A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve** · [arXiv:2507.21046](https://arxiv.org/abs/2507.21046) · `TMLR 2026` — 软件侧最系统的分类综述，沿四轴组织自进化（*evolve 什么*：模型/记忆/工具/工作流；*何时*；*如何*；*在哪*）。用来定位一个物理系统的改进回路究竟改在哪一层。 · [📄 笔记](notes/surveys/what-when-how-where.md)
- **From Sliding Windows to Self-evolving Lifelong Memory: VLA Memory Paradigms for Long-Horizon Robotics** · [arXiv:2610.23319](https://arxiv.org/abs/2610.23319) · `arXiv 2026` — VLA 专门的记忆分类综述，按作用域与持久性分五范式 + 一前沿；从记忆视角看具身自进化，以及受限时间上下文为何阻碍经验复用。 · [📄 笔记](notes/surveys/vla-memory.md)
- **Safety in Self-Evolving Agents: A Survey** · [arXiv:2610.00093](https://arxiv.org/abs/2610.00093) · `arXiv 2026` — 安全专项：一旦经验变成*可复用 state*（权重/记忆/工具/技能/工作流），过去事件就成为未来起因，某情境下无害的内容日后可能以更强的持久性、权限或范围产生作用。本节能力向条目的治理侧补充。 · [📄 笔记](notes/surveys/safety-self-evolving.md)

## 🤖 硬件本体 / 形态自进化（相关，但不判级）

一个自然的问题是：机器人能不能进化自己的**物理身体**，而不只是软件？机器人**形态（morphology）**方向确有工作，但它落在本库判级轴之外，因此收在这里、不给 L 级。原因是方法论上的：这些系统**在仿真里搜索或 co-design 一个身体并在仿真里定稿**，新形态由**仿真任务得分**验证，任何真机环节都是离线演示、**不回传去影响形态搜索**。按本库判据——自改进须是自主、持续、且扎根于系统自身（物理）经验的——一个离线设计搜索产出的身体，不是*自进化*出来的可执行单元。这也正是 *Who Improves the Robot?* 综述所说的不满足 **physical grounding（物理落地）**：只有由"机器人行动时实际发生的结果"驱动（真实世界或物理仿真，并回传到下一轮）的改动才算数。目前没有任何被调研系统为"身体"闭合这个回路。

- **GLAMDRING** · [arXiv:2609.19452](https://arxiv.org/abs/2609.19452) · `arXiv 2026` — 在硬性速度/功率/负载/执行器包络约束下，联合综合四足形态（连杆几何 + 从电机库选执行器）与 CPG 步态控制器。全部在 **IsaacSim** 里搜索与验证；真机环节是把合成控制器跑在一台**现成 Unitree Go2** 上，且规格是**刻意设成让搜索收敛到 Go2**（并未造新身体）。作者明说这"并非完整 sim-to-real 鲁棒性研究"。
- **LACE-CRAFT** · [arXiv:2610.09283](https://arxiv.org/abs/2610.09283) · `arXiv 2026` — LLM 驱动的身体–奖励 co-design，跨形态变更时**继承上一代 actor 参数**（复用而非丢弃控制经验），在五个 Brax/MuJoCo locomotion 任务上用**固定仿真任务指标**选择。打印了一台原型四足室内走动，但打印几何与仿真不一致、细连接断裂，作者把"co-design 搜索结果的定量迁移"和"闭合 sim-to-real 回路"列为**未来工作**——物理结果并不反哺设计。
- **Morphogene** · [arXiv:2609.31329](https://arxiv.org/abs/2609.31329) · `arXiv 2026` — 一个紧凑的潜"基因"蓝图，在 limb 级联合条件化形态与控制生成；brain–body co-design 的离线联合优化表述。
- **张拉整体可重构模块机器人（Tensegrity）** · [arXiv:2608.27221](https://arxiv.org/abs/2608.27221) · `Nature Machine Intelligence 2026` — 柔顺张拉整体模块可对接、重排成**任务自适应的多机形态**。身体在硬件上确实会变，但重构是**任务驱动的规划/控制**，不是从机器人自身失败经验里进化出来的能力。
- **Recompositional Robotics（立场文）** · [arXiv:2609.37734](https://arxiv.org/abs/2609.37734) · `IROS 2026 Workshop` — 主张不止让形态、更让**能力**（跨 kino-dynamics/感知/计算/协调的联合函数）可开放集、可终身演化。是对"本体级自进化"*愿景*最接近的表述，但为立场文，无系统实现与物理增益。

> 范围说明：收录它们是因为读者确会问到 body/形态。它们**不判级**，因为其改进是一个离线的、仿真验证的设计产物，而非自主、物理落地、持续自进化出的能力。这与上面"物理完整 L4 空白"是同一片空地，只是从硬件一侧看。

### Real2Sim2Real：物理落地的使能机制，以及这个环为何闭不上

通向*物理落地*自进化最现实的路径是 **Real2Sim2Real（R2S2R）**：把当前真实场景重建成数字孪生（Real→Sim）、在其中廉价大量试错（Sim）、再部署回真机，并（理想情况下）用真机结果回传去修正孪生与下一轮（Sim→Real）。用本库的话说，R2S2R 是能让一次仿真里的改进"算作物理落地"的桥，而且它直击自进化最硬的瓶颈：真机试错太贵、太慢、不可逆，供不起自进化循环所需的试错量。*Who Improves the Robot?* 点名 HomeBody（基础模型 agent 从机器人观测 + SLAM 几何建数字孪生）为一例；LACE-CRAFT 的"网格→关节化→仿真"管线是 Real→Sim 的一例。

**它需要的关键技术：**几何重建 / 数字孪生；物体 6-DoF 位姿与关节化（关节、接触、物理属性）；系统辨识（质量、摩擦、阻尼、接触刚度——决定 sim-to-real gap 的核心）；仿真可用资产生成（URDF/碰撞/惯性）；高通量 GPU 并行仿真；域随机化；自动任务/课程/数据生成；sim-to-real 迁移（执行器建模、延迟补偿）；以及最关键的——**把真机结果持续回传去修正孪生，以及对每次改进做物理（而非仿真）验证。**

**为什么现在的自进化工作没把它用全：**大家用了前半程（重建 + 仿真里练），但没用后半程（持续 Sim→Real 回传 + 物理验证），而缺的恰恰是自进化最需要的那半。原因层层叠加：(1) 系统辨识不准，回传一个估错的参数会让下一轮在"更错的仿真"里进化——不回传反而更安全；(2) 持续闭环要很多轮，但每轮的"Real"端都撞上真机贵/慢/不可逆的瓶颈，于是闭环跑一圈就停（LACE-CRAFT 把真机回传列为未来工作）；(3) 跨 sim/real 缝的信用分配未解——真机一个失败可能是策略、建模或形态，分不清该修哪；(4) 验证一旦退回仿真分，就过不了 SEAR 的对照和 *Who Improves the Robot?* 的密封 judge / 物理落地要求；(5) 工程链条长、没有打通的开源底座，多数团队只闭合论文需要的一两环。缺的这后半，正是物理自进化"扎根、持续"的本质——这就是物理完整 L4/L5 至今空白的技术根因。

## 🔗 相关清单

- [`cocacola-lab/awesome-embodied-rsi`](https://github.com/cocacola-lab/awesome-embodied-rsi) — 按 L0–L4、按改进对象组织的精选清单。

---

## 本仓库内容

**RUA 轨**

- [`notes/`](./notes/README.md) — 逐篇 RUA 阅读笔记（骨干、接口、结果、与自改进的关系）。
- [`BENCHMARKS.md`](./BENCHMARKS.md) — 各 RUA 工作的基准、环境、指标与头条结果。

**RSI 轨**

- [`CLASSIFICATION.md`](./CLASSIFICATION.md) — **逐篇精读每篇工作后推导**出的 L1–L4 判级，边界 / 偏权重样本逐一给出判定理由。
- [`GRADING.md`](./GRADING.md) — 判级方法论：L1–L4 判据的完整定义、决策流程、以及若干工作的全文精读机制卡。
- [`PAPERS.md`](./PAPERS.md) — 逐篇详表：输入 / 演化对象 / 新增可执行单元 / 验证严格度 / 是否动底模 / 判级+理由 / 核验程度。
- [`references.bib`](./references.bib) — 全部条目的 BibTeX。
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — 两轨的收录标准与条目格式。

## 贡献

欢迎补充任一轨。RUA 条目须核到一手出处，记录骨干 / 接口 / 结果；RSI 条目还须按本清单判据定级，写明"新增的可执行单元（或无）"，并附副轴标签。详见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 维护者

由 **薄紫彤（Zitong Bo）** 维护。

- 个人主页：[zitongbo.github.io](https://zitongbo.github.io/)
- 小红书：[主页](https://www.xiaohongshu.com/user/profile/59dc1d56db2e601ae168a5bb)
- 知乎：[主页](https://www.zhihu.com/people/qian-chang-22-46/posts)

## License

[MIT](./LICENSE)。清单中论文版权归各自作者所有。
