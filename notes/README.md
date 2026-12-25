# Notes Index — one file per work

> 每篇一个文件。RUA（机器人使用型 agent）笔记在 `notes/` 根下，自我改进（RSI）笔记在 [`rsi/`](./rsi/)，边界路线在 [`boundary/`](./boundary/)，综述在 [`surveys/`](./surveys/)。
>
> 组织方式参考了几类成熟的 awesome-list：索引行 = **标题 · 日期/venue · 级别标签 · 类型标签 · 一句理由**（papers-we-love / `cocacola-lab/awesome-embodied-rsi` 的做法），笔记本体 = **固定字段头 + 五小节**（一文件一篇，便于长期增补）。两处用同一 slug 互链。

## 笔记格式（RSI 与 RUA 各自固定）

**自我改进笔记**（`rsi/`、`boundary/`）：字段头三行 —— ① arXiv / venue /（已知才写机构）；② 级别 ｜ 改进对象 ｜ 改进载体；③ 骨干 ｜ 执行环境 ｜ 核验 ｜ 开源；正文五节 —— **一句话 / 机制 / 新增的可执行单元 / 评测与数字 / 局限 · 为什么定这一级**。

**RUA 笔记**（根目录 25 篇）：字段为 路线 / 基座模型 / 动作接口 / 环境 / 开源 / Verif，正文为 动机 / 架构与机制 / 工具·接口 / 评测与结果 / 结论与局限 / 与自改进的关系。

**RUA 与自改进的关系**标记：**L1** 回合内反馈、reset 归零 ｜ **L2** 有留存但不新增可执行动作 ｜ **L3** 新增了此前不可执行的动作/技能 ｜ **L4** 改进"产生改进"的机制本身 ｜ **offline** 纯离线训练、无在线回路 ｜ **diagnostic** 诊断/消融研究，无自改进主张。⚠️ = 判级或事实待全文复核。

**诚实规则**：只写仓库里已核过的事实；没有的字段标 `—` 或 ⚠️，**不补数字**。摘要级核验的条目在笔记里明确写"未收录逐项数字，引用请回原文"。

---

## A. 自我改进（RSI）笔记 · 61 项入级工作 + 2 篇软件域参照

### L1 · 回合内反馈恢复（8 + 1 边界）

