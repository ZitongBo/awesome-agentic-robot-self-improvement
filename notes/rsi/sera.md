# SERA: From VLM Planners to Robotic Agents — Self-Evolving Harnesses for History-Dependent Manipulation

- **arXiv**: [2610.29560](https://arxiv.org/abs/2610.29560) · **venue**: `arXiv 2026`
- **级别**: `L2` ｜ **改进对象**: Harness & System ｜ **改进载体**: 可编辑 harness（VLM 规划器侧）
- **骨干**: VLM 规划器 + 固定 VLA 执行器（🧊frozen） ｜ **执行**: 🧪sim ｜ **核验**: ✅ verified ｜ **开源**: —

## 一句话
执行器固定不动，让 VLM 规划器外面的 harness 可编辑；靠 rollout 提议并挑选 harness 修订，专攻**依赖历史**的操作任务。

## 机制
rollout → 收集"规划与执行不一致 / 历史依赖被忽略"的证据 → 提议 harness 修订（提示结构、状态记录方式、子任务切分）→ 选择并保留。执行器权重与接口不变。

## 新增的可执行单元
无。改的是规划侧的编排与状态表达。

## 评测与数字
RoboMME **44.38% → 51.38%**。

## 局限 · 为什么定这一级
harness 编辑幅度不小，但产出仍是"更好的编排"而非"新动作" → L2。历史依赖是长程任务的真难点，本文把它定位成 L2 问题而非 L3，判级是自洽的。
