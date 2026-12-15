# REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction

- **arXiv**: [2306.15724](https://arxiv.org/abs/2306.15724) · **venue**: `CoRL 2023`
- **级别**: `L1` ｜ **改进对象**: Control Interface / Observation ｜ **改进载体**: prompt（失败摘要）
- **骨干**: 多模态 LLM ｜ **执行**: 🤖real ｜ **核验**: ✅ verified ｜ **开源**: 附带 RoboFail 数据集

## 一句话
先做多模态"失败摘要"，再让 LLM 定位原因、给纠正计划——把"为什么失败"显式写成一段人可读的文本。

## 机制
子目标轨迹 → 视觉+语言摘要（每步发生了什么）→ 分层失败解释（子目标级 / 步骤级 / 原因级）→ LLM 生成纠正计划。附带的 **RoboFail** 数据集是这条线最早的失败解释标注资源。

## 新增的可执行单元
无。纠正计划由既有原语组成。

## 评测与数字
失败解释与纠正的人工/自动评测，以及 RoboFail 上的基准结果；本仓库未收录逐项数字。

## 局限 · 为什么定这一级
解释与纠正都止于当前 episode → L1。但它把"诊断"从二值成功信号升级为自然语言因果说明，是 L3/L4 系统里 diagnosis 模块的直接前身。
