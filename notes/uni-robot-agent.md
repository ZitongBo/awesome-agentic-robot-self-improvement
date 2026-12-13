# Uni-Robot-Agent: A General Unified Harness for Robot-Use Agents

- **arXiv**: [2611.01560](https://arxiv.org/pdf/2611.01560) · **v2**: 2026-11-01 · **机构**: 清华 + 伯克利方向（36氪报道）
- **路线**: B · 开放权重 / 可跨模型-本体-环境的统一 harness
- **基座模型**: 开箱 Qwen3.8-FlashNext；支持 Code-as-Policy、Hybrid（VLM+VLA/WAM）、Clean Mode · **动作接口**: 共享工具接口 / 反馈格式
- **环境**: 🧪sim（RoboDojo）+ 🤖real（19 真机任务） · **开源**: 📂open · GitHub `Open-RUA/uni-robot-agent` · 项目页 openrua.ai/uni-robot-agent
- **Verif**: ✅ verified（摘要 + 项目页报道）

## 动机
RUA 系统各自绑定特定模型、本体或环境，工具接口、反馈格式、harness 流程不可互换。目标是做一个**统一 harness**：同一套工具/反馈/流程跨模型、跨本体、跨环境复用。

## 架构与机制
- **共享工具接口与反馈格式**：模型只面对同一套观察/动作/反馈协议。
- **三种模式**：Code-as-Policy（模型写代码执行）、Hybrid（VLM 推理 + 冻结 VLA/WAM 执行）、Clean Mode（精简流程）。
- **推理-执行重叠**：模型推理与工具执行并行重叠，降低时延。
- **模块化**：runtime、工具集、后端模型均可替换。

## 工具 / 接口
统一 Robot API；可换工具集与后端；跨本体的接口适配层。

## 评测与结果
- 开箱 Qwen3.8-FlashNext：RoboDojo **31.39**，超过 GPT-6 Astra–RoboProbe 的 28.97 及多个 VLA/WAM 基线。
- 19 个真机任务表现有竞争力。

## 关键结论与局限
- 论点：harness 标准化后，开放权重模型也能在 RUA 主榜接近/超过闭源前沿方案。
- 摘要未报告跨本体零样本迁移的系统消融；真机任务规模仍小。

## 与自改进的关系
**无部署后自改进闭环**：工具/模式固定，经验不跨任务留存 → 对照准则 **L1**；其统一接口是 RUA 工具/技能跨任务演化的基础设施。
