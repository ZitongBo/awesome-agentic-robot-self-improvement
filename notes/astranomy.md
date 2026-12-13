# Astranomy: Three Policy Roles for GPT-6 Astra in Robot Manipulation

- **arXiv**: 无 arXiv（项目页） · **发布**: 2026-10-14 · **机构**: NVIDIA SRL
- **路线**: D · 角色分工对照研究（Direct / Agentic / Orchestrated Policy）
- **基座模型**: GPT-6 Astra · **动作接口**: 三角色对照
- **环境**: 🧪sim（RoboLab-120） · **开源**: ⚠️ 项目页 research.nvidia.com/labs/srl/projects/astranomy
- **Verif**: ✅ verified（项目页摘要）

## 动机
前沿模型在 agent 系统里扮演什么角色最优？对照三种策略角色：
- **Direct Policy**：模型直接出动作。
- **Agentic Policy**：Codex 持久上下文，模型写码/工具调用。
- **Orchestrated Policy**：模型监控并把子任务委派给基座模型。

## 评测与结果
- RoboLab-120 最佳 **74.8%**（Agentic Policy）。
- 平均 **18.56 s/推理调用**（时延是主要成本项）。

## 关键结论与局限
- Agentic 角色在该基准上最优；编排角色未胜出。
- 单次推理时延高，距实时控制远；仅仿真基准。

## 与自改进的关系
**角色对照研究**，无自改进闭环；对照准则不进 L1–L4 分级。
