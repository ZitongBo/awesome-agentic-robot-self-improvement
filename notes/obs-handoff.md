# Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation

- **arXiv**: [2612.12633](https://arxiv.org/abs/2612.12633) · **v1**: 2026-12-08 · **机构**: ZIONEER Robotics（HexaShell 后继，同一公司线）
- **路线**: A · 单一写码 planner + 内置 Monitor 的 VLA 工具（handoff 协调）
- **基座模型**: 写码 planner（继承 HexaShell）+ 本地 VLA 工具（小米 XR1，三路 RGB+机器人状态，不重训） · **动作接口**: `run_vla(instruction, operation, max_steps=320, base_clip=0.1)` + 几何原语（goto/drive/rim_pick/arc 等保留作准备与兜底）
- **环境**: 🧪sim（RoboCasa365，50 任务 × 30 回合/条件；扩展 39 回合） · **开源**: —
- **Verif**: ✅ 全文

## 动机
混合几何+VLA 的核心控制问题：**何时有足够证据把本地操作好的物体交给几何运输、或允许松手？** 闭合的夹爪未必抓住目标物，开爪指令未必完成手就撤了——交接语义必须显式化。

## 架构与机制
- **状态化执行 harness**（全文核验补入细节）：Monitor 内置于 `run_vla` 工具里——pick 分两段审：停稳捕获（candidate）≠ 验证提取（目标身份、与手共动、离面 clearance 三项过审才回 `grasp_review`）；place 分"放行许可"与"开爪完成"两段：批准后进入显式开爪完成阶段（臂/底盘/躯干零增量直到爪开稳），`release_review` 打断 cell，planner 检查独立支撑与指间 clearance 才撤手。
- **与原生 HexaShell 的差异**（逐阶段对齐表）：同一写码 planner 与感知/几何底座，改的是执行契约——动前强制定位尝试、VLA 接触优先+几何兜底、交接时同步控制器状态、位置记忆加 freshness 规则（记得证据≠当它是当前几何）。
- **任务技能**：人工预置的 adapted task notes（作者明示 **not autonomous skill learning**），指导何时进哪条交接路径。

## 工具 / 接口
扁平工具接口；VLA 只收三路 RGB+机器人状态（不吃位置记忆表）；几何、VLA、开爪完成共用同一控制步预算。

## 评测与结果（全文核验补入）
- **RoboCasa 50 任务 × 30 回合**：Monitor hybrid **85.60%**（带 adapted skills）/ **66.13%**（无任务笔记）；**数值上追平 2026-12-02 榜首 RoboCasa365 条目 85.6%**（协议差异作者自曝）；39 回合扩展口径 85.95% / 66.56%。
- adapted skills 使 VLA 调用 **−15.5%**、控制步 **−11.1%**；**VLA 工具路径占工具调用墙钟大头**（含 Monitor 与开爪完成），几何贡献更多控制步——两种度量刻画互补职责。
- 报告了基础设施错误替换与初态敏感性；成本核算全公开（附录 D token 账本）。

## 关键结论与局限
增益来自"观测引导的交接协议"（candidate→verified→handoff→verify-release 四拍），不是更强策略——它是 Reins 条件链思想在"学得策略+几何"混合栈上的落地。局限（作者自述）：仿真单基准；技能是预置的；不主张对几何执行的普遍优势。

## 与自改进的关系
**全文核验更正**：位置记忆是**回合内**状态（freshness 规则也在回合内），任务技能是**人工预置**且作者明示不做自主技能学习——无 agent 闭环改进，按本库口径记 **L1 边界（带验证交接的 in-episode 协调）**，原笔记 L2 记录系摘要级误判，此处更正。Monitor 的"候选≠验证"两级证据结构是本库 L2+ 验证器设计的直接参考。
