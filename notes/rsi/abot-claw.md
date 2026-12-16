# ABot-Claw: A Foundation for Persistent, Cooperative, and Self-Evolving Robotic Agents

- **arXiv**: [2604.10096](https://arxiv.org/abs/2604.10096) · **venue**: `arXiv 2026`（2026-04-11，阿里高德 AMAP CV Lab）
- **级别**: `L2` ｜ **改进对象**: Memory & Knowledge ｜ **改进载体**: 跨本体多模态记忆 + 调度策略
- **骨干**: 多机器人 agent 框架（OpenClaw 运行时扩展） ｜ **执行**: 🤖real（Unitree G1 / Go2 / AgileX Piper） ｜ **核验**: ✅ 全文 ｜ **开源**: 📂open（github.com/amap-cvlab/ABot-Claw）

## 一句话
把 OpenClaw 桌面 agent 运行时扩展成具身运行时：统一本体接口 + 跨本体视觉记忆 + generalist reward model 做 critic 闭环，三平台演示"持久协作"。

## 机制
- **异构本体集成**：ROS 适配器把各机器人原生函数映射为共享技能层；任务分派按 capability / location / load / priority 四因子路由，支持跨本体接力（移动机器人送物体 → 固定臂精放）。
- **视觉中心跨本体记忆**：四类实体——image-semantic（视觉嵌入开词汇检索）、keyframe（探索轨迹稀疏快照 + 相机参数）、object-centric（类别 / 时间戳 / 来源机器人 / 3D 位姿）、place-anchor（语义地名锚点）。检索两路：潜空间跨模态 + 结构化过滤（可组合）；所有结果经"**navigable return protocol**"归一为带全局 3D 位姿的 action-ready 表示，直接喂导航栈/运动规划器。
- **critic 闭环**：generalist reward model 对（指令, 观测）打标量进度分 → 三分支决策（超阈值=完成；仍改善=局部精修（调位姿/换视角/重试短序列）；停滞/下降=重规划，可查共享记忆）。**执行轨迹 + critic 分数回写为结构化经验**，是留存的来源。

## 新增的可执行单元
无。留存的是记忆与调度偏好，不新增技能。

## 评测与数字
**纯演示、无定量对比**：三平台五个场景（部分可观测下交互式搜索、模糊语义指令操作、人形移动操作递送、跨本体故障改派检查、四足引导接待），任务全为自然语言指定、无预置命令模板。本仓库未收录成功率数字——论文"Results Demonstration"一节本来就只有定性展示。

## 局限 · 为什么定这一级
跨本体记忆复用 + critic 分数回写经验是最有说服力的"泛化"信号，但复用**已有**技能 → L2。全文核验后确认：① 无任何定量 benchmark，证据强度弱于同级的 BATON/ME-Brain；② "self-evolving"标题大于内容——回写是自动流水线（轨迹+分数），没有"agent 诊断后决定改什么"的环节，故**不升 L3**。
