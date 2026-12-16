# Astranomy: An Empirical Study of GPT-6 Astra as a Native Robot Policy

- **arXiv**: 无 arXiv（项目页，CoRL 2026 LBR，arXiv coming soon） · **发布**: 2026-10-14 · **机构**: NVIDIA Seattle Robotics Lab（Jenai Xuning Yang、Shun Zhang）
- **路线**: D · 角色分工对照研究（Direct / Agentic / Orchestrated Policy）
- **基座模型**: GPT-6 Astra（三角色）；对照 Cosmos3-Nano-Policy（WAM）、π₀.₅（VLA） · **动作接口**: Abs. EEF / Abs. joint pos / B-spline 三表示对照；可变长动作 chunk（Astra 在提示范围内自选 chunk 长度）
- **环境**: 🧪sim（RoboLab-120，120 任务×5 回合；30 任务子集做消融） · **开源**: 📂open · github.com/NVlabs/RoboLab/tree/main/policies/ai_native
- **Verif**: ✅ 全文（项目页正文 + 榜单 + 消融节）

## 动机
通才模型该不该/能不能当机器人策略？系统对照 Astra 的三种角色，划清"模型本身的能力"与"外围系统给的支持"。

## 架构与机制
- **Direct Policy**：无 harness，固定观测→动作 API 映射直出动作。
- **Agentic Policy**：持久 Codex 会话，保留历史上下文 + 额外工具。
- **Orchestrated Policy**：Astra 当监控者，审 Cosmos3-Nano-Policy 提出的动作并决定是否介入（介入频率也做了消融）。
- 推理时消融四轴：动作表示、几何描述、观测历史、任务指令写法；Agentic 侧另测计算工具/示范/显式规划；"Astra 何时介入"单独成节。

## 评测与结果（全文核验补入）
- **RoboLab-120 榜单**：Agentic **74.8% / 83.6** > Orchestrated 66.5 / 79.1 ≈ Direct·EEF 66.3 / 76.7 ≫ 榜首学习策略 Lakeside 51.0（**+23.8pp**）；Direct·关节 50.2、Direct·B-spline 38.8；Cosmos3-Nano 36.8、π₀.₅ 28.0。
- **代价三连**：时延 Direct **18.56 s/调用**（Agentic 13.37 s、Orchestrated 11.5/2.74 s，对照 WAM 713 ms、π₀.₅ 47 ms）；token 成本 Direct 160k（$1.96）/回合 vs Agentic **30.9M（$36.40）**、Orchestrated 11.0M（$17.72）。
- **表示很要紧**：Abs. EEF 66.3 > 关节 50.2 > B-spline 38.8；提示结构与内容（几何信息、上下文）显著影响表现。

## 关键结论与局限
"通用模型能当原生策略，agentic 脚手架再加 8.5pp，但 token 成本 20×、时延距实时控制还很远"——这是 RUA 路线成本-收益的基准锚点（与 X-Harness 的 harness 收益、PyRUA-Coder 的 1s/轮对照读极佳）。局限：纯仿真单基准；仅 pick-and-place 系；报告本身即"arXiv coming soon"状态。

## 与自改进的关系
**角色对照研究**，无自改进闭环，不进 L1–L4 分级。其可变长 chunk 与"Astra 自选介入时机"是把决策权交给模型的接口设计，可作 L2+ 系统执行体选型的参数依据。
