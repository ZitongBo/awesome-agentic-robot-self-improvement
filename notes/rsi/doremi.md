# DoReMi: Grounding Language Models by Detecting and Recovering from Plan–Execution Misalignment

- **arXiv**: [2307.00329](https://arxiv.org/abs/2307.00329) · **venue**: `IROS 2024`（清华 IIIS + 上海 AI Lab，v1 2023-07-01）
- **级别**: `L1` ｜ **改进对象**: Control Interface / Observation ｜ **改进载体**: prompt / 计划（回合内）
- **骨干**: LLM（GPT-4 / Vicuna-13B）+ 独立 VQA 监视器（BLIP） ｜ **执行**: 🧪sim（Ravens 系 UR5e + 16-DoF 人形仿真） ｜ **核验**: ✅ 全文 ｜ **开源**: —

## 一句话
用一个独立的 VQA 模型**在技能执行中途**按固定频率检查"计划和执行是否还对得上"，一旦违反约束立刻中止当前技能并重规划——不等这一步跑完，更不等任务失败。

## 机制
- **显式约束集**：每个技能按表增删自然语言约束（pick → "+agent holding obj"，goto → "+no obstacle in front"……），约束只随当前步更新。
- **约束检测器**：BLIP VQA 每 Δt 秒逐条问 "Is the {constraint}?"，多视角多时刻集成降误报；任一违反 → 把违反信息写进 prompt → LLM 立即重规划（re-plan 而非重试）。
- **理论分析**：把 misalignment 建模为泊松过程，推导即时重规划省下的期望时间 E(t_w)=λ(μ²+σ²)/2−λμΔt 与消除的临界失败概率 E(P_f)≈λμ−λ²(μ²+σ²)/2——这是该文被引最多的"为什么必须即时"的量化论据。

## 新增的可执行单元
无。恢复动作来自既有能力。

## 评测与数字
全部在**物理仿真**（原文 "physical simulations"；旧版笔记记 🤖real 有误）：
- 机械臂（UR5e 吸盘，Ravens 改）：拾放随机掉落 p=0.3 时四法都 100%，但 DoReMi **3.3s** vs SayCan 6.6 / CLIPort·IM 4.0——省的是恢复时间；堆叠 n=3.0 噪声 + 掉落 p=0.1 最难档：**50%** vs IM 42 / CLIPort 33 / SayCan 21，耗时 26.8s vs 40.2/42.8/48.0。
- 人形（16-DoF，RL 运动 + DeepMimic 操作）：搬运掉箱 p=0.02：92% vs IM 88 / SayCan 61；穿越障碍林 d=0.6：**90%** vs SayCan·IM 各 40%——"发现障碍立刻绕"的即时性红利最直观。
- 基线对比设计干净：SayCan=开环、CLIPort=步尾成功检测+原样重试、Inner Monologue=步尾重规划，三级递进恰好隔离出"执行中途介入"的贡献。

## 局限 · 为什么定这一级
检测阈值（Δt）与约束表都是手设的，零样本 VQA 不可靠（靠集成兜底），且状态不跨回合 → L1。它的历史地位是把"**执行中途的计划-执行对齐**"变成显式对象：约束集+独立监视器这一对设计后来被大量系统以"编译监视器/entry condition"等形式继承（AgentChord、Baton 皆其直系后代）。
