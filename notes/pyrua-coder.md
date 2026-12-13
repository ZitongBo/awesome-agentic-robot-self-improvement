# PyRUA-Coder 1.0: Open Robot-Use Agent with Residual Context Distillation and RL

- **arXiv**: [2612.17172](https://arxiv.org/abs/2612.17172) · **v1**: 2026-12-10 · **机构**: 北大 DA Group + NVIDIA + Magenta Labs
- **路线**: B · 开放 27B RUA，纯仿真训练后可真机零样本运行
- **基座模型**: 27B code-action agent（Residual Context Distillation + RL 训练） · **动作接口**: code 作为 action / reasoning / memory 的共享表示
- **环境**: 🧪sim（LIBERO / RoboDojo / RoboTwin 2.0 / RoboLab-120）+ 🤖real（双臂 Franka Research 3） · **开源**: 📂open（开放权重方向）
- **Verif**: ✅ verified（摘要）

## 动机
现有 RUA 多为冻结闭源模型 + 手写 harness；开放权重 agent 缺一套可再训练的 code-action 范式，且推理成本/时延高。目标是用仿真训练得到一个开放、低时延、可真机跑的 RUA。

## 架构与机制
- **Code 统一表示**：代码同时承载 action、reasoning、memory。
- **RCR（Residual Contextual Reasoning）**：用行级语义标注替代独立 CoT，压缩推理上下文。
- **训练**：Residual Context Distillation + RL；训练数据纯仿真。
- **统一 Robot API**：12 个 Python 函数；可换 Embodiment Card 适配本体。

## 工具 / 接口
12 函数统一 API；Embodiment Card；四仿真 + 真机双臂同一接口。

## 评测与结果
- token 消耗低 **18–45×**；约 **1 s/推理轮**。
- 两个未见基准零样本 **+6.6 / +12.1pp**。
- RoboTwin 2.0（未见机器人 + 物理引擎）**57.1%**，达最强 VLA/WAM 的 **3.8×**。
- 零样本真机实时运行。

## 关键结论与局限
- 首个仿真后训练的 27B code-action agent；低成本推理是相对冻结前沿模型的主要卖点。
- 真机规模与长程任务复杂度未在摘要展开；蒸馏数据的仿真覆盖边界待查。

## 与自改进的关系
训练在离线仿真完成，部署后**未见在线自改进闭环**；对照准则属离线训练产物，本清单口径下不进 L1–L4 自改进分级，作为 RUA 能力基线归档。
