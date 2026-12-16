# ORA: Open Robot-Use Agents

- **arXiv**: 无 arXiv（博客 + 开源 harness） · **发布**: 2026-10-15 · **机构**: UCSD Hao AI Lab
- **路线**: B · 开放权重模型 + 开放 harness，纯 ReAct，无 VLA
- **基座模型**: DeepSeek-V4.1-Flash（未微调） · **动作接口**: 每轮一次工具调用（ReAct）；prompt bundle + 20 工具套件 + 上下文管理
- **环境**: 🧪sim（RoboTwin C2R、LIBERO-Pro，附 RoboDojo 初扫）+ 🤖real（**初步真机结果**，博客 Gallery 153 回合） · **开源**: 📂open · github.com/hao-ai-lab/ORA · 镜像 freemty.github.io/ora（appendix/gallery）
- **Verif**: ✅ 全文（博客正文 + 榜单表 + 附录链接）

## 动机
闭源 RUA 方案常捆绑专有 VLA、任务特定记忆与私有 harness，开放权重模型难复现对照。开放模型对 RUA 研究有两个刚需：可自托管、可负担的大规模可复现数据；能跑本地部署的速度与体量。ORA 给一套**开放 harness** 让开放权重语言模型纯零样本驱动机器人：无 VLA、无机器人训练、无任务特定记忆。

## 架构与机制
- **ReAct 循环**：每轮读输入 → 思考 → 一次工具调用；**Prompt Bundle** 注入精确的任务与环境上下文（作者实证"精确任务指令与成功判据很重要"）。
- **感知工具**定位找物（分析节明确"perception tools help find and locate objects"）、**运动工具**回报执行结果，**被拒动作带解释**利于恢复；精确常数与测量值直接给工具输出。
- **上下文管理**控制视觉历史增长；无探索期记忆、无 VLA 策略、无演示数据。
- 四家族定位表（VLA/WAM、System2+1 规划+策略、写码 CaP 系、ORReAct 工具系）——与本库 RUA 路线 A–D 同构。

## 评测与结果（全文核验补入）
- **RoboTwin C2R**（50 任务×5 种子 = 250 case）：**69.2%（173/250）**——超 RPent+GPT-5.5 62.4%、RPent+Opus-4.7 58.4%、LingBot-VLA 50.4%、π₀.₅ 47.9%、GR00T-N1.7 20.7%。
- **LIBERO-Pro**（8 套件 = 800 case）：**81.4%（651/800）**——低于 RPent+GPT-6 Astra 92.63%、RPent+Opus-4.7 82.4%，高于 RPent+GPT-5.5 75.13% 及各 VLA（π_RLinf 50.0%、π₀.₅ 11.0%、AtomVLA 6.3%）。
- **成本**：约 **$0.13/解出任务**（展示的 40 例），含失败摊 $0.30–0.35/解出 case（API 等价估算，非自托管成本）。
- **口径警告（作者自陈）**：与 RPent 是"整系统对比"（工具/记忆/协议皆不同）；官方成功检查器可能高估任务完成度。

## 关键结论与局限
"精确上下文 + 感知/运动/反馈三类工具 + 上下文管理"足以让开放模型零样本接近闭源体系——是 uni-robot-agent 之外另一条"免特权"路线的独立证据。局限：无真机正式评测（仅博客级初步结果）；记忆缺位在长程任务的代价未量化；排行榜数字均为对方发布口径。

## 与自改进的关系
明确**无任务记忆、无经验留存**（in-episode 从失败中调整属回合内反馈）→ **L1**；纯工具调用，动作集不扩张。其"Learning from experience"分析节恰说明经验仅活在当前回合——与本库 L2 起步线（跨回合留存）划出清晰边界。
