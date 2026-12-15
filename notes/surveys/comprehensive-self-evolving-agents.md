# A Comprehensive Survey of Self-Evolving AI Agents

- **arXiv**: [2508.07407](https://arxiv.org/abs/2508.07407) · **类型**: 综述（软件侧） ｜ **核验**: ✅ 全文

## 定位
软件域自进化 agent 的宽口径综述，覆盖面最广的一份。配套仓库 [EvoAgentX/Awesome-Self-Evolving-Agents](https://github.com/EvoAgentX/Awesome-Self-Evolving-Agents)。

## 核心框架
统一框架是**四组件反馈回路：System Inputs → Agent System → Environment → Optimisers**，技巧按"优化器改 Agent System 的哪个组件"铺开（模型 / 记忆 / 工具 / 工作流等），另有领域特化章节（生医 / 编程 / 金融）与评估-安全-伦理章节。注意它的 **Optimisers 是一等公民**——正好对应本仓库 Scope rule 里"只经优化器落权重、无 agent 决策"被排除的那一批（MEDAL++ 等）在软件侧的镜像。

## 对本仓库的用处
做**跨域对照**：软件域已经有 Darwin Gödel Machine 这样的完整 L4，具身域没有——差异不在算法，而在验证成本与不可逆性。它的四组件回路可当"改进决定权在哪"的判别模板。

## 局限
不含物理约束（不可逆、数据昂贵、动力学误差），直接搬到机器人上会低估 L2→L3 的难度。