| Work | arXiv | 改进对象 | 改进载体 | 环境 | Note |
|---|---|---|---|---|---|
| **Inner Monologue** | [2207.05608](https://arxiv.org/abs/2207.05608) | Control Interface / Observation | prompt / 计划（回合内） | 🤖real | [inner-monologue.md](./rsi/inner-monologue.md) |
| **CAPE** | [2211.09935](https://arxiv.org/abs/2211.09935) | Control Interface / Observation | prompt（前置条件纠正） | 🧪sim | [cape.md](./rsi/cape.md) |
| **DoReMi** | [2307.00329](https://arxiv.org/abs/2307.00329) | Control Interface / Observation | prompt / 计划（回合内） | 🤖real | [doremi.md](./rsi/doremi.md) |
| **REFLECT** | [2306.15724](https://arxiv.org/abs/2306.15724) | Control Interface / Observation | 失败摘要（文本） | 🤖real | [reflect.md](./rsi/reflect.md) |
| **COME-robot** | [2404.10220](https://arxiv.org/abs/2404.10220) | Control Interface / Observation | prompt / 计划（回合内） | 🤖real | [come-robot.md](./rsi/come-robot.md) |
| **CycleVLA** | [2601.02295](https://arxiv.org/abs/2601.02295) | Control Interface / Observation | 推理时策略（回溯 + MBR） | 🤖real | [cyclevla.md](./rsi/cyclevla.md) |
| **AgentChord** | [2605.11951](https://arxiv.org/abs/2605.11951) | Control Interface / Observation | 任务图（预置恢复分支） | 🤖real | [agentchord.md](./rsi/agentchord.md) |
| **Intrinsic Robot Rewarding** | [2609.17115](https://arxiv.org/abs/2609.17115) | 验证通道 | 自动评分器 | 🤖real | [intrinsic-rewarding.md](./rsi/intrinsic-rewarding.md) |
| **EmbodiedSkills** | [2609.01281](https://arxiv.org/abs/2609.01281) | Harness & System | 技能接口 / 前后置检查 | 🧪sim | [embodiedskills.md](./rsi/embodiedskills.md) |

### L2 · 有留存，但可执行动作集不变（内容型 9）


| Work | arXiv | 改进对象 | 改进载体 | 环境 | Note |
|---|---|---|---|---|---|
| **Harness VLA** | [2607.08448](https://arxiv.org/abs/2607.08448) | Skills & Behaviors | 记忆（轨迹 + 规则 + 失败模型） | — | [harness-vla.md](./rsi/harness-vla.md) |
| **EmbodiSkill** | [2605.10332](https://arxiv.org/abs/2605.10332) | Skills & Behaviors | 文本技能（正文 / 附录） | 🧪sim | [embodiskill.md](./rsi/embodiskill.md) |
| **ABot-AgentOS** | [2607.10350](https://arxiv.org/abs/2607.10350) | Memory & Knowledge | 声明式 JSON-DSL 资产 | 🤖real | [abot-agentos.md](./rsi/abot-agentos.md) |
| **ABot-Claw** | [2604.10096](https://arxiv.org/abs/2604.10096) | Memory & Knowledge | 跨本体记忆 + 调度 | 🤖real | [abot-claw.md](./rsi/abot-claw.md) |
| **ME-Brain-1.0** | [2609.24271](https://arxiv.org/abs/2609.24271) | Memory & Knowledge | 分层记忆 + 技能抽象 | 🤖real | [me-brain.md](./rsi/me-brain.md) |
| **SafeMem** | [2609.08444](https://arxiv.org/abs/2609.08444) | Memory & Knowledge | 语义图记忆 + 风险预测 | 🤖real | [safemem.md](./rsi/safemem.md) |
| **BATON** | [2608.16889](https://arxiv.org/abs/2608.16889) | Memory & Knowledge | 语言记忆（含转移感知） | 🧪+🤖 | [baton.md](./rsi/baton.md) |
| **SimplEvo** | [2611.11509](https://arxiv.org/abs/2611.11509) | Memory & Knowledge | 自写文本记忆 | 🧪sim | [simplevo.md](./rsi/simplevo.md) |
| **SERA** | [2610.29560](https://arxiv.org/abs/2610.29560) | Harness & System | 可编辑 harness（规划侧） | 🧪sim | [sera.md](./rsi/sera.md) |

### L2 · 权重型（10，agent 决定改什么、优化器落到权重）


| Work | arXiv | 改进对象 | 改进载体 | 环境 | Note |
|---|---|---|---|---|---|
| **Axiom-0** | [2610.14155](https://arxiv.org/abs/2610.14155) | Model & Policy | 权重（表征 + 接口精修） | 🤖real | [axiom-0.md](./rsi/axiom-0.md) |
| **FIND** | [2609.32069](https://arxiv.org/abs/2609.32069) | Model & Policy | 权重（残差 RL，agent 选任务） | 🤖real | [find.md](./rsi/find.md) |
| **Compounding Physical RSI** | [2611.06654](https://arxiv.org/abs/2611.06654) | Model & Policy | 权重（行为正则离线 RL + 插值） | 🧪sim | [compounding-rsi.md](./rsi/compounding-rsi.md) |
| **ESI** | [2611.18176](https://arxiv.org/abs/2611.18176) | Model & Policy | prompt + 技能接口 + 权重 | 🧪sim | [esi.md](./rsi/esi.md) |
| **SEES** | [2609.32698](https://arxiv.org/abs/2609.32698) | Model & Policy | VLA 适配器权重 | 🧪sim | [sees.md](./rsi/sees.md) |
| **RoboClaw** | [2603.11558](https://arxiv.org/abs/2603.11558) | Model & Policy | 策略权重 + 自复位数据 | 🤖real | [roboclaw.md](./rsi/roboclaw.md) |
| **Criticality World Model** | [2607.28251](https://arxiv.org/abs/2607.28251) | Model & Policy | 世界模型 + 专家策略权重 | 🧪+🤖 | [criticality-wm.md](./rsi/criticality-wm.md) |
| **EmbodiRSI** | [2609.38905](https://arxiv.org/abs/2609.38905) | Model & Policy | 权重（agent 定向数据采集 + 纠正轨迹） | 🧪+🤖 | [embodirsi.md](./rsi/embodirsi.md) |
| **Skill-Space Shooting** | [2609.38178](https://arxiv.org/abs/2609.38178) | Model & Policy | 权重（DAgger 纠正段；技能库固定） | 🤖real | [skill-space-shooting.md](./rsi/skill-space-shooting.md) |
| **NeuRobot** | [2612.10197](https://arxiv.org/abs/2612.10197) | Model & Policy | 权重（VLM 出题+验收，验证轨迹驱动策略优化） | 🧪+🤖 | [neurobot.md](./rsi/neurobot.md) |

### L2 · 协调代码 / 配置型（4，改 harness 协调代码或配置，动作集不变）


| Work | arXiv | 改进对象 | 改进载体 | 环境 | Note |
|---|---|---|---|---|---|
| **AdaHVLA** | [2609.29204](https://arxiv.org/abs/2609.29204) | Harness & System | 协调代码补丁 + 假设-修订-效果图 | 🤖real | [adahvla.md](./rsi/adahvla.md) |
| **RegenHarness** | [2609.27612](https://arxiv.org/abs/2609.27612) | Harness & System | harness 配置（模板 / 路由 / 恢复） | 🤖real | [regenharness.md](./rsi/regenharness.md) |
| **Grounded RSI** | [2611.39595](https://arxiv.org/abs/2611.39595) | Harness & System | harness 规则 + 证据引用事实（纯文本；作者六级量表自评 L3/L4） | 🧪sim | [grounded-rsi.md](./rsi/grounded-rsi.md) |
| **R²SI** | [2612.11024](https://arxiv.org/abs/2612.11024) | Harness & System | 共享指令 + Python 工具修订 | 🧪sim | [r2si.md](./rsi/r2si.md) |

### L3 · agent 驱动的能力扩张（新可执行单元，22）


| Work | arXiv | 改进对象 | 改进载体 | 环境 | Note |
|---|---|---|---|---|---|
| **ASPIRE** | [2607.00272](https://arxiv.org/abs/2607.00272) | Skills & Behaviors | 代码技能库 | 🧪+🤖 | [aspire.md](./rsi/aspire.md) |
| **Zetta** | [2608.16590](https://arxiv.org/abs/2608.16590) | Harness & System | 代码（critic / recovery / tool） | 🧪sim | [zetta.md](./rsi/zetta.md) |
| **SHAPER** | [2608.11350](https://arxiv.org/abs/2608.11350) | Harness & System | 技能 + context-code harness | 🧪sim | [shaper.md](./rsi/shaper.md) |
| **RoboHarness** | [2607.18060](https://arxiv.org/abs/2607.18060) | Harness & System | 符号谓词 + 交接动作 | 🤖real | [roboharness.md](./rsi/roboharness.md) |
| **GaP** | [2607.05369](https://arxiv.org/abs/2607.05369) | Harness & System | 有向计算图 | 🤖real | [gap.md](./rsi/gap.md) |
| **RoboFoundry** | [2609.32862](https://arxiv.org/abs/2609.32862) | Harness & System | 分层技能面（原子 + 组合） | 🤖real | [robofoundry.md](./rsi/robofoundry.md) |
| **RATs** | [2606.19419](https://arxiv.org/abs/2606.19419) | Skills & Behaviors | 持久技能库（自导玩耍） | 🤖real | [rats.md](./rsi/rats.md) |
| **RoboSkill** | [2609.37810](https://arxiv.org/abs/2609.37810) | Skills & Behaviors | 技能库（Explore–Execute–Evolve） | 🤖real | [roboskill.md](./rsi/roboskill.md) |
| **CaP-X** | [2603.22435](https://arxiv.org/abs/2603.22435) | Harness & System | 代码技能（+CaP-RL 权重） | 🤖real | [cap-x.md](./rsi/cap-x.md) |
| **HarnessPAI** | [2609.29166](https://arxiv.org/abs/2609.29166) | Harness & System | 可执行任务程序 + 修复知识 | 🧪sim | [harnesspai.md](./rsi/harnesspai.md) |
| **ETA / OpenETA** | [2608.03924](https://arxiv.org/abs/2608.03924) | Harness & System | 技能 / 经验（零晋升实证） | 🤖real | [eta.md](./rsi/eta.md) |
| **LRLL** | [2406.18746](https://arxiv.org/abs/2406.18746) | Skills & Behaviors | 技能/策略库（无梯度） | 🤖real | [lrll.md](./rsi/lrll.md) |
| **Voyager** | [2305.16291](https://arxiv.org/abs/2305.16291) | Skills & Behaviors | 代码技能库 | 🧪sim | [voyager.md](./rsi/voyager.md) |
| **AdaRSI** | [2610.20474](https://arxiv.org/abs/2610.20474) | Harness / Model | 代码 + 按需微调 | 🤖real | [adarsi.md](./rsi/adarsi.md) |
| **Skill-RSI** | [2610.25114](https://arxiv.org/abs/2610.25114) | Skills & Behaviors | 冻结技能（编译产物） | 🧪sim | [skill-rsi.md](./rsi/skill-rsi.md) |
| **HERO** | [2607.26809](https://arxiv.org/abs/2607.26809) | Skills & Behaviors | 闭环视觉运动策略 | 🤖real | [hero.md](./rsi/hero.md) |
| **PyRUA-REAL** | [2611.06768](https://arxiv.org/abs/2611.06768) | Harness & System | 程序（部署时无模型） | 🤖real | [pyrua-real.md](./rsi/pyrua-real.md) |
| **ReSkill** | [2611.10510](https://arxiv.org/abs/2611.10510) | Skills & Behaviors | 任务图节点 + 技能 | 🤖real | [reskill.md](./rsi/reskill.md) |
| **TinyAstral** | [2610.41216](https://arxiv.org/abs/2610.41216) | Harness & System | harness → 蒸馏进 4B 学生 | 🧪sim | [tinyastral.md](./rsi/tinyastral.md) |
| **EmbodiedEvo** | [2610.18867](https://arxiv.org/abs/2610.18867) | Skills & Behaviors | 代码技能 + 诊断经验 | 🧪sim | [embodiedevo.md](./rsi/embodiedevo.md) |
| **COHERE** | [2612.27471](https://arxiv.org/abs/2612.27471) | Skills & Behaviors | 验证后合入的技能 + 复合工具（跨本体共享库） | 🤖real | [cohere.md](./rsi/cohere.md) |
| **WBC-Agent** | [2612.32725](https://arxiv.org/abs/2612.32725) | Skills & Behaviors | 身体部位技能程序 + 自生成探索课程 | 🧪sim→🤖 | [wbc-agent.md](./rsi/wbc-agent.md) |

### L3 · 自述"toward RSI"、机制仍是 L3（4）


| Work | arXiv | 改进对象 | 改进载体 | 环境 | Note |
|---|---|---|---|---|---|
| **ENPIRE** | [2606.19980](https://arxiv.org/abs/2606.19980) | Harness & System | 训练基础设施 + 算法代码 | 🤖real | [enpire.md](./rsi/enpire.md) |
| **AgenticRobotics** | [2608.07555](https://arxiv.org/abs/2608.07555) | Harness & System | 证据门控的交易式改进 | 🧪sim | [agentic-robotics.md](./rsi/agentic-robotics.md) |
| **EmbodiedRSI** | [2610.10498](https://arxiv.org/abs/2610.10498) | Harness & System | 代码 / 技能（冻结基座） | 🤖real | [embodiedrsi.md](./rsi/embodiedrsi.md) |
| **RPG** | [2610.02204](https://arxiv.org/abs/2610.02204) | Harness & System | 符号技能 + 系统提示 | 🤖real | [rpg.md](./rsi/rpg.md) |

### L4 · 改进"产生改进"的机制（1 + 2 下沿）


| Work | arXiv | 改进对象 | 改进载体 | 环境 | Note |
|---|---|---|---|---|---|
| **PhysEvo** | [2610.08995](https://arxiv.org/abs/2610.08995) | Diagnostic / Meta | 工具与技能（改诊断工具） | 🧪+🤖 | [physevo.md](./rsi/physevo.md) |
| **RPSI-Nav** | [2611.23774](https://arxiv.org/abs/2611.23774) | Diagnostic / Meta | 导航程序 + 改进程序 | 🧪（🤖定性） | [rpsi-nav.md](./rsi/rpsi-nav.md) |
| **RoboACE** | [2611.13034](https://arxiv.org/abs/2611.13034) | Diagnostic / Meta | 课程 + 执行 harness | 🧪sim | [roboace.md](./rsi/roboace.md) |

### 软件域 L4 参照（2，不属物理 AI）


| Work | arXiv | 改进对象 | 改进载体 | 环境 | Note |
|---|---|---|---|---|---|
| **Darwin Gödel Machine** | [2505.22954](https://arxiv.org/abs/2505.22954) | Diagnostic / Meta | 自身代码 | 💻software | [darwin-godel-machine.md](./rsi/darwin-godel-machine.md) |
| **Hyperagents** | [2603.19461](https://arxiv.org/abs/2603.19461) | Diagnostic / Meta | 可编辑 meta agent | 🧪sim | [hyperagents.md](./rsi/hyperagents.md) |

---

## B. 边界路线笔记（6，不判级）

| Work | arXiv | 路线 | 为什么不进 RUA 主表 | Note |
|---|---|---|---|---|
| RoboLive | [2612.15093](https://arxiv.org/abs/2612.15093) | Latent2Target + 多速率 harness | 隐空间读出动作，不做工具/代码编排 | [robolive.md](./boundary/robolive.md) |
| EmboEagle | [2611.31173](https://arxiv.org/abs/2611.31173) | 子任务条件 WAM + 路由门 | 微调过的 WAM 骨干，决策下沉而非 agent 化 | [emboeagle.md](./boundary/emboeagle.md) |
| Cairn | [2611.34914](https://arxiv.org/abs/2611.34914) | 3D 轨迹先验 + 冻结 VLA | 无 agent 回路，改的是几何先验 | [cairn.md](./boundary/cairn.md) |
| RobotUse | [2610.04929](https://arxiv.org/abs/2610.04929) | 意图式 harness + playbook | 后端固定，留存的是文本指导（最接近 L2） | [robotuse.md](./boundary/robotuse.md) |
| VLA 跨本体失效模式 | [2611.41730](https://arxiv.org/abs/2611.41730) | 失效模式分析 | 诊断研究，不提供自改进回路 | [vla-cross-embodiment.md](./boundary/vla-cross-embodiment.md) |
| Praxis-1 | [2612.04352](https://arxiv.org/abs/2612.04352) | WAM 基座模型 | 被 harness 调用的策略，不是 agent | [praxis-1.md](./boundary/praxis-1.md) |

## C. 综述笔记（16）

| Survey | arXiv | 类型 | 一句话用处 | Note |
|---|---|---|---|---|
| Self-Evolving AI for Humanoids | [2609.13236](https://arxiv.org/abs/2609.13236) | 部署后自进化 | 五层（policy/perception/memory/workflow/body）全覆盖，补 body 空缺 | [self-evolving-humanoids.md](./surveys/self-evolving-humanoids.md) |
| The Last AI Built by Humans | [2609.11873](https://arxiv.org/abs/2609.11873) | 路线图 | 论证"可靠评估"是递归的前提 | [last-ai.md](./surveys/last-ai.md) |
| Self-evolving Embodied AI | [2602.04411](https://arxiv.org/abs/2602.04411) | 具身综述 | 五块能力清单式术语词典 | [self-evolving-embodied-ai.md](./surveys/self-evolving-embodied-ai.md) |
| Who Improves the Robot? | [2610.18842](https://arxiv.org/abs/2610.18842) | position + L0–L5 | 最直接的互补判据，要求元层**独立验证** | [who-improves-the-robot.md](./surveys/who-improves-the-robot.md) |
| RSI in Physical AI | [2610.38266](https://arxiv.org/abs/2610.38266) | 综述 | learner / improver 之分，L0–L3 | [rsi-physical-ai.md](./surveys/rsi-physical-ai.md) |
| Weights or Skills? | [2608.01851](https://arxiv.org/abs/2608.01851) | 技术路线 | "代码取代权重"的综述级证据 | [weights-or-skills.md](./surveys/weights-or-skills.md) |
| Comprehensive Survey of Self-Evolving AI Agents | [2508.07407](https://arxiv.org/abs/2508.07407) | 软件侧 | 跨域对照：软件域已有完整 L4 | [comprehensive-self-evolving-agents.md](./surveys/comprehensive-self-evolving-agents.md) |
| What, When, How, Where | [2507.21046](https://arxiv.org/abs/2507.21046) | 软件侧（TMLR 2026） | 四轴坐标系，定位"在哪一层改" | [what-when-how-where.md](./surveys/what-when-how-where.md) |
| VLA Lifelong Memory | [2610.23319](https://arxiv.org/abs/2610.23319) | VLA 记忆 | 解释为什么 L2 里记忆型最多 | [vla-memory.md](./surveys/vla-memory.md) |
| Towards Agentic Robots | [2610.20442](https://arxiv.org/abs/2610.20442) | 全景（4 域 17 类） | harness 与 Model/Data/Environment 平级；Update 列可与 PAPERS"新增可执行单元"互校 | [towards-agentic-robots.md](./surveys/towards-agentic-robots.md) |
| Agentic AI for Long-Horizon Robotic Tasks | [2612.01746](https://arxiv.org/abs/2612.01746) | 21 框架横评（5 维） | "11/21 用模型判成败、1/21 报准确率、零共同 benchmark"支撑验证严格性 | [agentic-ai-long-horizon.md](./surveys/agentic-ai-long-horizon.md) |
| Beyond the Model (Harness Software) | [preprints 202611.1642](https://www.preprints.org/manuscript/202611.1642) ⚠️非归档 | harness 软件层 | 五职责含 self-evolution（RSI 接口位）；引用须标注非归档 | [beyond-the-model-harness.md](./surveys/beyond-the-model-harness.md) |
| Envisioning Agentic Robotics | [2611.18359](https://arxiv.org/abs/2611.18359) | 立场 + 路线图 | "Embodied System 2 = 基座模型 + embodied harness"命名 | [envisioning-agentic-robotics.md](./surveys/envisioning-agentic-robotics.md) |
| Towards Embodied Agentic AI | [2508.05294](https://arxiv.org/abs/2508.05294) | 分类综述（工程生态） | Table II Adaptation 列与 PAPERS"改进载体"列同构 | [embodied-agentic-ai.md](./surveys/embodied-agentic-ai.md) |
| RSI in Embodied Agents: What the Robot Experiments Show | [2612.06775](https://arxiv.org/abs/2612.06775) | RSI 实验设计 | Δ(B) 配对对照 + 预算向量 + 三重对照，可直接抄进评测协议 | [rsi-robot-experiments.md](./surveys/rsi-robot-experiments.md) |
| Safety in Self-Evolving Agents | [2610.00093](https://arxiv.org/abs/2610.00093) | 安全 / 治理 | "经验变成可复用状态"的风险面 | [safety-self-evolving.md](./surveys/safety-self-evolving.md) |

---

## D. RUA 笔记（25 篇，根目录；分组见下）


## A. Closed-frontier-model + fixed harness

| Work | arXiv | Backbone / interface | Environment | Benchmark & headline result | Note |
|---|---|---|---|---|---|
| Reins | [2611.16632](https://arxiv.org/abs/2611.16632) | GPT-6.1 Sol / Astra / Opus 5.5 · atomic actions + conditional chains | 🤖real dual-arm | 5 real tasks 88% SR; no-harness shell game all fail, 8× time | [reins.md](./reins.md) |
| CARIO | [2612.10357](https://arxiv.org/abs/2612.10357) | general coding agent · Python/tool | 🧪 BEHAVIOR + 🤖 mobile dual-arm | 50 BEHAVIOR episodes 0.681 progress (handwritten-flow 0.520) | [cario.md](./cario.md) |
| ANCHOR | [2612.02981](https://arxiv.org/abs/2612.02981) | swappable stateless VLM planner · typed primitives | 🧪 R2R-CE, OmniGibson | R2R-CE 48.0→63.0; OmniGibson q 26.6→67.3 | [anchor.md](./anchor.md) |
| EVA | [2612.09399](https://arxiv.org/abs/2612.09399) | frozen VLM + local IK controller · sparse multi-pose plan | 🧪 LIBERO/Plus/Pro + 🤖 UFACTORY 850 | LIBERO-PRO 83.2% vs Guava 64.4%; real 5.2× faster | [eva.md](./eva.md) |
| LEAP | [2611.36564](https://arxiv.org/html/2611.36564v1) | LM writes Lean 4 action family · pre-execution verifier | 🧪 RoboDojo/RoboCasa365/LIBERO-Pro + 🤖 | LIBERO-Pro 48.0→95.0%; RoboDojo 73.8%; RoboCasa365 90.1% | [leap.md](./leap.md) |
| Compass | [2611.37941](https://arxiv.org/html/2611.37941v1) | GPT-6-Astra + compiled task field · frozen VLA chunks | 🤖real dual-arm ARX X5 | 4 real tasks 6.7%→76.7% avg SR | [compass.md](./compass.md) |
| Observation-Guided Coordination | [2612.12633](https://arxiv.org/abs/2612.12633) | coding planner + VLA tool with internal Monitor | 🧪 RoboCasa | 50 tasks×30 85.60% (no-memory 66.13%); VLA calls −15.5% | [obs-handoff.md](./obs-handoff.md) |
| HexaShell | [2610.23479](https://arxiv.org/html/2610.23479v1) | Codex + GPT-6-Astra · one Python cell per round | 🧪 RoboDojo + 🤖 | RoboDojo 39.7% SR / 48.0 progress; triangulation +8.7 vs depth net | [hexashell.md](./hexashell.md) |
| Emerge-ICL | [2612.22199](https://arxiv.org/abs/2612.22199) | frozen agent + VLA · 路径预检 + 交互上下文 | 🧪 RoboDojo, LIBERO | RoboDojo 69.90 progress（Hybrid 62.60）；LIBERO 2k 回合 98.3% | [emerge-icl.md](./emerge-icl.md) |

## B. Open-weight / retrainable RUA

| Work | arXiv | Backbone / interface | Environment | Benchmark & headline result | Note |
|---|---|---|---|---|---|
| Uni-Robot-Agent | [2611.01560](https://arxiv.org/pdf/2611.01560) | Qwen3.8-FlashNext · shared tool API; CaP/Hybrid/Clean | 🧪 RoboDojo + 🤖 19 tasks | RoboDojo 31.39 (vs Astra–RoboProbe 28.97) | [uni-robot-agent.md](./uni-robot-agent.md) |
| ORA | blog (UCSD Hao AI Lab) | DeepSeek-V4.1-Flash · ReAct, no VLA | 🧪 RoboTwin C2R, LIBERO-Pro | RoboTwin 69.2%; LIBERO-Pro 81.4% | [ora.md](./ora.md) |
| PyRUA-Coder 1.0 | [2612.17172](https://arxiv.org/abs/2612.17172) | 27B code-action agent · RCD + RL, sim-trained | 🧪 4 sim + 🤖 Franka FR3 dual-arm | tokens −18–45×; ~1s/round; RoboTwin 2.0 57.1%, 3.8× strongest VLA/WAM | [pyrua-coder.md](./pyrua-coder.md) |
| Emerge-Harness | [2612.22178](https://arxiv.org/abs/2612.22178) | 主 agent + LoRA VLA 专家 · 技能请求 q=(k,l,b) | 🧪+🤖 | LIBERO-Plus 89.3→92.5（回训后）；真机长程 96% vs π₀.₅ 87% | [emerge-harness.md](./emerge-harness.md) |
| Fast-RUA | [2612.06021](https://arxiv.org/abs/2612.06021) | 开源 Qwen3.8-27B · 3D 感知工具直调，SFT+RL | 🧪sim+🤖 | LIBERO 88.76%（30 更新≈650 GPUh，比 PEAR 省 30×）；RoboLab-120 20→50.8%；真机 70% | [fast-rua.md](./fast-rua.md) |

## C. Harness / tool auto-construction and evolution

| Work | arXiv | Backbone / interface | Environment | Benchmark & headline result | Note |
|---|---|---|---|---|---|
| Harness² | [2611.41846](https://arxiv.org/html/2611.41846v1) | coding agent auto-builds harness: skills/localizers/scripts | 🧪 RoboDojo + 🤖 real dual-arm | 8 fine tasks 69.0% (best single-task mean 38.5%); 2 insertion tasks > π0.5 | [harness2.md](./harness2.md) |
| URAI | [2609.39018](https://arxiv.org/pdf/2609.39018) | programming + execution agents · persistent tool library | 🧪 RoboDojo + 🤖 AgileX 7 tasks | aggregate SR 18.0→53.0%; 1.3–1.5× faster, 1.5–1.7× fewer tokens | [urai.md](./urai.md) |
| Kinex | [2612.12448](https://arxiv.org/abs/2612.12448) | 3-layer harness · CaP/CaS distillation | 🧪 RoboDojo/RoboCasa + 🤖 real dual-arm | RoboDojo 77.4→79.8%; RoboCasa 41→82% zero-shot cross-model; real time −32%, cost −49% | [kinex.md](./kinex.md) |
| MAESTRO | [2511.00917v3](https://arxiv.org/pdf/2511.00917v3) | VLM coding agent + tool library · plan–act–replan | 🧪 + 🤖 tabletop & mobile | 76.9% progress (no harness 33.0%, no tools 32.3%); matches/beats SOTA VLA zero-shot | [maestro.md](./maestro.md) |

## D. Large-scale diagnosis & benchmarks

| Work | arXiv | Focus | Benchmark & headline result | Note |
|---|---|---|---|---|
| X-Harness | [2611.34778](https://arxiv.org/abs/2611.34778) | 470k rollouts, 8 sim, 6 VLM, 15 VLA/WAM; harness×policy fit recipe | reference harness +42.8 pts across memory/reasoning/domain shift | [x-harness.md](./x-harness.md) |
| JustRUA | [2611.16009](https://arxiv.org/abs/2611.16009) | decompose harness / action interface / experience reuse / scene geometry | RoboDojo 29.7→50.3; clean harness + early-stop biggest gain | [justrua.md](./justrua.md) |
| EBench diagnosis | [2610.35832](https://arxiv.org/abs/2610.35832) | direct control vs harness-with-policy, same observation protocol | harness-with-policy matches strongest policy at much lower token; direct leads short-horizon | [ebench.md](./ebench.md) |
| Astranomy | project page (NVIDIA SRL) | Direct / Agentic / Orchestrated policy roles | RoboLab-120 best 74.8% (Agentic); 18.56 s/inference call | [astranomy.md](./astranomy.md) |
| Embo-Harness | [2611.31201](https://arxiv.org/html/2611.31201v1) | survey/taxonomy: prompting · planning · execution · tool use | RoboLab-120 83.3% (+26.2pp); real 15/20 zero-shot | [embo-harness.md](./embo-harness.md) |
| ToaSt | [2612.10533](https://arxiv.org/abs/2612.10533) | tactile → compact text/code-judgable state; direct + CaP | CaP SR 73.6→85.3 (Astra), 78.9→96.7 (Fable 5.2); cost −15%/−31% | [toast.md](./toast.md) |
| Trajectory Diagnosis | [2612.05648](https://arxiv.org/html/2612.05648v1) | 4-stage evidence-grounded diagnosis (L1–L4) for harness RSI | 193 failures/44 tasks: MAIN 94.52%, LOCAL 88.05%; unsupported claims 8→3 | [trajectory-diagnosis.md](./trajectory-diagnosis.md) |

## E. Neighboring routes (not canonical RUA)

这 6 篇是 RUA 最常被混淆的邻近路线，笔记已移到 [`boundary/`](./boundary/)（见本页 §B）：RoboLive · EmboEagle · Cairn · RobotUse · VLA cross-embodiment · Praxis-1。它们的共同特征是按本仓库口径**不进 RUA 主表、也不判 L1–L4**：要么把动作决策下沉到隐空间/学出来的路由门，要么只是几何先验或基座策略。

2026-12 新增两条邻线笔记（根目录）：**Skydive-Robotics 生态记录**（[skydive-robotics.md](./skydive-robotics.md)，GUI-as-Embodiment：电脑操作智能体零样本控机器人，纯 L1 不判级）与 **SuperServo**（[superservo.md](./superservo.md)，System 0 执行层：500Hz 航点跟踪为 Skydive 类 System 2 补精度，执行组件不判级）。

## Benchmark ecosystem used across RUA notes

- **RoboDojo** — primary RUA leaderboard, dual-arm 42 tasks, five dimensions.
- **RoboTwin 2.0 / C2R** — clean-to-randomized manipulation, cross-embodiment stress.
- **LIBERO / LIBERO-Pro** — spatial/object/goal/long-horizon + position/task/semantic/task perturbations.
- **RoboCasa / RoboCasa365** — long-horizon household, many tasks × episodes.
- **RoboLab-120** — 120 tasks, agentic and policy leaderboard.
- **BEHAVIOR-1K / OmniGibson** — virtual-home long-horizon, multiple embodiments.
- **EBench** — direct-vs-harness controlled comparison (本体 arXiv 2606.18239).
- **UniVTAC / OpenViTac** — simulated tactile manipulation.
- **R2R-CE** — vision-language navigation.

> Non-comparability warning: success rates come from different protocols, tool sets, memory budgets, and success checkers; cross-paper numbers are not a leaderboard.
