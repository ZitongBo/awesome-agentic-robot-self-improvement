# Kinex: One Self-Improving Agent for Every Robot

- **arXiv**: [2612.12448](https://arxiv.org/abs/2612.12448) · **v1**: 2026-12-08 · **机构**: Georgia Tech（Bo Dai 组）+ Harvard（Na Li 组）
- **路线**: C · 三层 harness + Code-as-Policy / Code-as-Skill 双模蒸馏，跨任务跨模型迁移
- **基座模型**: 任意基础模型（coding agent + Kinex MCP / Kinex） · **动作接口**: CaP 任务程序（零 LLM 调用）/ CaS 工具技能库（运行时调用）
- **环境**: 🧪sim（Kinex-Sim 包 8 基准 / 14 本体 / 892 任务；RoboDojo、RoboCasa 为主实验）+ 🤖real（真机双臂零样本） · **开源**: 📂open · github.com/stacx-lab/kinex + kinex-agent.org 文档
- **Verif**: ✅ 全文

## 动机
现有 RUA harness 僵硬（任务专属 wrapper、静态工具、仿真时钟与真机异步执行错位），agent 经验无法累积。Kinex 走 **infrastructure-first**：暴露基础原语而不是预造高层工具，让 agent 自己组合、自己沉淀。

## 架构与机制
- **三层栈**：① Device 层——ROS 2 类型化设备（11 种设备类型，service/topic/action 三原语，DDS 分布式，SAM3/VLA/WAM/MoveIt 2/Nav2 都是设备）；② Execution 层——持久 runtime 上的 Python asyncio `exec`，agent 自定执行边界（开环脚本↔紧闭环），tf2 时间索引变换树 + 统一 world clock 保证 sim-to-real 程序不变；③ Skill 层——渐进披露的 SKILL.md 程序性指引。
- **自改进双模**（全文核验补入机制）：agent 在沙箱隔离并行试验中练习（verdict 隔离、确定性编排、多回合 practice），把经验蒸馏并**静态校验后发布**——**Code-as-Policy**（任务专属程序，运行时零 LLM 调用）与 **Code-as-Skill**（任务无关工具/技能库，跨未见任务**与未见模型**复用）。
- **Kinex-Sim**：8 公开基准 / 14 本体 / 892 任务的多仿真器 ROS 2 套件 + agent 辅助硬件 onboard。

## 工具 / 接口
`device(name).service/topic/action(...)`、`lib.frames.lookup_transform`、`finish(...)`；无固定高层 wrapper，原语可组合出任意多设备工作流。

## 评测与结果（全文核验补入）
- **RoboDojo**（最高推理档、零先验知识）：裸原语 **77.4%**，超所有手写 harness 基线且 API 成本低至 **4.8×**；CaS 自改进后 **79.8%**。
- **RoboCasa**（50 目标任务）：CaS 零样本 **41%→82%**（翻倍），agent 轮数 −30%，蒸馏库直接迁移到未见模型。
- **真机双臂**：对比 OpenRUA 墙钟时间 **−32%**、API 成本 **−49%**；仿真蒸馏的 CaP 程序零样本上真机，**>3× 加速、运行时零 LLM 调用**。

## 关键结论与局限
"原语表达力 + 真-仿真一致性 + 可组合性"三性质替代预造工具，是 harness 设计的立场宣言；技能库**跨模型迁移**是相对单次 CaP 的关键差异（蒸馏的是模型无关资产）。局限：CaS 收益在 RoboDojo 上只有 +2.4pp（77.4→79.8），主要增益在 RoboCasa 与真机降本；技能晋升的失败恢复细节在附录 D。

## 与自改进的关系
**改判候选（全文核验后证据增强）**：Code-as-Skill 是完整的 agent 闭环——沙箱多回合练习→观察自身经验→蒸馏产出新可执行单元→静态校验→入库→跨任务跨模型复用，**符合本库 Scope rule**（改进者是闭环观测自身经验的 agent）。若移入 RSI 轨道，按"产出新可执行单元并入库"口径与 Voyager 同级倾向 **L3**；是否从 RUA 组移入分级清单，等用户确认前保留现状。
