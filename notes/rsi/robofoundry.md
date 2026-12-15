# RoboFoundry: System-as-Policy Evolution for Self-Learning Embodied Agents

- **arXiv**: [2609.32862](https://arxiv.org/abs/2609.32862) · **venue**: `arXiv 2026`
- **级别**: `L3`（含 L2） ｜ **改进对象**: Harness & System ｜ **改进载体**: 分层技能面（原子技能 + 组合）
- **骨干**: LLM agent（code-as-policy） ｜ **执行**: 🤖real ｜ **核验**: ✅ 全文 ｜ **开源**: —

## 一句话
"系统即策略"：分层技能面上新增原子技能和组合（如 `pick_and_place_sim_object`），上下文面负责 SAVE/RETRIEVE/UTILIZE 的调度。

## 机制
技能面分两层（原子 / 组合），演化时新增技能条目；上下文面把成功经验存起来、按能力条件检索；晋升用 **capability-conditioned held-out**——只有"当前能力下留出集也过"才保留。

## 新增的可执行单元
有：新的原子技能与组合技能。

## 评测与数字
EmbodiedBench 上比 GPT-5.5 高 **27.8%**。

## 局限 · 为什么定这一级
技能面扩张 → L3；调度部分是 L2。它的贡献在**晋升门控的设计**（能力条件化留出），这比"跑一次成功就留下"稳得多，但仍不改"如何决定改什么"。
