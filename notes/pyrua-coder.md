# PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent

- **arXiv**: [2612.17172](https://arxiv.org/abs/2612.17172) · **v1**: 2026-12-10 · **机构**: 北大 DA Group（Daquan Zhou 组）+ NVIDIA + Magenta Labs
- **路线**: B · 开放 27B RUA，纯仿真后训练、真机零样本实时
- **基座模型**: Qwen3.8-27B（视觉编码器全程冻结） · **动作接口**: Code-as-Action（12 函数 Robot API：5 观测 / 3 感知 / move_to·set_gripper·home·finish）+ 每机器人一张 Embodiment Card
- **环境**: 🧪sim（LIBERO / LIBERO-PRO / RoboDojo / RoboTwin 2.0 / RoboLab-120，三物理引擎四本体）+ 🤖real（未见双臂 Franka Research 3，7 任务族） · **开源**: 📂open（github.com/DAGroup-PKU/PyRUA-Lean/tree/Coder）
- **Verif**: ✅ 全文

## 动机
实时与开放世界看似互斥：泛化靠显式推理（PEAR 每个 EEF 目标前 ~3k token CoT；GPT-6 Astra 最高推理档 22.3s/轮）。作者的洞察：**对显式推理的需求来自动作表示**——EEF 动作编码孤立运动，而可执行代码天然携带空间关系（坐标计算）、时序依赖（行序）、组合逻辑（分支循环），大部分 CoT 是冗余的。

## 架构与机制
- **Code as Action ⊃ EEF as Action**：单个 `robo.move_to` 的 cell 就是一步 EEF-as-Action；平均 1.43 运动命令/cell（49.3% 单步 / 30.3% 动作块 / 20.4% 只看只验），RoboDojo 双臂最多块（2.56/cell）。持久 Python 会话让代码同时是 action、reasoning、memory。
- **RCR（Residual Contextual Reasoning）**：行级语义标注替代独立 CoT，只保留代码表达不了的任务相关上下文——"残差"比全量推理好生成但不可或缺：纯写代码的策略在未见机器人上陷入重复循环。
- **训练**（仅 LIBERO + RoboDojo 两仿真器）：Stage 1 Residual Context Distillation（GPT-6 Astra 成功轨迹 SFT 蒸馏 RCR，关思考）；Stage 2 GRPO + Score Centering、稀疏二值成功奖励（对齐真机无稠密 oracle）。
- **实时本地服务**：robot-code MTP 草稿头 + 等价校验 FP8，单张 48GB RTX 4090 上 **~1s/轮**（比 PEAR 快 14×）。
- **感知栈消融**（全文核验补入）：模型越弱越需要强 harness——Qwen3.8-27B 去标定后 LIBERO-PRO 28.8→**0.0%**；GPT-6.2 Astra 同条件 81.8→77.6%。

## 工具 / 接口
robo.task/state/image/show/camera_meta + locate/segment/back_project + move_to/set_gripper/home/finish；动作结果可被下一行判（`m.reached`、`g.holding`）；跨四仿真+真机共享同一 system prompt，换本体只换 Embodiment Card。

## 评测与结果（全文核验补入）
- 五基准全胜 PEAR，token 少 **18–45×**；同尺寸推理 agent 对照。
- **零样本**：RoboLab-120 **61.2%**、RoboTwin 2.0（未见机器人+物理引擎）**57.1% = 最强 VLA/WAM 的 3.8×**；RCR vs 纯代码 +6.6 / +12.1pp。
- **真机**（零真机数据）：7 任务族（白板绘图/语义玩具分类/图像引导杂物搜索/玻璃器皿/积木摆放/双臂折毛巾/桌面整理），goal-image stacking 7/10、clutter search 8/10。

## 关键结论与局限
"开放世界要的不是更多显式推理，而是更有表达力的动作表示 + 残差上下文"——这句是 RUA 路线的纲领性论断。局限（作者自述+全文）：训练只覆盖两仿真器；真机五试级规模；稀疏奖励下 RL 收益边界未细拆。

## 与自改进的关系
训练在离线仿真完成，部署后无在线自改进闭环 → 不进 L1–L4 分级，作为 RUA 能力基线归档。但它是本库 L2/L3 系统**可负担的执行体底座**：1s/轮、开源权重、代码可改——自进化回训的成本线被它和 Fast-RUA 一起压穿。
