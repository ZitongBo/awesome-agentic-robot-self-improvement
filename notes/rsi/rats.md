# RATs: Playful Agentic Robot Learning

- **arXiv**: [2606.19419](https://arxiv.org/abs/2606.19419) · **venue**: `arXiv 2026`
- **级别**: `L3` ｜ **改进对象**: Skills & Behaviors ｜ **改进载体**: 持久技能库 + 失败记忆（从自导玩耍蒸馏）
- **骨干**: VLM agent（code-as-policy，CaP-Agent0 系） ｜ **执行**: 🧪sim（LIBERO-PRO / MolmoSpaces / RoboSuite）+ 🤖real 迁移 ｜ **核验**: ✅ 全文 ｜ **开源**: 📂open

## 一句话
让机器人在下游任务到来之前自己"玩"：自导提出可学的探索任务 → 写代码策略执行 → 蒸馏成带可靠性分级的持久技能库；玩出来的技能即插即用进别的 agent。

## 机制
多 agent 分工：任务提议（新颖但可学）、规划执行代码策略、逐步验证、失败诊断（稠密步级反馈）、重试；成功 → 抽取自包含参数化 helper 函数入库（experimental），失败 → 蒸馏成紧凑 lesson 入失败记忆。技能三级生命周期：**experimental → verified**（≥3 次使用且经验成功率 ≥0.5，Wilson 下界排检索优先级）**→ deprecated**（≥10 次使用且成功率 ≤0.2，默认隐藏，可降级）。每 K=5 轮记忆整编（合并重复技能/lesson）；反复失败暴露能力缺口时 Skill Proposer 从原语起草候选 helper。测试期冻结库、按需检索注入。

## 新增的可执行单元
有：技能库条目（从成功执行中抽取的 helper 函数）——下游任务里原本做不到的动作。

## 评测与数字
LIBERO-PRO 60 个 held-out 任务 × 10 初值 = 600 trials：CaP-Agent0 23.2% → RATs **43.8%**（+20.6pp；最强 VLA 基线 π0.5 仅 12.8%）；增益最大在 object splits（61.0/63.0%）。MolmoSpaces 400 trials：21.0→**38.0%**。技能可即插即用：检索进别的 code-as-policy agent，RoboSuite +8.9pp、真机 +8.8pp，不动模型权重。消融（LIBERO-PRO）：No Play 23.2 / Random Play 24.7 / Curious Play 32.3 / Curious Play + RATs 执行 **44.3%**——好奇心必要（随机玩几乎白玩），玩与执行系统互补。MolmoSpaces 同构消融：CaP-Agent0 21.0→25.8，RATs 32.8→38.0。

## 局限 · 为什么定这一级
"无任务标签的自导探索 + 可迁移技能 + 可靠性晋升/淘汰"是 L3 里最接近自主学习的路线，且技能生命周期（experimental/verified/deprecated）已经是微型晋升机制。但任务提议分布与安全边界是人设的，没有对"提议什么值得学"的自我修订 → 不进 L4。
