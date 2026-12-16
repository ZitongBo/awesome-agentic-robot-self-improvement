# X-Harness: Toward Agentic Robotics — A Large-Scale Study of Harness Design for Robot-Use Agents

- **arXiv**: [2611.34778](https://arxiv.org/abs/2611.34778) · **v1**: 2026-11-25（核验版；笔记旧记 v2 12-07） · **机构**: Emory（Yuxiang Lai、Liang Zhao 组）+ USC + UCSB + U Florida + UAB + OSU
- **路线**: D · 大规模受控诊断研究（harness × VLM × VLA/WAM 组合）
- **基座模型**: 6 VLM（Gemini 3.8 Flash / Claude Sonnet·Opus 5.5 / Gemini 4 Argon / GPT-6 Astra / Gemini 3.5 Flash-Lite / 本地量化 Qwen3.6×2） · **动作接口**: policy code（自由 Python 或模板）/ 感知·运动工具 / VLA 子目标委派
- **环境**: 🧪sim 8 基准（RoboMME / LIBERO(-PRO) / ManiSkill3 / RoboTwin 2.0 / RoboCasa365 / RoboDojo / SimplerEnv / VLABench，267 任务）+ 🤖 双臂 YAM 平台（附录 J 补充验证） · **开源**: 📂open（评测套件 + policy code + 47 万 rollout 日志）
- **Verif**: ✅ 全文

## 动机
RUA 成败常被归因模型强弱，但 harness 配置上千种、同模型能差几十分，且单个配置就要上千 rollouts——前人只能押一个设计。需要大规模受控拆解。

## 架构与机制
- **规模与协议**：4,025 cells / **489,380 rollouts** / 15 个 VLA·WAM 检查点（6×π₀.₅ 微调、MME-VLA×3、π₀、RLDX-1、XR-1、DM0.5、WALL-OSS、Awomo-0.5I）；每 cell ≥20 测试回合，两级配对 bootstrap + Holm 校正；训练种子（1000+）与盲测种子严格分离。
- **七项受控研究 / 七条 takeaway**：① VLM **直接预测 3D 位姿必挂**（Opus+高推理也救不回）→ 语言子目标委派 VLA（标 2D 目标点更佳）或代码查 3D 工具；② 失败常是缺上下文/感知：全文视频历史 + 任务约定注记 + **写码前**先跑检测器；原语代码吃相机深度、VLA 调用能吸收深度噪声；③ 预写闭环 policy code 原速跑（31–35s vs 在线式 43–327s），guard 检测失败才叫 VLM；④ 代码形态匹配模型：模板救弱模型（Flash）、限制强模型（888 候选对照）；⑤ harness 收益随底座策略而变；⑥ **测试前演化**：训练回合上迭代改 policy code/共享工具库 + 回归检查 + 选择门；⑦ 运行时三档 Offline / Semi-online（失败信号触发）/ Full-online。
- **X-Harness 参考配方**：七条组合、零权重更新，跨记忆/推理/域移最多 **+42.8 分**。

## 评测与结果
各 takeaway 附点变化与显著性（正文图 2–5、附录 F 逐图数字齐全）；X-Harness 在域移（LIBERO-PRO position/task）、记忆（RoboMME）、精细操作上全面抬升底座；泛化验证含未见种子、视觉扰动与本地量化模型的零 API 边缘部署。

## 关键结论与局限
是诊断基准与配方，不是新策略系统；结论绑定所选模型/策略组合。全文核验修正：**有真机验证**（双臂 YAM，附录 J，补充性）——旧记"未报告真机"有误。附录还给出"同一结论是否可组合"的 scaling 检验，这在同类研究里少见。

## 与自改进的关系
**诊断研究**，不进 L1–L4 分级。但其 Study 6（回归门控的 pre-test code/tool 演化）恰好是本库 L1/L2 边界的最佳量化样本：演化收益、选择门、回归检查三件套都有受控数字，可作 SERA 类 harness 自进化工作的对照基线。
