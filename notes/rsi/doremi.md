# DoReMi: Grounding Language Models by Detecting and Recovering from Plan–Execution Misalignment

- **arXiv**: [2307.00329](https://arxiv.org/abs/2307.00329) · **venue**: `IROS 2024`
- **级别**: `L1` ｜ **改进对象**: Control Interface / Observation ｜ **改进载体**: prompt / 计划（回合内）
- **骨干**: LLM + 独立 VQA 监视器 ｜ **执行**: 🤖real ｜ **核验**: ✅ verified ｜ **开源**: —

## 一句话
用一个独立的 VQA 模型周期性检查"计划和执行是否还对得上"，一旦不对齐立刻恢复，而不是等任务彻底失败。

## 机制
计划执行中按固定频率取观测 → VQA 判断当前步骤是否仍在计划轨迹上 → 判为 misalignment 就触发恢复（重试/改步/重规划）。关键设计是**监视与规划分离**：监视器不看计划全文，只看"这一步看起来对不对"。

## 新增的可执行单元
无。恢复动作来自既有能力。

## 评测与数字
真机长程任务上的完成率对比（有/无 misalignment 检测）；具体数字本仓库未收录。

## 局限 · 为什么定这一级
检测阈值与恢复策略都是手设的，且状态不跨回合 → L1。"独立监视器"这一件后来被大量 L2 系统继承（监视器本身只算 L2 属性）。
