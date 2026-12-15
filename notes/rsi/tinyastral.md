# TinyAstral: Transferring Self-Evolving Harnesses to Tiny Generalist Manipulation Agents

- **arXiv**: [2610.41216](https://arxiv.org/abs/2610.41216) · **venue**: `arXiv 2026`
- **级别**: `L3` ｜ **改进对象**: Harness & System ｜ **改进载体**: harness 代码 → 蒸馏进 4B 学生
- **骨干**: 前沿 LLM 编辑冻结教师 + 4B 学生 ｜ **执行**: 🧪sim ｜ **核验**: ✅ verified ｜ **开源**: —

## 一句话
前沿 LLM 改一个冻结教师的 harness，每次编辑都要过配对统计检验；改好的 harness 再蒸馏进 4B 小模型。

## 机制
编辑提议 → 配对统计检验（不是看均值涨没涨，而是看差异是否显著）→ 接受/拒绝 → 收敛后把 harness 行为蒸馏进 4B 学生。两级价值：harness 可演化 + 可下沉到小模型。

## 新增的可执行单元
有（harness 演化带来的新执行路径）。

## 评测与数字
RoboTwin **33.4% → 63.6%**；4B 学生 **62.8%**（几乎无损）。

## 局限 · 为什么定这一级
"配对统计检验"是这条线里少见的严格性设计，值得抄。但它只证明小模型能继承 harness，没有证明 harness 自身能改进"改进方式"。
