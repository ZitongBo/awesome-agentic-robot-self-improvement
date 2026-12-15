# Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches

- **arXiv**: [2612.01746](https://arxiv.org/abs/2612.01746)（v1 2026-12-01，8 页短文，投 ERF2027） · **类型**: 框架横评（21 框架 × 5 维） ｜ **核验**: ✅ 全文关键节

## 定位
21 个 RUA 框架 × 5 个设计维度（planning structure / feedback loop / grounding / memory persistence / agent topology）的定性对比。分布：14 层级 / 7 平坦；15 闭环（其中仅 FCRF / ALRM / BUMBLE / MoMa-LLM 4 个取环境失败信号，另 11 个靠模型自判成败）；grounding 12 图像 / 5 纯语言 / 4 结构空间；8 个跨任务记忆；10 个多推理模型、3 个多机器人。

## 核心观点
三大硬发现：① 8 篇同任务打赢 VLA，但没有一篇说清赢在哪个设计；② **11 个框架用基础模型判成败、仅 1 篇报判定准确率**；③ **无任何两框架共用 benchmark**。据此提出对照协议：共享 executor + 技能库 + 基座，一次只变一个设计维度，报成败判定准确率 + 回路成本。

可引用的消融：Goal2Skill 去掉反思 28.0→17.5%（RMBench 2 任务）；error register 35.3% vs 工作记忆 28.0%；RoboMemory 空间图消融 EB-ALFRED 67→47%；BATON 63.5% vs 46.1%（RoboMemArena）+ 真机；COME-robot 65% vs 30%（20 真机移动操作）；RoboClaw 每技能配 reset 策略 +25pp（真机长程）；COHERENT 97.5% vs 62.5%（40 仿真任务）。

## 对本仓库的用处
"11/21 用模型判成败、1/21 报准确率"直接支撑本库验证严格性标签的必要性；对照协议可原样抄进评测协议章节；Goal2Skill / RoboMemory / BATON 的消融是 L2 记忆型收益少数带对照的数字。

## 局限
8 页短文、定性对比，不重跑实验；数字均转引自各框架原文，引用请回原文核对；跨基准数字口径不一。
