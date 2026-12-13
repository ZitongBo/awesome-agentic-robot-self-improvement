# ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation

- **arXiv**: [2612.02981](https://arxiv.org/abs/2612.02981) · **v1**: 2026-12-02 · **机构**: 未在摘要中列明
- **路线**: A · 执行时（runtime）执行器 harness，verify-before-commit
- **基座模型**: 无状态、可互换的 VLM planner（可替换） · **动作接口**: 类型化语义原语（typed semantic primitives）
- **环境**: 🧪sim（R2R-CE、OmniGibson） · **开源**: ⚠️ 未注明
- **Verif**: ✅ verified（摘要）

## 动机
模块化工具调用 agent 把低层控制解耦了，但仍依赖基座模型在**文本转录里跟踪任务状态、判断视觉接地、下发不可逆物理动作**。作者认为可靠的零样本自主需要把这些执行职责移到专用运行时 harness。

## 架构与机制
- **Verify-before-commit**：VLM planner 只通过类型化语义原语操作；动作提交前经多级门控。
- **几何适配器**：把 2D 图像/映射点提升到 3D 度量目标，对接现成建图、导航、分割、抓取模块。
- **导航-操作耦合 IK**：可见性约束的全身逆运动学求解，把底盘放置与 6-DoF 操作耦合，解决底盘膨胀地图与近距感知的对峙失配。
- **状态与记忆**：程序化迁移规则直接据执行结果更新任务 checklist 与不确定感知空间记忆；多阶段视觉门先筛接地缺陷，事后审计轨迹。
- 零样本，无演示。

## 工具 / 接口
建图/导航/分割/抓取现成模块 + 几何适配器 + 类型化原语；planner 无状态、可互换。

## 评测与结果
- R2R-CE 导航 SR：48.0% → **63.0%**（同 backbone 工具调用 agent）。
- OmniGibson 五个本体适配家居任务：平均部分完成 q 分 26.6% → **67.3%**，超过演示训练的 2025 BEHAVIOR 冠军方案。
- 消融确认每个门控与记忆模块都对导航成功有贡献。

## 关键结论与局限
- 把"状态跟踪/接地判断/动作放行"从模型文本推理搬到运行时 harness，是零样本可靠自主的关键。
- 仍为仿真结果；真机泛化未报告。

## 与自改进的关系
经验以 checklist/空间记忆形式留存，但**动作集不扩张** → **L2 content-type**（对照 SafeMem/BATON）；门控与审计机制是 L4 候选组件，本轮未自我改进。
