# Reins: Frontier Multimodal Models Driving Real Robot Arms on Long-Horizon Tasks, Zero-Shot

- **arXiv**: [2611.16632](https://arxiv.org/abs/2611.16632) · **v1**: 2026-11-12 · **机构**: MIT CSAIL / Harvard (Pengfei Ye, Zhiyang Dou, Edward H. Adelson 等)
- **路线**: A · 闭源前沿模型 + 固定 harness（真机长程）
- **基座模型**: GPT-6.1 Sol / GPT-6 Astra / Claude Opus 5.5（现成，不微调） · **动作接口**: 原子动作 + 条件链式调用（tool-call）
- **环境**: 🤖real（双臂） · **开源**: ⚠️ code will be released upon publication
- **Verif**: ✅ verified（摘要 + HTML 片段）

## 动机
前沿模型能规划、能调工具，但直接驱动真机做长程接触密集操作时，**手臂在动、模型在想，两边都是盲的**：动作执行期间模型看不到场景变化，思考期间机器人停住。现成模型缺持续感知与状态跟踪。

## 架构与机制
- **Actor**：现成模型经 3D 感知工具与原子动作操作双臂；每个原子动作回报接触（contact）与夹持（grip）状态。
- **条件动作链**：模型在**单次调用内**串联多个动作，每个动作附一条必须成立的停止条件；第一条条件失败即停并汇报。
- **Narrator**：第二个模型实例以 1 frame/s 在一段持续对话里盯头相机，随每条结果回报场景发生了什么变化（`what_happened`），补 actor 执行期间的感知盲区。
- **场景孪生**：从图像构建仿真就绪的场景孪生体，供后续持续策略学习（预留接口，本轮未闭环训练）。

## 工具 / 接口
3D 感知工具（场景几何/姿态查询）+ 报接触/夹持的原子动作；自然语言提示，**无任务特定代码**。

## 评测与结果
- 真机双臂五任务：GPT-6.1 Sol **88%** 回合成功。
- 去掉 harness：猜杯（shell game）类任务全部失败，耗时 8×。
- 三个前沿模型总体接近，但在跟踪"actor 思考时已变化的场景"上有差异。

## 关键结论与局限
- 收益主要来自 harness：条件链式动作 + 独立 narrator 持续感知，而非模型本身变强。
- 场景孪生只搭了结构，持续策略学习未在本论文闭环；narrator 是第二个模型实例，双实例成本未摊薄。

## 与自改进的关系
**无持久自我改进闭环**：工具/动作集固定，经验不跨任务留存 → 对照本清单准则为 **L1 边界（in-episode 反馈恢复）**；场景孪生是通向 L2/L3 的预留位。
