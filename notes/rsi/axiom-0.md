# Axiom-0: Hierarchical Self-Refinement for Vision-Language-Action Policies

- **arXiv**: [2610.14155](https://arxiv.org/abs/2610.14155) · **venue**: `arXiv 2026`
- **级别**: `L2`（权重型） ｜ **改进对象**: Model & Policy ｜ **改进载体**: 权重（表征与接口精修）
- **骨干**: VLA ｜ **执行**: 🤖real ｜ **核验**: ✅ verified ｜ **开源**: 🔥weights

## 一句话
两条精修通道——VLM 内部表征精修（IVRR）与 VLM–动作接口精修（VAIR）——把已有策略磨得更准。

## 机制
IVRR 在 VLM 内部做层级化的表征自精修（迭代改写内部状态）；VAIR 递归精修 VLM 到动作头的接口映射。改动全落在权重与接口，不产生新的可命名动作。

## 新增的可执行单元
无。是"同一个动作做得更准"。

## 评测与数字
RoboCasa365 **62.32%**。

## 局限 · 为什么定这一级
真正的权重级自改进，但没有可命名的能力增量 → L2（权重型）。它和 MEDAL++/VLAW 那类被移出的纯优化器工作的区别在于：**这里有一个 agent 决定改哪一层、怎么改**，只是落点在权重上。
