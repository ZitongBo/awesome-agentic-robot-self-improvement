# Envisioning Agentic Robotics: A New Era of Robotic Systems

- **arXiv**: [2611.18359](https://arxiv.org/abs/2611.18359)（v1 11-13 / v2 11-25，Grid Robotics：Qingfeng Lan、Xinchao Wang 等） · **类型**: 立场 + 路线图 ｜ **核验**: ✅ 全文

## 定位
GPT-6 Astra 发布数周内出的范式宣言：给 RUA 形态起了学术名字——**Embodied System 2 = 基座模型 + embodied harness**。参考架构 S2/S1/S0 三层 + 独立实时事件监视器；执行路径三分（分层编排 / 直接控制 / code as policy，同一任务可混用）。

## 核心观点
- **S2 判据可测试**：必须同时做"决定下一步怎么做"与"根据证据判定上一步成没成"两类决策，且从接口可辨识——只编排不验证的 planner、只打分的 success detector 都不算 S2；双系统 VLA 上层出潜表示的（Helix/GR00T N1）不认，出子任务+动作的（π₀.₅）子任务段算。
- **验证四问**：请求被接受了吗 / 执行终止了吗 / 物理效果成立了吗 / 满足用户意图了吗——"工具返回成功"只是中间证据（"抓取按命令执行了但没抓住"）。
- **双轨评测**（模型能力 ⊕ 闭环系统性能，九维度含 memory/safety/cross-embodiment），强调独立结果验证与"环境还在跑"时评（暂停世界掩盖延迟、成本与风险）。
- **数字 vs 物理 agent**：四条假设在物理世界失效（状态不可直读、结果不可自动验证、数据不丰、环境不可廉价复制重置）。
- **路线图**：L1 primitive → L2 task → L3 workflow → L4 role（sustained autonomy），四个研究方向，其一即 **continual improvement from physical experience**。

## 对本仓库的用处
"Embodied System 2"可作 RUA 轨道的对外命名；S2 的"两类决策"判据与本库 Scope rule（诊断→决定改什么→产出改动）几乎同构，可互相印证；L1–L4 delegable-work 阶梯与本库 RSI 分级是两把不同的尺子（责任范围 vs 改进层级），对照读很值；其 §A.8 专节讨论 self-improvement 与 continual learning，是本库立场的旁证。

## 局限
立场文，无自己的实验数字；产业方（Grid Robotics）观点，利益相关；评测框架是提案，尚无落地的标准化评测。
