# COHERE: Scaling Unattended Evolution of Robot-Use Agents in the Real World

- **arXiv**: [2612.27471](https://arxiv.org/abs/2612.27471) · v1 2026-12-16 · **机构**: 浙大 + Kinetix AI + 东南大学 + 港大 + 上海交大（Yao Mu、Ping Luo 通讯；Yanming Shao 项目负责人）
- **L3** ｜ **改进对象**: 共享技能库 + 程序化工具库（跨本体）｜ **改进载体**: 经验证的技能条目与复合工具（代码）
- **骨干**: 冻结基础模型（多 agent 分工）｜ **执行**: 真机双臂车队（5 台异构本体）｜ **核验**: ✅ verified（摘要 + HTML 全文框架级）｜ **开源**: 项目页 hydrofoooil.github.io/COHERE（代码链接未核到）

## 一句话
首个**真机无人值守**的 RUA 自进化车队：Executor/Resetter 双 System 2 + 共享 System 1 + 异步 Writer–Reviewer 回路，200+ 机器人小时零人工干预，技能/工具跨本体共享。

## 机制
- **四瓶颈诊断**（真机自进化为什么难）：人工重置断自主、规划执行单 agent 过载、推理时延卡死机器人、同步反思停机且只靠执行者残缺记忆。
- **分层 Execute–Reset 架构**：Executor 与 Resetter 各配 System 2 planner，向**共享 System 1 coding agent**发匿名子目标（防任务语义泄漏），System 1 调工具/检索技能/直接写码，跑在 FastRUA 式低延迟流水线运行时上（推理与机械臂运动重叠）。**重置即练习**：Resetter 用同一 System 1 摆场景，验收判据对 Executor 保密——免人工重置、免外部成功检测器。
- **异步演化回路**：在线 agent 在回合内**不改库**；后台 Writer 读**完整回合轨迹**（超出执行者记忆）提炼反复失败模式与低效点，产出针对性技能/复合工具，Reviewer 按有用性+安全性逐条把关后合入；轻量技能推荐器执行中主动推送。
- **跨本体车队**：本体无关控制接口让同一工具在所有机械臂上原样运行；中央 orchestrator 协调 N 台并行演化，**每次改动验证后才合并**。

## 新增的可执行单元
经 Reviewer 验证的**技能条目**与**复合工具**（共享库持续增长）；51 条演化技能 / 33 个演化工具，其中**44/51 技能、29/33 工具被其他本体的 agent 实际取用**——跨本体复用是实测口径不是愿景。

## 评测与数字
5 台异构双臂机器人、**200+ robot-hours、311 回合、零人工干预**；带演化库的"新鲜 agent"完成逼近平行夹爪硬件极限的任务（transfer-to-unseen-challenging-tasks 一节）。对照 ASPIRE（仿真内大规模发现、真机需人盯）与 ENPIRE（固定离线 reset 接口、逐任务搜策略）：COHERE 是唯一"真机+无人值守+异步+跨本体"四合一。

## 局限 · 为什么定这一级
局限（作者自述 + 结构性）：任务清单预先固定（防过载/可测）；夹爪硬件极限即天花板；Reviewer 把关的严格度细节在正文。**定 L3**：改进者是闭环观测自身经验的专职 agent（Writer 诊断轨迹→决定提炼什么→产出新技能/工具→Reviewer 验证合入），产出此前不可执行的技能与复合工具，跨任务跨本体复用——本库迄今**最接近"真机 L3 飞轮"的实证**。与 DGM/HyperAgents 的软件域 L4 区别：改进"产生改进"的机制（Writer/Reviewer 本身）未被自改。
