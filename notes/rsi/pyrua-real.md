# PyRUA-REAL: Robot Exploration and Adaptive Learning through RSI in the Real World

- **arXiv**: [2611.06768](https://arxiv.org/abs/2611.06768) · **venue**: `arXiv 2026`
- **级别**: `L3` ｜ **改进对象**: Harness & System ｜ **改进载体**: 程序 + 事实/失败记录/可复用代码
- **骨干**: researcher agent + engineer agent（🧊frozen） ｜ **执行**: 🤖real（双臂 Franka） ｜ **核验**: ✅ verified ｜ **开源**: —

## 一句话
两个 agent（研究员 + 工程师）在真机双臂 Franka 上反复试，最后**产出的程序不需要 LLM**：7/8 任务得到无模型程序。

## 机制
researcher 提假设/定实验，engineer 写程序并跑 → 失败记录与可复用代码入库 → 迭代 → 收敛后程序被固化，部署时不调模型。"agent 只在开发期存在"是它最锋利的设计选择（省 token、可审计）。

## 新增的可执行单元
有：可复用技能/程序，且能跨任务迁移（**40.0% vs 21.3%** 无技能库）。

## 评测与数字
7/8 真机任务产出无模型程序；堆叠周期 **285 → 156 s**；RoboDojo 42 任务 **84.42%**（注意：种子与其他基线不同，不可直接横比）；跨任务 **40.0% vs 21.3%**。

## 局限 · 为什么定这一级
"开发期 RSI + 部署期零模型"是很工程化的路线，代价是环境一变就要重开发。91.1% 这个聚合数字是**所有开发尝试**上的统计，别当单次成功率读。
