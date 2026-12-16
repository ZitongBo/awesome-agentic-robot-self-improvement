# ME-Brain-1.0: Memory, Cognition and Action for Evolving Embodied Intelligence

- **arXiv**: [2609.24271](https://arxiv.org/abs/2609.24271) · **venue**: `arXiv 2026 tech report`（v1 [cs.RO] 2026-09-21，**理想汽车 Li Auto** Foundation Model 团队）
- **级别**: `L2` ｜ **改进对象**: Memory & Knowledge ｜ **改进载体**: 分层记忆 + 复合技能库
- **骨干**: 记忆-认知-动作三层（ME-VLM 35B-A3B + Focus-VLWA，π₀.₅ PaliGemma 底座） ｜ **执行**: 🤖real（Piper 双臂）+ 🧪sim ｜ **核验**: ✅ 全文 ｜ **开源**: 📂open（github.com/MachEmbodied/ME-Brain-1.0）

## 一句话
经验获取 → 分层记忆固化 → 技能抽象，全程不重训模型（deploy-and-evolve），让机器人在真机上"越用越熟"——三模块闭环设计完整，但**演化收益的受控实验是 future work**。

## 机制
- **Evolvable Memory**：外部记忆图（任务父节点 / 子任务·事件子节点，脱离上下文窗口），working→task→experience 三层（FIFO 淘汰 / 去重合并 / 陈旧衰减），记录→固化→抽象逐级压缩；检索按层定向注入，复杂度 O(n)（对比堆记忆 token 的 O(n²)）；已移植到 M100 边缘芯片。
- **Cognitive Core**（SFT+RL+MOPO 蒸馏的统一模型）：具身认知四件套（场景理解 / 任务规划 / 动作理解 / 验证重规划）+ 多模态 agent 四件套（理解 / 长程 / **技能调用与更新协议（Refine/Compose/Deprecate）** / 推理归因）——诊断失败、归因、把反复验证的原子序列**组合成复合技能**存入技能库供跨任务调用。
- **Action Model（Focus-VLWA）**：事件中心世界-动作建模——关键帧动作（50×14-D，跳过静止帧）、EventCell 局部世界预测（3 视角×3×3 patch，270 token vs 全图 1920，省 85.9%）、action-conditioned memory modulation（冻结 SigLIP 历史库 + FiLM 调制动作专家，不膨胀上下文）。

## 新增的可执行单元
有争议但按本库口径记"无"：技能库产出的是**固定原子原语（工具/技能调用）的编排程序**，与 BATON 同口径记 L2；真正跨 L3 的判据是新增原子行为（新运动技能），本文没有。

## 评测与数字（全文核验补入）
- **Cognitive Core**：26 个具身基准均值 **70.9**（超 Hy-Embodied +8.2）；agent 基准均值 **72.5**（+9.6）；含 RoboFail-Execution 86.3 / RoboFAC 75.7（纠错子项）。
- **RoboMME 记忆基准**：**47.88** 均值（FrameSampling+Modulation 44.62 / MemER 41.75 / π₀.₅ 18.12），Counting 70.0、Imitation 55.0。
- **RoboDojo 仿真**（ARX X5，54 配置×24 回合=1296）：Score **21.51** / SR **16.03%**，超官方 π₀.₅ +10.10 / +9.12pp；Memory 维度 25.57/24.67%（π₀.₅ 仅 5.78/4.56）。
- **ME-RealBench 真机**（Piper 双臂 6 任务 ×10 回合，双盲三人评分）：SR **66.7%** / Score **69.5**（DM0.5 55.0/56.7、π₀.₅ 50.0/52.2、xr-1 23.3）；逐任务 100/50/90/90/60/10（插充电器 10% 是短板）。

## 局限 · 为什么定这一级
分层记忆是 L2 的标准形态：它让系统"知道得更多"，但"能做的动作"没变（权重全冻结）。**全文核验修正旧版两处**：① 技能抽象并非纯语义描述——skill-update 协议会把验证过的序列组合成可调用复合技能，但仍是固定原语的编排（同 BATON 口径记 L2）；② 旧版"真机经验累积曲线"不存在——实验全是组件级评测，作者自认"memory 和 skill 更新对成功率的影响"的受控消融是 future work，**演化回路的增益目前无量化证据**。
