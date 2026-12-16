# ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation

- **arXiv**: [2612.02981](https://arxiv.org/abs/2612.02981) · **v1**: 2026-12-02 · **机构**: Purdue University + Cisco Systems
- **路线**: A · 执行时（runtime）执行器 harness，verify-before-commit
- **基座模型**: 无状态、可互换 VLM planner（Qwen3.8-27B / Gemma 4-26B / Claude Opus 5.5 均可换） · **动作接口**: 类型化语义原语（MOLMO_POINT / MAP / MOVE_NEAR / PICK / PLACE / AI_SEARCH / GOAL_SOLVER / CODE 等 12 种）
- **环境**: 🧪sim（R2R-CE 未见 Matterport3D 住宅 + OmniGibson BEHAVIOR-1K 五任务） · **开源**: —
- **Verif**: ✅ 全文

## 动机
模块化工具调用 agent 把低层控制解耦了，但仍依赖基座模型在文本转录里跟踪任务状态、自评视觉接地、直接下发不可逆物理动作。可靠零样本自主需要把这些**执行职责搬进专用运行时**。

## 架构与机制
- **形式化**：executive harness H=⟨A,K,S,V,ρ⟩——类型化动作空间 + 几何适配器 + 程序化状态 + 多级执行门 + 确定性上下文渲染器；四不变量 R1 有界语义权限（planner 只出离散符号，度量坐标全归适配器）/ R2 状态外置（checklist、去过的地方、3D 物体态只由确定性 δ 更新）/ R3 **风险非对称预检**（门洞过冲、玻璃反光等高代价错误用更严否决阈值）/ R4 优雅降级（门 fail-open、planner 可换）。
- **对峙失配求解**：可见性约束全身 IK 联合优化底盘放置 + 6-DoF 抓取，解决"膨胀代价地图停在臂够不着、硬凑近又出视野"的移动操作经典矛盾。
- **接地链**：MolmoPoint 出 2D 像素 → 镜面/深色深度缺失时用邻域中位数兜底（否则结构化拒答）→ 提升到全局地图坐标吸附自由格交 Nav2；MAP 原语把占据栅格渲染成图上点选再逆变换回米制。
- **门与审计**：动前多级视觉门筛接地缺陷（可纠正/可否决），动后 VLM 审计每条腿的路线（抓错门、到没到该到的房间），纠正度量容差抓不到的拓扑错误。现成栈：RTAB-Map、Nav2、SAM 3、GraspGen-X、cuRobo。

## 工具 / 接口
12 类型化原语 + 几何适配器；`CODE` 在只暴露 A 的沙箱里跑合成 Python，每条嵌套调用仍过门。零演示、零任务 prompt 调优。

## 评测与结果（全文核验补入）
- **R2R-CE 导航 SR 48.0→63.0%**（同 backbone 的 AgenticNav 工具调用 agent，+15.0pp）。
- **OmniGibson 五个本体适配家居任务**：平均部分完成 q 分 **26.6→67.3%**（+40.7pp，对照是**演示训练的 2025 BEHAVIOR Challenge 冠军 RLC**）。
- 消融确认每个门控与记忆模块都对导航成功有贡献；backbone 敏感性实验显示 Qwen3.8-27B 与 Opus 5.5 都能当 planner。

## 关键结论与局限
"把状态跟踪/接地判断/动作放行从模型文本推理搬到确定性运行时"——与 CARIO 的"报告≠判定"契约、Reins 的条件链互为印证，构成 RUA 执行契约三家之言。局限：全仿真；单指令格式的任务程序解析在长指令上的鲁棒性未细拆。

## 与自改进的关系
**全文核验更正**：记忆（checklist/去过区域/物体态）是**回合内**程序化状态——episode 初始化、执行中更新、回合结束即弃，无跨回合写回、动作集不扩张，按本库口径应记 **L1 边界（in-episode 状态外置）**；原笔记记 L2 系摘要级误判，此处更正（其对照 SafeMem/BATON 的跨回合留存不成立）。门控/审计是验证器组件，可作 L2+ 系统后置条件检查的参考实现。
