# Axiom-0: Hierarchical Self-Refinement for Vision-Language-Action Policies

- **arXiv**: [2610.14155](https://arxiv.org/abs/2610.14155) · **venue**: `arXiv 2026 tech report`（4Axiom Robotics「第四定律机器人」，2026-10-09）
- **级别**: `L2`（权重型） ｜ **改进对象**: Model & Policy ｜ **改进载体**: 权重（表征与接口精修）
- **骨干**: Xiaomi-Robotics-1 的 VLM–DiT 架构（公开 checkpoint 初始化） ｜ **执行**: 🧪sim（RoboCasa365） ｜ **核验**: ✅ 全文 ｜ **开源**: —（未发布 Axiom-0 代码/权重，仅复用小米公开 checkpoint）

## 一句话
两条精修通道——VLM 内部表征精修（IVRR，训练期一致性监督）与 VLM–动作接口精修（VAIR，推理期递归精修 conditioning）——把已有 VLA 磨得更准；这是 4Axiom 迈向 SRSI（Safe Recursive Self-Improvement）的第一步，但离"自我改进"还差整条闭环。

## 机制
- **IVRR**（训练期）：选若干 VLM 中间层，用可学习投影 G_l 对齐到空间基础模型（spatial foundation model）的参考特征，一致性损失与动作损失联合训练；两阶段（16k 步全量 + 2k 步联合 VAIR/DiT）。
- **VAIR**（推理期）：把 conditioning 的 value 头合并投影到紧凑潜空间 → **共享参数的 looped Transformer 递归 R 次** → tanh 门控残差修正回 value（key 不动）→ 精修 cache 在 DiT 五步 Euler 采样中全程复用（每 chunk 只付一次递归开销）。
- 推理时**参数全冻结**：VAIR 的"精修"只是前向计算里的递归变换，不是学习。

## 新增的可执行单元
无。是"同一个动作做得更准"。

## 评测与数字
- **RoboCasa365 target-50**（50 任务 × 50 回合 = 2500 回合，作者自评、待独立复核）：总体 **62.32%**（1558/2500），超 Paimon-0（58.1）+4.22pp、超 Xiaomi-Robotics-1（57.4）+4.92pp；分片 86.22 / 60.12 / 37.62（Atomic-Seen / Composite-Seen / Composite-Unseen）。
- **消融**：IVRR 单独 60.32%（+2.92）、VAIR 单独 60.76%（+3.36）、合体 62.32%（+4.92）——两组件互补。
- **开销**：均值延迟 133.25→135.55ms（**+1.73%**），参数 +14.7M（+0.287%）。

## 局限 · 为什么定这一级（⚠️ 全文核验后改判候选）
全文核验推翻了旧版笔记的一个关键论断。旧版说"与 MEDAL++/VLAW 的区别在于**有一个 agent 决定改哪一层、怎么改**"——**论文自述并不支持**：Discussion 明写 "*It refines conditioning with fixed parameters before acting; it does not yet diagnose failures, revise its own policy, or validate and adopt updates autonomously*"，执行反馈学习、跨更新可靠性、更广验证全部是 future work。它与被移出的纯优化器工作的边界因此**重新变模糊**：IVRR/VAIR 是固定的两阶段训练配方 + 固定的推理期递归，没有"诊断→决定改什么→产出改动"的 agent 闭环。**建议移出清单，等用户确认前保留于此**；若确认收编标准从严，应同步移出并更新 5 处结构文件。当前暂维持 L2（权重型）不动，以符合"未经确认不擅自删"。
