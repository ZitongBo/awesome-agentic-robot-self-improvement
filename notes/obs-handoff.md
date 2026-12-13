# Observation-Guided Coordination Between a Coding Planner and a VLA Tool for Bimanual Robotic Manipulation

- **arXiv**: [2612.12633](https://arxiv.org/abs/2612.12633) · **v1**: 2026-12-08 · **机构**: 未在摘要中列明（HexaShell 后继）
- **路线**: A · 单一写码 planner + 内置 Monitor 的 VLA 工具（handoff 协调）
- **基座模型**: 写码 planner（coding agent）+ 冻结 VLA 工具 · **动作接口**: 代码串联阶段调用；VLA 工具内建监控器区分候选抓取与验证提取
- **环境**: 🧪sim（RoboCasa，50 任务 × 30 回合） · **开源**: ⚠️ 未注明
- **Verif**: ✅ verified（摘要）

## 动机
HexaShell 一类纯 CaP 在几何定位上可靠，但接触密集抓取/插入受限；混合 VLA 工具则需要清晰的交接协议：何时调用、候选动作是否真的抓住、何时收回控制权。

## 架构与机制
- **单一写码 planner** 串联：定位 → 几何准备 → VLA 接触抓取 → 视觉复核 → 运输 → 放置 → 验证。
- **Monitor 内置于 VLA 工具**：区分候选抓取（candidate grasp）与验证提取（verified grasp），交接给 planner 前先自证抓稳。
- **位置记忆** + 适配任务的技能（task-specific skill）辅助跨阶段跟踪。

## 评测与结果
- RoboCasa 50 任务 × 30 回合：**85.60%** SR；无任务笔记（memory-free）基线 66.13%；39 回合扩展设置 85.95% / 66.56%。
- 适配技能使 VLA 调用 **−15.5%**、控制步 **−11.1%**。

## 关键结论与局限
- 增益来自"planner 观测引导 + 工具内监控"的交接协议，而非更强策略。
- 结果为仿真；真机与跨本体泛化未报告。

## 与自改进的关系
位置记忆/任务技能随 episode 留存，但动作集不新增可执行单元 → **L2 content-type**；Monitor 是验证组件（L4 候选），未自我改进。
