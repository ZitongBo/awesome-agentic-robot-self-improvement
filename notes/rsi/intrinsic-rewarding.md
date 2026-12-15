# Intrinsic Robot Rewarding: Reusing VLA Representations for Autonomous Evaluation

- **arXiv**: [2609.17115](https://arxiv.org/abs/2609.17115) · **venue**: `arXiv 2026`
- **级别**: `L1` ｜ **改进对象**: Control Interface / Observation（评审通道） ｜ **改进载体**: 评分器（复用 VLA 表征）
- **骨干**: 冻结 VLA 编码器 + 评分头 ｜ **执行**: 🤖real ｜ **核验**: ✅ verified ｜ **开源**: —

## 一句话
把冻结 VLA 的中间表征直接拿来当"任务是否成功"的自动评分器，减少人工打标。

## 机制
VLA 编码器输出 → 轻量评分头 → 给 rollout 打成功/进展分。它解决的是**评测侧的标注成本**，不是策略侧的改进；论文自述尚未接回持续的策略改进回路（TRL4 demo）。

## 新增的可执行单元
无。

## 评测与数字
与人工评分的相关性、以及在下游筛选上的可用性；本仓库未收录具体数字。

## 局限 · 为什么定这一级
它提供的是 L2/L3 回路里"验证器"那一块零件，自己不成回路 → L1。放在本仓库是因为**诚实验证**是自进化的瓶颈：没有便宜的自动评分，就没有可持续的自我改进。
