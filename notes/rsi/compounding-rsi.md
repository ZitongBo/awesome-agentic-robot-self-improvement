# Compounding Physical RSI: Turning Execution Failure into Inherited Capability

- **arXiv**: [2611.06654](https://arxiv.org/abs/2611.06654) · **venue**: `arXiv 2026`
- **级别**: `L2`（权重型） ｜ **改进对象**: Model & Policy ｜ **改进载体**: 权重（行为正则离线 RL + 插值）
- **骨干**: 策略模型 ｜ **执行**: 🧪sim ｜ **核验**: ✅ verified ｜ **开源**: 🔥weights

## 一句话
把失败追到"哪一段崩的"，用行为正则离线 RL 局部精修，再在新旧权重之间插值，防止遗忘。

## 机制
失败分段归因 → 只对崩掉的那一段采数据 → 行为正则（KL 约束在原策略附近）离线 RL → 权重插值（避免灾难性遗忘）→ 新策略继承旧能力。自述为 RSI，但改进的是**已有任务的表现**。

## 新增的可执行单元
无。

## 评测与数字
RoboDojo-Sim 42 任务：score **26.15**，约 **20% SR**。

## 局限 · 为什么定这一级
"compounding"体现在不遗忘而不是新增能力 → L2。名字里的 RSI 与机制不符，是本仓库坚持"机制优先于自称"的典型例子。
