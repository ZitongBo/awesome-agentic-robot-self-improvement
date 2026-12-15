# BATON: Long-Horizon Manipulation via Agentic Subtask Exploration and Transition-aware Memory

- **arXiv**: [2608.16889](https://arxiv.org/abs/2608.16889) · **venue**: `arXiv 2026`
- **级别**: `L2` ｜ **改进对象**: Memory & Knowledge ｜ **改进载体**: 语言记忆（子任务解法 + 转移感知）
- **骨干**: 冻结 VLA + agent 编排 ｜ **执行**: 🤖real｜🧪sim ｜ **核验**: ✅ verified ｜ **开源**: —

## 一句话
冻结 VLA 不动，把探索出来的"子任务解法"存成语言记忆，并在长程里显式建模子任务之间的**转移**。

## 机制
子任务探索 → 成功解法写成语言条目 → 长程执行时按转移感知检索（不只是"这个子任务怎么做"，还有"从上个子任务怎么接进来"）→ 参数永不更新。

## 新增的可执行单元
无。存的是"怎么调用既有能力"，不是新能力。

## 评测与数字
长程操作任务的成功率随记忆增长的变化；本仓库未收录具体数字。

## 局限 · 为什么定这一级
"transition-aware"是 L2 里少见的精细设计（大多数记忆系统只存解法、不存接缝），但它仍不改动作集 → L2。
