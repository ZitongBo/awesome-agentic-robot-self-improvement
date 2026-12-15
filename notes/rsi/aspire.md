# ASPIRE: Agentic Skills Discovery for Robotics

- **arXiv**: [2607.00272](https://arxiv.org/abs/2607.00272) · **venue**: `arXiv 2026` · **机构**: NVIDIA GEAR
- **级别**: `L3` ｜ **改进对象**: Skills & Behaviors ｜ **改进载体**: 代码（code-as-policy 技能库）
- **骨干**: 前沿 VLM agent（权重不动） ｜ **执行**: 🧪sim + 🤖real ｜ **核验**: ✅ 全文 ｜ **开源**: 📂open

## 一句话
从逐原语的多模态轨迹里诊断失败，改写 code-as-policy，再把反复有效的写法蒸馏成**可复用技能**存进库。

## 机制
coordinator–actor 结构：actor 写代码、按原语粒度回传轨迹；coordinator 诊断"哪个原语崩了、为什么"→ 合成代码修复 → 重跑 → 通过的实现被提升为命名技能（如 Multi-Angle Approach），后续任务检索复用。改进发生在代码与技能库，权重全程不动。

## 新增的可执行单元
有：新的代码技能（多角度接近这类此前做不到的姿态族），跨任务可检索。

## 评测与数字
LIBERO-90 训练 → LIBERO-Pro Long **zero-shot 31% vs 4%**（留出种子）。

## 局限 · 为什么定这一级
技能是新的可执行单元 → L3。但"改哪个技能、怎样算通过"的判定逻辑是手写的，没有自我修订 → 不触 L4。另一点：技能在独立种子上学、两次修订之间不看目标场景（ORA 的对照指出过），迁移范围有限。
