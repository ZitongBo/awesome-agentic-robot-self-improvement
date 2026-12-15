# Zetta: Closed-Loop Embodied Harness for Self-Evolving Physical Intelligence

- **arXiv**: [2608.16590](https://arxiv.org/abs/2608.16590) · **venue**: `arXiv 2026`
- **级别**: `L3`（含 L2 调度） ｜ **改进对象**: Harness & System ｜ **改进载体**: 代码（critic / recovery / tool 三件套）
- **骨干**: 冻结 VLA ｜ **执行**: 🧪sim ｜ **核验**: ✅ 全文 ｜ **开源**: 📂open

## 一句话
harness 的三个部件（critic、recovery、tool）全是代码，在线演化，最终合成出**超出基座 VLA 能力**的动作：GraspGen 重抓、CAP 稳定放置、阻抗控制。

## 机制
闭环：执行 → critic 判失败类型 → recovery 选恢复 → tool 生成/修复代码 → 重跑。critic 单独看是 L2 性质（只监视不执行），真正升级的是 tool 层合成出新的可执行动作。两阶段留出集协议：先留出任务、再留出布局。

## 新增的可执行单元
有：GraspGen 重抓、CAP 稳定放置、阻抗控制——作者原话 "beyond the base VLA's capabilities"。

## 评测与数字
LIBERO-Pro **34.5% → 90.8%**，**11.1×** 加速。

## 局限 · 为什么定这一级
L2 的调度 + L3 的新动作混合 → 判 L3，L2 部分单独标注。合成动作的**触发条件**靠人写的 critic 分类，所以它扩张能力但不改进"如何决定扩张什么"。
