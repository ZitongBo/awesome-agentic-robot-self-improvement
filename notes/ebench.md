# EBench Diagnosis: Profiling a Frontier Agent — From Direct Control to Harness with Policy

- **arXiv**: [2610.35832](https://arxiv.org/abs/2610.35832) · **v1**: 2026-10-26 · **机构**: 上海 AI Lab + 上交 + 复旦 + 浙大（Xing Gao 通讯）· 项目页 internrobotics.github.io/EBench-Astra-Tech-Report
- **路线**: D · 同观察协议两配置对照诊断（direct control / harness-with-policy vs 后训练 VLA·WAM）
- **基座模型**: GPT-6-Astra（agent 核心） · **动作接口**: direct-control（EEF/底盘/夹爪命令）vs 委派 π₀.₅（VLA）或 InternW0-Δ（WAM）
- **环境**: 🧪sim（EBench 诊断操作基准，510 测试回合） · **开源**: —（技术报告 + 项目页）
- **Verif**: ✅ 全文

## 动机
前沿 MLLM 免机器人训练可直接控机，但与后训练 VLA/WAM 在各类操作需求下孰强孰弱、harness 委派策略如何互补——缺一份同观察协议、逐任务组、逐泛化维度的对照剖析。

## 架构与机制
- **公平协议**：agent 与后训练策略吃**同样的 RGB + 本体观测**（无深度/标定/GT）；每任务仅一次单样本 ICL（GPT-6-Astra 从单条训练回合标注的任务描述）；510 测试回合全覆盖。
- **两配置**：direct control（agent 自己出 waypoint）；harness with policy（沿 Harness VLA 设计，动作集加 `A_pol` 策略调用，可取回标注示范）。
- 形式化给出 agent (F,H) 闭环定义，把 harness 三元组（prompt/观测接口/工具集）显式化——与本库 Scope rule 的"两类决策"判据同构。

## 评测与结果（全文核验补入）
- **Direct control**：总 SR **46.7%**、阶段完成度 0.654，胜过 6600 条域内示范训练的 Qwen-RobotManip 与 π₀.₅；**短程 73.2%（全场第一）**、四种泛化维度波动最小、零样本完成两策略都挂的组合新指令。短板鲜明：长程 **27.3%**、桌面操作 **20.0%**、高精度接触 **11.3%**。
- **Harness with policy**：总 SR **53.0%**（π₀.₅）/ **56.0%**（InternW0-Δ，超全部对照后训练策略），单次成功 token 成本**降一半以上**。
- **三类松散协调失败**（全文核验补入）：agent 在策略本来就做不成的任务上仍大量委派；策略按固定任务指令跑、不吃 agent 子目标；agent 接回控制时常不维护已抓握物 → 掉落增多。高精度接触是两组件共同天花板。

## 关键结论与局限
这是 RUA 路线上"direct vs 委派"最干净的能力边界画像：agent 强在视觉接地、回合内恢复与泛化稳健，弱在接触几何与长程累积。局限（作者自述）：单基准单模型；ICL 示范来自训练回合；委派边界（何时该叫策略）未给出学习方法。

## 与自改进的关系
**诊断研究**，无部署后自改进闭环，不进 L1–L4。Future work 明确点出 "grounding exploratory experience into reusable memory and tools" 与"把探索/纠正策略蒸给小策略"——是 RSI 路线的预留位；本文价值在于给出改进前的边界基线数字。
