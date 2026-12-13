# ToaSt: Tactile State Interpreter for VLM-Driven Robot Agents

- **arXiv**: [2612.10533](https://arxiv.org/abs/2612.10533) · **v1**: 2026-12-09 · **机构**: 未在摘要中列明
- **路线**: D · 感知工具（触觉→紧凑物理状态），同时服务 direct-action 与 CaP agent
- **基座模型**: GPT-6 Astra / Claude Fable 5.2 · **动作接口**: direct-action + CaP 双接入
- **环境**: 🧪sim（UniVTAC / OpenViTac，16 仿真任务） · **开源**: ⚠️ 未注明
- **Verif**: ✅ verified（摘要）

## 动机
触觉信号对 VLM 不友好：原始触觉图像难直接读、难写成分支条件。需要一个解释器把触觉压成 VLM 可读文本、代码可直接分支的紧凑物理状态。

## 架构与机制
- **触觉解释器**：触觉图像 → 紧凑物理状态（文本/代码可判定的量）。
- 同时接入 direct-action agent 与 CaP agent；状态可被代码直接写条件分支。

## 评测与结果
- UniVTAC/OpenViTac 16 仿真任务，CaP SR：
  - GPT-6 Astra：**73.6 → 85.3%**；
  - Claude Fable 5.2：**78.9 → 96.7%**。
- 每回合成本 **−15% / −31%**（两模型）。

## 关键结论与局限
- 增益来自触觉感知工具化，而非策略变强；解释器把触觉纳入 VLM/CaP 的可判定状态空间。
- 仅仿真触觉基准；真机触觉与滑动态泛化未报告。

## 与自改进的关系
**感知工具**，无部署后自改进；对照准则不进 L1–L4 分级。触觉状态工具是 RUA 工具层扩展的典型组件。
