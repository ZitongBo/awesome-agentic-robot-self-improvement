# Fast-RUA: Post-Training a Real-Time Robot-Use Agent

- **arXiv**: [2612.06021](https://arxiv.org/abs/2612.06021) · **v1**: 2026-12-03 · **机构**: RobotEra RUA Team（顾问 Jianyu Chen 等）
- **路线**: B · 开源模型本地可部署实时 RUA
- **基座模型**: Qwen3.8-27B（非思考模式） · **动作接口**: 持久 Python 会话（CodeAct 式）+ 3D 感知工具（robot.find / robot.measure）
- **环境**: 🧪 LIBERO / RoboDojo / LIBERO-PRO / RoboTwin 2.0 / RoboCasa（SFT 数据）+ 🤖 Franka Research 3 · **开源**: 📂open（github.com/roboterax/Fast-RUA）
- **Verif**: ✅ 全文

## 动机
前沿 RUA 依赖闭源 API 且长推理让单任务拖到几十分钟；开源模型直接当 RUA 又太弱（RoboLab-120 仅 5.4%）。要把空间推算挪出模型、把推理压短，还要让 RL 训得起。

## 架构与机制
- **3D 感知工具 harness**：持久 Python 会话（变量跨调用保留），robot.find 出候选 mask、robot.measure 由深度/轮廓+相机几何估位姿与尺寸——相机内外参、三角化、射线-平面求交全部工具化，模型不再手搓几何。
- **非思考 SFT**：GPT-6 Astra 当教师（4 仿真器、2,793 轨迹 / 306 任务 / 33,932 步），只监督空 thinking 块之后的"简洁推理 + 代码"（每响应 100–300 token，<1s）；等量混入 VQA 数据（target=基座带思考输出）防遗忘。
- **仿真 RL**：LIBERO 上 GRPO（8 条/组，只留成败混合组），简洁推理让 rollout 极便宜。

## 工具 / 接口
goto / look / find / measure + 运动抓取调用；sim 与真机共用同一 Python 工具接口 → 零样本迁移。

## 评测与结果（全文核验补入）
- **LIBERO**：30 个 RL 更新（≈**650 GPU-hours，比 PEAR 省 30×**）收敛 **88.76%**，超 GPT-6 Astra 参考 80.6%（PEAR 直接 RL 收敛 74.4%）。
- **RoboLab-120（held-out）**：harness 基座 20.0% → SFT **42.1%** → LIBERO RL **50.8%**（各阶段全有效）；9B SFT 30.8% 已超 π₀.₅（28.0）。
- **RoboDojo General Pickup（in-domain）**：45/50 = **90.0%**（PEAR 仅 71.2%）。
- **真机零样本**（Franka Research 3，5 未见任务 ×10 回合）：**70%（35/50）** vs 同 harness 基座 18%（9/50）；含手写方程解题+写答案、汉诺塔 7 步长程。
- **通用能力保留**：MMMU 80.78（基座 80.70）基本持平，RealWorldQA −2.27、ERQA −4.25。
- **消融**：harness 单独把 LIBERO step-0 从 1.6% 拉到 ~20%；无 SFT 直接 RL 只 45.0% RoboLab 且推理长度爆炸；CoT 长度惩罚能压短但收敛更慢。

## 关键结论与局限
感知卸载 + 非思考简洁 SFT + 快 RL 是开源 RUA 实时化的直接路径：把 PEAR 的 3 万 GPU 时压到 650，同时亚秒响应。局限（作者自述）：难题规划/失败恢复可能需要按需分配思考（adaptive reasoning 是 next step）；离散 Python 调用不适合力控/灵巧/柔性体；依赖 RGB-D 质量与标定。

## 与自改进的关系
**offline-trained（不评 L 级）**：改进全部发生在训练期（SFT + RL），部署后无改进闭环，与 PyRUA-Coder 同判。它为 L2/L3 系统提供了一个"便宜的可改进执行体"底座——自进化的回训成本正是被它这类工作压下来的。
