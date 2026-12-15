# ENPIRE: Agentic Robot Policy Self-Improvement in the Real World

- **arXiv**: [2606.19980](https://arxiv.org/abs/2606.19980) · **venue**: `CoRL 2026`（NVIDIA GEAR）
- **级别**: `L3`（自述"toward RSI"） ｜ **改进对象**: Harness & System ｜ **改进载体**: 训练基础设施代码 + 算法代码（顺带动权重）
- **骨干**: 多机器人集群（1/4/8 台）+ coding agents（Codex GPT-5.5 / Claude Code Opus 4.7 / Kimi Code K2.6） ｜ **执行**: 🤖real ｜ **核验**: ✅ 全文 ｜ **开源**: 🔥weights｜📂 项目页

## 一句话
把"自动复位—验证—跑 rollout"的全套真机基础设施连同训练算法代码一起交给 agent 演化，在机器人集群上无人值守爬成功率——这是"agent 改自己的训练栈"最完整的真机案例之一。

## 机制
两阶段。**EN**（一次性人力成本）：agent 用程序化工具调用构建环境接口——安全边界、自动 reset、自动验证/credit assignment，按人评精修后冻结为不可变 API。**PIRE**（全自动）：coding agent 拿到任务目标与可写训练代码库，走 文献调研→提算法变体（启发式/工具调用/BC/离线 RL/在线 RL/code-as-policy）→改训练与基础设施代码→评估 的循环，真机验证信号直接当 reward；E 模块支持 N agent × N 机器人异步测 N 个假设，经 Git 自发互相 cherry-pick/合并配方。另提 MRU/MTU（机器人/Token 利用率）度量物理 autoresearch 效率。

## 新增的可执行单元
有：演化出的训练/执行代码带来新策略行为；EN 阶段产出的环境接口本身也是新可执行工具。

## 评测与数字
真机灵巧操作：PushT、插针入盒（4mm 间隙）、剪扎带、GPU 插入——前沿 coding agent 自主把策略爬到 **99%** 成功率级别；插针收敛到 100% 快于前沿 human-in-the-loop 方法。单 agent hill-climb 时间线（PushT 启发式学习）：BC 正则 +10.8pp、在线 RL 混示范 +3.8pp、调 BC 项权重 +8.4pp、batch 1024→512 +0.9pp、补偿控制器 +1.3pp。集群扩展：PushT 1→8 agent 达 1.0 归一分从约 5h → 约 2h；插针达近满分从 >1.5h → 约 40min。含 RoboCasa 仿真结果。

## 局限 · 为什么定这一级
按机制升 L4 只差一步：**没有证据表明它改进了"如何决定改什么"**——晋升仍由固定评估脚本裁决。另注意两个真机约束：环境接口（reset/verify）是人工参与的一次性产物，验证信号质量决定整条链上限；99% 是固定重试数下的单次成功率口径。
