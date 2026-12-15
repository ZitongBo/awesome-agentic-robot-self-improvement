# CycleVLA: Proactive Self-Correcting VLA via Subtask Backtracking and MBR Decoding

- **arXiv**: [2601.02295](https://arxiv.org/abs/2601.02295) · **venue**: `arXiv 2026`
- **级别**: `L1` ｜ **改进对象**: Control Interface / Observation ｜ **改进载体**: 推理时策略（回溯 + 解码）
- **骨干**: VLA（不改权重） ｜ **执行**: 🤖real ｜ **核验**: ✅ verified ｜ **开源**: 📂open

## 一句话
在子任务边界预测"即将失败"，然后回退到上一个子任务边界重试，重试时用 MBR 解码挑更稳的动作。

## 机制
子任务分段 → 边界处做前兆失败预测 → 预测失败则 backtrack 到该边界 → 多次采样后按 MBR（minimum Bayes risk）选动作块。全部发生在推理时，不训练、不改权重。

## 新增的可执行单元
无。是同一策略在时间轴上回退与重采样。

## 评测与数字
真机长程操作上的自纠正收益；本仓库未收录逐任务数字。

## 局限 · 为什么定这一级
"会回头看"但不会"记住回头看学到的东西"：跨 episode 无留存 → L1。它说明**推理时的自我纠正再精巧也不升级别**，这正是本仓库把 L1/L2 分开的原因。
