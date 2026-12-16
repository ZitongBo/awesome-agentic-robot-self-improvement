# Towards Agentic Robots: Model, Data, Environment, and Harness

- **arXiv**: [2610.20442](https://arxiv.org/abs/2610.20442)（2026-10-14，MMLab 港中文 Dahua Lin / Xiangyu Yue 组 + 复旦 Yu-Gang Jiang + 清华 / 浙大 / 中山 / NovaXBot） · **类型**: 综述（agentic robots 全景） ｜ **核验**: ✅ 全文（正文 + 分类框架 + Harness 章节目录级核对）· 配套仓库 github.com/chonghanqin/Awesome-Agentic-Robots

## 定位
第一篇把 **Harness** 与 Model / Data / Environment 平级的全景综述。四范式谱系（任务专用策略 → VLA → 世界模型/WAM → agentic robots）+ **4 域 17 类**分类学：Model（学什么/感知/规划/控制/适应）、Data（采集/标注/精炼）、Environment（重建/任务生成/基准构建）、Harness（编排/技能/能力接口/决策 API）。开篇即点名 "self-improving robotic systems" 等术语互相糊边界是领域痛点——正面回应本库为什么要 Scope rule。

## 核心框架（全文核验补入）
- Harness 章的骨架本身就是一个能力演化阶梯：Orchestration（路由分发、函数协议、状态连接、**交接时机**、**记忆写入/更新**、执行监控）→ From Skills to CaP → 技能库与复用 → **Skill Evolution → From Skill Evolution to Training**——最后两级正是本库 L2→L3→权重级的综述版路径。
- 逐系统对照表按 **Skill 形态 × 来源 × 复用 × 更新机制** 展开（收录 RoboCodeX、Agentic Skill Discovery、RoboClaw、ENPIRE、AgenticRobotics、HarnessPAI、RACaP 等；此表口径为此前 HTML 关键节核验），Update 列判语（"Skill-library revision" / "Registry promotion: live use untested" / "Code frozen at deployment"）就是"新增可执行单元"判据的综述版。
- 数据快照可引：GPT-6 Astra RoboDojo 42 任务 22.48% > DM0.5 19.34 > GalaxeaVLA G0.5 14.88 > Xiaomi-Robotics-1 13.93 > OpenWAM-α 11.92 > π₀.₅ 6.91。

## 对本仓库的用处
- Harness 章的 Memory Writing/Updating 与 Skill Evolution/Training 两级阶梯可与本库 L1–L4 逐级互校；Update 列与 PAPERS.md "新增可执行单元"列互校。
- 其开放问题（"难以判断 agent 到底贡献了什么、决策能否可靠物理执行"）与 §8.1 Fair Benchmarking 主张，是本库"基座红利 vs harness 红利"判断与诚实规则的综述级佐证。

## 局限
分类学综述：不做判级、不做验证严格性评估；17 类互相重叠是作者自述；逐系统对照表的单元格判语未经逐篇复核（沿用此前关键节核验口径）。
