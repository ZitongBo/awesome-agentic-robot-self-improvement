# EmbodiedSkills: A Unified Framework for Orchestrating, Training, and Deploying VLA Agents

- **arXiv**: [2609.01281](https://arxiv.org/abs/2609.01281) · **venue**: `arXiv 2026`（v1 [cs.RO] 2026-09-01，浙大 + 南航 + Cornell + DEEP Robotics）
- **级别**: `L1~L2`（固定技能接口 + 可选在线适配） ｜ **改进对象**: Harness & System ｜ **改进载体**: 技能接口 / 前后置检查
- **骨干**: Qwen3-VL 调度器（SFT）+ OpenPI π₀.₅ 低层 VLA ｜ **执行**: 🧪sim（RoboTwin 2.0 / LIBERO / RMBench） ｜ **核验**: ✅ 全文 ｜ **开源**: —

## 一句话
把每个技能决策当"执行提案"：运行时在执行前校验前置条件（preflight）、执行后校验结果（verify），并把规划/执行/验证/恢复全部落成结构化轨迹——接口固定，低层 VLA 可换。

## 机制
- **六相 AgentLoop**：Observe / Plan / Preflight / Execute / Verify / Recover，非固定管线——policy 可随时重观测、改计划、续跑、恢复。
- **策略-运行时分离**：policy 只出三种结构化决策（RunSkill / AdvanceStage / FinishRun）；运行时用 guard 检查相位兼容、参数完备、artifact 新鲜度（陈旧观测自动失效）、合法状态转移，违规决策记为证据而非默默执行。
- **技能契约** k=(typed IO, pre, exec, post, fail)：模型输出只是"提案"，校验通过才变 typed artifact 进共享任务态；失败留痕供下轮决策。
- **训练**：组件级监督为主（planner / scheduler / verifier 各自用 deployment-consistent 轨迹 SFT，低层 VLA 用子任务示范适配）；**GRPO 式闭环在线优化是可选补充**（组内归一 + masked clipped objective），作者明说"episode 级归因太粗，不当作主结果来源"。

## 新增的可执行单元
无。适配只改参数/权重，不新增可命名技能；技能集合在部署中不扩张。

## 评测与数字（全文核验补入）
- **RoboTwin 2.0** 50 任务 × 100 回合：任务适配 π₀.₅ 宏平均 **86.20%** vs LingBot-VA 参照 82.74（**+3.46pp**），39/50 任务提升（Hanging Mug +20 最大）。⚠️ **口径注意**：86.20% 来自**逐任务独立微调的 50 个专精 π₀.₅**（每个任务一个，子任务级示范），摘要措辞精确——"establish the execution performance of the task-adapted low-level VLA policies"，这是执行器成绩**不是框架增益**；+3.46pp 是跨论文引用对比，不构成对 AgentLoop 的证据。
- **LIBERO** 四套件：**97.40** vs OpenPI 官方 96.85（+0.55pp；Long 92.4→**93.6** 最大涨幅）。
- **RMBench 记忆依赖 4 任务**：宏平均 **12.5%**（DP 5.0 / ACT 4.8 / π₀.₅ 5.5 / X-VLA 7.3）——留痕接口在"下一步依赖历史"场景仍远未解决；此负面结果直接写在摘要里，属诚实披露。
- **AgentLoop 消融（本文真正的框架证据）**：5000 回合（50 任务×100），同 planner/低层策略/初态/终评器，宏平均 **Full 86.20 / w/o Verify 48.2 / w/o Subtask 34.4 / One-chunk 19.5**——中间验证 +38.0pp、语义子任务 +51.8pp、可续跑 chunk 缺一不可，是本库同类工作中最干净的回路机制消融之一。

## 局限 · 为什么定这一级
结构上是"固定管线的 RUA"：有 agent、有验证、有数据留存，但**决定改进什么**的环节不存在，留存的数据是否回流由人决定（在线优化"optional"且无主结果）→ L1~L2，不给 L3。全文核验确认此判断：所有收益都来自"接口 + 检查"本身，与跨回合自我改进无关。（2026-12-27 复查注：本文**没有**自我改进卖点——摘要即写 "optional online adaptation"，§4.3 明说在线优化"不当作主结果来源"，RMBench 负面结果写进摘要，诚实度好；真正的口径瑕疵仅在头条 86.20% 系 50 个逐任务专精策略成绩、+3.46pp 为跨论文对比。判级不变。）
