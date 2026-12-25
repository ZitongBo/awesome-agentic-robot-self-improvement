# WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control

- **arXiv**: [2612.32725](https://arxiv.org/abs/2612.32725) · v1 2026-12-20 · **机构**: 未列明（摘要口径）
- **L3** ｜ **改进对象**: 技能程序库（指定身体部位目标的程序）+ 探索课程 ｜ **改进载体**: skill programs（新可执行单元）+ 由程序蒸馏出的可部署策略
- **骨干**: 通用 coding agent + promptable 全身基础策略（实时协调）｜ **执行**: 人形全身控制（仿真反馈为主，真机经蒸馏/grounding）｜ **核验**: ✅ verified（摘要）｜ **开源**: —

## 一句话
把 RUA 自改进搬到人形全身控制：Skill Development Agent 在仿真里写/改技能程序，演化库反过来驱动 Exploration Agent 出新挑战——"技能库长、课程也长"的双向飞轮。

## 机制
- **Skill Development Agent**：用仿真反馈开发与精化**选择性指定身体部位目标**的技能程序（把全身控制切成可编程的部位目标，绕开 agent 推理与实时高维控制的鸿沟）。
- **课程自生成**：演化中的技能库引导 Exploration Agent 生成新学习挑战、仿真环境与成功判据，再喂回 Skill Development Agent——改进回路自带训练场扩张。
- **Agentic Grounding**：Grounding Agent 迭代地把特权状态技能程序适配成基于感知的执行（仿真反馈驱动），解决特权→真机落差。
- **Program-to-Policy Distillation**：用技能程序生成数据训练可部署策略（程序即数据引擎）。

## 新增的可执行单元
技能程序（此前不可执行的身体部位目标程序）+ 新挑战/环境/判据——按本库口径 L3（对照 Voyager/Kinex/COHERE 的"产出新可执行单元"）。

## 评测与数字
摘要未给逐项数字（定性：open-ended exploration 下能力持续扩张；真机经 grounding 与蒸馏部署）。⚠️ 逐项数字待全文。

## 局限 · 为什么定这一级
局限（摘要口径）：数字缺失，效果幅度未知；特权→感知的 grounding 成功率、蒸馏策略与程序直接执行的差距均未报。**定 L3**：机制上完整满足"agent 闭环产出新可执行单元"且课程自生成是 L3 内少有的**双对象改进**（既改技能也改练什么）；数字核验后若发现技能程序不被直接执行（只作数据引擎），L3 依据将只剩"新程序产出"，仍成立但需降调表述。
