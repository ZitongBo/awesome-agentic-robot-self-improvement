# Praxis-1（边界参考）

- **arXiv**: [2612.04352](https://arxiv.org/abs/2612.04352) · **类型**: WAM 基座模型（视频预训练 → 控制）
- **执行**: 🧪RoboLab-120 + MolmoSpaces ｜ 🤖FR3 ｜ **核验**: ✅ 全文 ｜ **不判级**：策略模型，不是 agent

## 是什么
视频预训练转控制的 world-action model 基座，直接出动作块。它是**被 harness 调用的那个策略**，不是做决策的 agent。

## 关键结果
RoboLab-120 官方协议 **555/1200（46.25%）**，WAM 与开源机器人基座**双第一**（FLUX 3 Action 42.9% 次之）；MolmoSpaces 147/320（45.9%）。真机 FR3 **88/100** vs FLUX 80/100。注意：榜单上四个更高条目全是 agent 系统（AMP1 86.0%、SenseNova-RoboRSI 57.1% 等）。

## 为什么是边界
策略模型层级：被调用、不调用别人，更不改自己。

## 与本仓库的关系
读 RUA 结果时要把两层分开：harness 的增益 vs 基座策略的增益。**纯基座 + 简单 harness = 46.25%，agent 系统靠编排拿到 86.0%**——Praxis-1 这类条目让"基座贡献 vs harness 贡献"成为一个可算的问题，可作拆分锚点。
