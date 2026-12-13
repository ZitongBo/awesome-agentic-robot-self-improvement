# ORA: Open Robot-Use Agents

- **arXiv**: 无 arXiv（博客 + 开源 harness） · **发布**: 2026-10-15 · **机构**: UCSD Hao AI Lab
- **路线**: B · 开放权重模型 + 开放 harness，纯 ReAct，无 VLA
- **基座模型**: DeepSeek-V4.1-Flash（未微调） · **动作接口**: 每轮一次工具调用（ReAct）
- **环境**: 🧪sim（RoboTwin C2R、LIBERO-Pro） · **开源**: 📂open · 博客 haoailab.com/blogs/ora · 镜像 freemty.github.io/ora
- **Verif**: ✅ verified（博客正文 + 榜单表）

## 动机
闭源 RUA 方案常捆绑专有 VLA、任务特定记忆与私有 harness，开放权重模型难复现对照。ORA 提供一套**开放 harness**，让开放权重语言模型纯零样本驱动机器人：无 VLA、无机器人训练、无任务特定记忆。

## 架构与机制
- **ReAct 循环**：每轮读输入 → 思考 → 一次工具调用；prompt bundle 描述本体与任务。
- **感知工具**测量场景；**动作工具**回报执行结果。
- 无 VLA 策略、无演示数据、无探索期记忆。

## 工具 / 接口
感知工具（场景测量）、动作工具（执行与反馈）；本体/任务经 prompt bundle 注入。

## 评测与结果
- RoboTwin C2R（50 任务 × 5 种子，250 case）：**69.2%**（173/250）。
- LIBERO-Pro（8 Task/Swap 套件，800 case）：**81.4%**（651/800）。
- 对照 RPent 体系（LM + VLA + 任务记忆）：RoboTwin 58.4–62.4%；LIBERO-Pro 75.1–92.6%；纯 VLA π0.5 47.9% / 11.0% 等。
- **口径注意**：对比双方工具/记忆/协议不同；官方成功检查器可能高估任务完成度（作者在 Limitations 自陈）。

## 关键结论与局限
- 论点：开放权重模型 + 干净 ReAct harness，在不含 VLA/记忆的条件下可与含 VLA+记忆的闭源体系在两个基准上接近。
- 无真机结果；记忆缺位在长程任务上的代价未量化。

## 与自改进的关系
明确**无任务记忆、无经验留存** → 对照准则 **L1**；纯工具调用，动作集不扩张。
