# X-Harness: Toward Agentic Robotics — A Large-Scale Harness Diagnosis Study

- **arXiv**: [2611.34778](https://arxiv.org/abs/2611.34778) · **v1**: 2026-11-25，**v2**: 2026-12-07 · **机构**: 未在摘要中列明
- **路线**: D · 大规模受控诊断研究（harness × VLM × VLA/WAM 组合）
- **基座模型**: 6 VLM（Gemini 3.8 Flash、Claude Sonnet/Opus 5.5、Gemmini 4 Argon、GPT-6 Astra、Gemmini 3.5 Flash-Lite、两个量化本地 Qwen3.6） · **动作接口**: policy code / 工具调用 / VLA/WAM 委派
- **环境**: 🧪sim（8 个仿真基准，47 万 rollouts） · **开源**: ⚠️ 未注明
- **Verif**: ✅ verified（摘要 + 模型/策略清单）

## 动机
RUA 系统的成败常被归因于模型强弱，但 harness 与策略能力的适配度未被大规模受控拆解。研究目标：搞清有效 harness 需要同时适配什么、policy code 该怎么组织、何处需要工具/代码帮忙、何时在测试时引入 VLM。

## 架构与机制
- **规模**：47 万 rollouts；8 仿真基准；6 VLM；15 VLA/WAM 检查点（六个 π0.5 微调、MME-VLA、π0、RLDX-1、Xiaomi-Robotics-1 XR-1、DM0.5、WALL-OSS-1.0-lite、Awomo-0.5I WAM）。
- **七项受控研究**：有效 harness 必须同时适配 VLM 与策略能力；给出 policy code 结构、工具/代码介入点、测试时 VLM 引入时机的配方。
- **参考配方 X-Harness**：无权重更新，跨记忆/推理/域移 **+42.8 分**。

## 评测与结果
- 结论：harness 设计与基座模型/策略能力强耦合；脱离策略能力泛化的 harness 配方不成立。

## 关键结论与局限
- 是诊断基准与配方，不是新策略系统；结果绑定所选模型/策略组合。
- 未报告真机；配方的跨本体迁移待查。

## 与自改进的关系
**诊断研究**，无部署后自改进；对照准则不进 L1–L4 分级，作为 harness 设计经验与基准归档。
