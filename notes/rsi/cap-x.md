# CaP-X: Benchmarking and Improving Coding Agents for Robot Manipulation

- **arXiv**: [2603.22435](https://arxiv.org/abs/2603.22435) · **venue**: `arXiv 2026`
- **级别**: `L3`（CaP-RL 变体动权重） ｜ **改进对象**: Harness & System ｜ **改进载体**: 代码（新技能）+ 可选 RL 权重
- **骨干**: coding agent ｜ **执行**: 🤖real ｜ **核验**: ✅ verified ｜ **开源**: 📂open

## 一句话
既是基准也是方法：CaP-Agent0 从执行反馈中合成新技能，CaP-RL 再叠一层权重级更新。

## 机制
CaP-Agent0：写代码 → 执行 → 从错误信息与新观测合成新技能 → 入库。CaP-RL：把成功轨迹拿去做 RL，直接改策略权重。两件事分开报告，本仓库也分开标注。

## 新增的可执行单元
有（CaP-Agent0 合成新技能）。

## 评测与数字
CaP-Bench 上的成功率与跨任务迁移；本仓库未收录具体数字。

## 局限 · 为什么定这一级
同一篇里 L3（新技能）与权重更新（CaP-RL，次要标签）并存，判 L3 并把权重部分单列。作为基准，它给这条线提供了"代码智能体在操作任务上到底能到哪"的公共刻度。
