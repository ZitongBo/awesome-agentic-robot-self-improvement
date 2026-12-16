# Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation

- **arXiv**: [2611.41846](https://arxiv.org/abs/2611.41846) · **v1**: 2026-11-30 · **机构**: 清华 + 北大 + 北航 + 上交 + 南开 + Galbot（He Wang / Yizhou Wang / Li Yi）· 项目页 galaxygeneralrobotics.github.io/Harness-2/
- **路线**: C · harness 自动构建/演化（harness builds a harness）
- **基座模型**: 外层 harness = 原生 coding agent（Claude，只读"方法笔记"）；内层部署 = 冻结 GPT-6 Astra + router + 三类工具 · **动作接口**: VLA 技能（π₀.₅ 学生）/ 视觉局部器（KPNet 等）/ 脚本（guarded visual servo）
- **环境**: 🧪sim（RoboDojo 八精细任务，全官方布局）+ 🤖real（零样本双臂） · **开源**: 项目页（代码链接未核到）
- **Verif**: ✅ 全文

## 动机
VLM agent 领跑通用操作榜却挂在精细任务上（毫米对齐、稳定接触）：缺的两样**写不出来也必须训练**——毫米级感知与接触级可靠控制。为每个任务人工训练工具正是 agent 本该消灭的工程活。问：冻结 VLM 的前提下，让 coding agent 自己把这套工具训出来？

## 架构与机制
- **双 harness**：外层（训练时，仿真内）——原裁剪 coding agent + 方法笔记（任务无关配方，只读不改）+ 经验库（agent 自己写）+ 构建工具（仿真器/训练器/GPU 调度）；内层（部署时）——冻结 Astra + router + 工具集，只吃 RGB+本体。
- **takeover probe 定"训什么"**：逐阶段测"只看相机的策略"能否追平"看真值状态的专家"——追不平=感知受限→训视觉局部器；追得平但执行不稳=控制受限→训 VLA 技能（π₀.₅ 学生 ← 特权 RL 教师（chunked TD3）DAgger 蒸馏）；VLM 每回合行为一致的例行规则→编译成脚本（如 guarded visual servo：测偏移→漏斗内下降→失败回撤重测）。
- **rollout→localize→revise 闭环**：估逐阶段成功率 p̂_i，找断链的第一个阶段，只修那个阶段的工具，直到全部过门 γ 或预算尽。
- 部署侧 VLM 在工具冻结后**自写任务笔记（self-revision）**；工具只回观测不判成败，进度判定权留给 VLM。

## 工具 / 接口
技能卡（功能/前置/成本/实测可靠性）+ 局部器（keypoint/分割/分类器三型，返回度量量+有效性位）+ 脚本；特权状态仅用于训练与打分。

## 评测与结果（全文核验补入）
- **RoboDojo 八精细任务全布局**：平均 **69.0%** vs 榜单最佳单任务均值 38.5%（单项最高 **8.2×**；insert_key 榜首仅 32.0%）。
- **真机零样本双臂**：两个插入任务均胜每任务 100 条真机 demo 后训练的 π₀.₅。
- **从空经验库起步数小时内超榜单**；定位能力实证：plug_in_charger 上通用感知工具在插座附近 3mm 内命中 ≤51% 帧，KPNet 局部器 **79%**；VLA 技能在距插座 4–9mm 处停手而插入只需 ~2mm → 该阶段改走几何脚本。Astra 同场景三次结果不一致的任务占 10/18——这是"VLM 不能做接触控制"的量化实锤。

## 关键结论与局限
从"写工具"到"**训工具**"是 RUA 能力边界的一次方法论升级；感知受限/控制受限的实测分诊（takeover probe）比任何直觉分配都硬。局限（作者自述）：构建依赖仿真 RL 专家与 CAD 先验；真机规模小（插入两任务为主）；技能跨任务复用未量化（经验库是 per-task 的）。

## 与自改进的关系
**改判候选（全文核验后证据增强）**：外层 agent 完整闭环——逐阶段测量诊断→决定训什么/修哪个→产出此前不存在的可执行单元（训练出的技能/局部器/脚本）→门 γ 验证→经验库留存，**符合本库 Scope rule**。若移入 RSI 轨道，按"新可执行单元+验证门"口径倾向 **L3**（对照 Voyager/Kinex）；是否上移待用户确认，暂留 RUA 组。其 Related Work 给出三条 RSI 邻线可交叉引用：PhysRSI-Eval（物理自改进评测）、ENPIRE（改进策略+训练代码）、AgenticRoboRL（RL 后训练 VLM planner）。
