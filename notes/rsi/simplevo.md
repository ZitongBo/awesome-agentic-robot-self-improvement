# SimplEvo: Review the Episodes, Refine the Lessons — Simple Memory Evolution for Embodied Agents

- **arXiv**: [2611.11509](https://arxiv.org/abs/2611.11509) · **venue**: `arXiv 2026`
- **级别**: `L2` ｜ **改进对象**: Memory & Knowledge ｜ **改进载体**: 自写文本记忆（任务记忆 + 工作记忆）
- **骨干**: MLLM 直接控机器人（无 harness 脚手架） ｜ **执行**: 🧪sim ｜ **核验**: ✅ verified ｜ **开源**: —

## 一句话
只有两条文本记忆——一条来自单次 demo 的任务记忆、一条每个训练 episode 后自我改写的工作记忆，测试时全部冻结。

## 机制
训练阶段：每 episode 结束 → 回顾 → 改写工作记忆（保留/删除/合并经验条目）；测试阶段：两条记忆冻结，MLLM 直接出动作。它刻意去掉 harness、工具、技能库，只保留"记忆进化"这一件事。

## 新增的可执行单元
无。

## 评测与数字
EBench 上 GPT-6-Astra **46.7% → 81.7%**；RoboDojo **69.63% SR**。

## 局限 · 为什么定这一级
它的意义是**当基线**：仅靠文本记忆进化就能拿到这个分数，说明很多"harness 增益"其实来自基座模型 + 记忆，而不是新的可执行能力。这正是本仓库区分 L2/L3 时要防的高估。
