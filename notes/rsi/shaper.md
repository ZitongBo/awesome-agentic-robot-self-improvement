# SHAPER: Self-Evolving Embodied Agents via Skill-Harness Evolution

- **arXiv**: [2608.11350](https://arxiv.org/abs/2608.11350) · **venue**: `arXiv 2026`
- **级别**: `L3` ｜ **改进对象**: Harness & System ｜ **改进载体**: 文本技能 + context-code harness（权重全程冻结）
- **骨干**: 同一个 frozen 27B VLM 兼任 planner 与 artifact optimizer ｜ **执行**: 🧪sim ｜ **核验**: ✅ 全文 ｜ **开源**: —

## 一句话
权重全程冻结，只演化两样外置产物：可复用**文本技能**和 **context-code harness**，适应度来自目标环境的少量 rollout。

## 机制
技能是程序性指导文本（自然语言 / 操作配方 / 失败恢复规则 / 任务分解策略），**不是代码**；harness 决定给 planner 看哪些观测、历史动作、执行反馈以及怎么组织（含证据感知的稀疏视觉记忆：从全历史挑 ≤3 个信息量大且多样的关键帧 + 确定性 focus crop）。同一个 frozen 模型用两套 prompt 分饰两角：交互时当 planner，演化时当 artifact optimizer，从 rollout 的轮级/回合级诊断里抽出"文本梯度"，先改技能、再改 harness，沙箱验证 + top-K 选择。全程无梯度。

## 新增的可执行单元
有：演化出的技能与 harness 都是跨 episode 留存、可命名、可复用的外置产物。受控案例：seed skill 在部分执行后反复重发同一取书指令直到超时，evolved skill 检测"无进展"后换指令、识别书已离开书架，3 轮 planner 内 297 环境步拿到 reward 1.0。

## 评测与数字
VLABench（4 个 200-episode split）：direct VLA 23.25% → 同数据 SFT 24.00% → Seed Agent 28.25% → skill-only 33.50% / harness-only 30.50% / 全量 SHAPER **34.50%**（超 seed +6.25、超 SFT +10.50）。TTS 基线不复现该增益：MG-Select / VOTE 在 VLA 级 21.38 / 22.00%（低于直接 VLA），seed-agent 级 24.38 / 23.50%。ESI-Bench（固定 231 题子集）：micro/macro 32.5/31.2 → skill-only 41.1/38.6 → 全量 **49.8/42.9**，macro 数值高于 GPT-5 PS 参照 40.3（外部对比、非配对）。类别级：镜面反射 20.0→60.0%、空间关系 37.3→54.9%、感知锚定 59.2→69.4%；但动作排序 40.0→20.0%（仅 5 题）、枚举感知 33.3→27.8%。消融不可加：harness-only 把 C3 从 40.0 抬到 46.0，但 full 与 skill-only 都是 50.0，作者自己要求按"完整配置"而非独立效应读这些行。

## 局限 · 为什么定这一级
技能与 harness 都留得下、可复用，且受控案例把原本必败的回合变成功 → L3。不进 L4：没有独立晋升门控（只有沙箱验证 + top-K），"先技能后 harness、top-K"这套演化算法本身是写死的；作者自述跨本体迁移与真机验证留待未来。
