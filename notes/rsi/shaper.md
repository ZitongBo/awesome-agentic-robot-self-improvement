# SHAPER: Self-Evolving Embodied Agents via Skill-Harness Evolution

- **arXiv**: [2608.11350](https://arxiv.org/abs/2608.11350) · **venue**: `arXiv 2026`
- **级别**: `L3` ｜ **改进对象**: Harness & System ｜ **改进载体**: 代码（技能 + context-code harness）
- **骨干**: LLM agent（code-as-policy） ｜ **执行**: 🧪sim ｜ **核验**: ✅ verified ｜ **开源**: —

## 一句话
不训练、只进化：可复用技能和"上下文-代码"harness 一起做 train-free 的演化。

## 机制
技能 = 可执行代码片段；harness = 组织上下文与调用顺序的代码。演化循环用目标环境 rollout 作为适应度，变异/选择同时作用于技能库与 harness。全程没有梯度。

## 新增的可执行单元
有：演化出的新可复用技能。

## 评测与数字
目标环境 rollout 上的成功率增益；本仓库未收录逐任务数字。

## 局限 · 为什么定这一级
技能与 harness 同时演化是它比单纯"记忆进化"更进一步的地方 → L3。但适应度就是任务成功率，没有留出门控、也没有对"如何演化"本身做修订。
