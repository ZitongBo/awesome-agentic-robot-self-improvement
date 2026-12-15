# RoboACE: Adversarial Co-Evolution for Robot Self-Improvement

- **arXiv**: [2611.13034](https://arxiv.org/abs/2611.13034) · **venue**: `arXiv 2026`
- **级别**: `L3` + **`L4` 下沿** ｜ **改进对象**: Diagnostic / Meta mechanism（课程侧） ｜ **改进载体**: 课程 harness + 执行 harness
- **骨干**: 冻结 GPT-6.1 / SAM 3 / π0.5（🧊frozen） ｜ **执行**: 🧪sim ｜ **核验**: ✅ verified（摘要级；数字取自摘要与条目表） ｜ **开源**: 📂open

## 一句话
课程 harness（练什么）与执行 harness（怎么干）对抗式交替更新，"练什么"的选择程序本身也被修订。

## 机制
执行 harness 出表现 → 课程 harness 按薄弱点生成新练习 → 两者交替对抗演化 → 练习选择程序（不是具体练习）被改写。外部优化器固定。

## 新增的可执行单元
有（执行 harness 的能力扩张）。

## 评测与数字
LIBERO 上演化、冻结后部署：LIBERO-PRO **74.0%**（比初始 **+15.0**，比单独 π0.5 **+13.5**）；LIBERO-X **30.5%**。

## 局限 · 为什么定这一级
改的是"选什么练"这条元规则 → 触及 L4 下沿；但外部优化器（训练/评估）固定，所以仍是下沿。LIBERO-X 只有 30.5% 说明跨分布迁移还很弱。
