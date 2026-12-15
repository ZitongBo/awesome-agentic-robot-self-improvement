# ETA / OpenETA: A New Agentic Paradigm for Embodied Tasks

- **arXiv**: [2608.03924](https://arxiv.org/abs/2608.03924) · **venue**: `arXiv 2026`
- **级别**: `L3` ｜ **改进对象**: Harness & System ｜ **改进载体**: 技能 / 经验（Planner–Interface–World 回路）
- **骨干**: LLM planner + 接口层 + 世界模型 ｜ **执行**: 🤖real ｜ **核验**: ✅ verified ｜ **开源**: 📂open

## 一句话
Planner–Interface–World 三段回路把交互转成可复用技能与经验；范式本身比它的数字更值得读。

## 机制
planner 出意图 → interface 把意图翻成可执行调用 → world 给结果 → 结果被抽成技能/经验条目。四道晋升门（工具成功 ≠ 位置到达 ≠ agent 声称完成 ≠ 任务真完成）是它对"诚实验证"的主要贡献。

## 新增的可执行单元
有（技能/经验条目）。

## 评测与数字
⚠️ **自我改进在其自身实验中产生零次晋升**；作者明确说明结论是关于控制结构而非性能提升。这一点必须写进笔记，否则容易把范式当成成绩。

## 局限 · 为什么定这一级
机制上有能力扩张的通道 → 按机制判 L3；但"零晋升"意味着在这篇的实验里通道没打开。它是本仓库"机制优先、但不隐去实证空缺"的示例条目。
