# Emerge-Harness (Skill4Harness): Harnessing Skill-Specialized VLA for Robot Use Agent System

- **arXiv**: [2612.22178](https://arxiv.org/abs/2612.22178) · **v1**: 2026-12-14 · **机构**: 清华 / 华科 / 南科大 / NTU（与 Emerge-ICL 同组）
- **路线**: B · 技能专属 harness + 每技能一个 LoRA VLA 专家（可重训）
- **基座模型**: GPT-6.1 Sol 主 agent（分解/选调）+ 共享 VLA 骨干 θ（冻结）+ per-skill LoRA 专家（rank 32） · **动作接口**: 技能请求 q=(k, ℓ, b)：技能 id / 局部操作描述 / 最大控制步
- **环境**: 🧪 LIBERO / LIBERO-Plus / RoboDojo + 🤖 Piper 单臂（八阶段 100 回合、插管 50 回合） · **开源**: 📂open（代码 + HuggingFace）
- **Verif**: ✅ 全文

## 动机
把技能塞进单一 VLA 或 prompt，技能边界与执行约束都不清晰；agent 想"只改进某一个技能"时无从下手——技能应当有**专属 harness、专属执行体、专属训练数据**。

## 架构与机制
- **技能级数据构造**：任务示范由 VLM（GPT-6.1 Sol / Qwen3.8 Max）按夹爪事件候选 + 逐技能起止规则切成带时间边界、语义标签、局部指令的技能段（Libero 7 类 / RoboDojo 多类含双臂 acting-arm 标签），结构校验 + 抽样人审，区间扩展覆盖部署时的 entry states。
- **专家训练**：Stage-I 共享稠密 VLA 联合微调 → Stage-II 每技能独立 LoRA（骨干冻结），action-chunk 不跨技能边界、动作通道按 acting-arm 掩码。
- **运行时**：agent 维护计划、发 q=(k, ℓ, b)，harness 路由到对应专家、闭环执行、按完成判据回报；专家可更新而不改调用接口。
- **回训飞轮**：driver 级 collector 记录 rollout → 按技能切段 → 规则过滤（超步数/技能不符/遮挡）→ VLM 评审（查状态变化与执行质量，"夹爪闭了≠抓起来"）→ 接受段并入该技能数据集 → 微调对应 LoRA，递归多轮。

## 工具 / 接口
技能请求三元组 q=(k, ℓ, b)；harness 作用域接口 + 规则动作兜底。

## 评测与结果（全文核验补入）
- **LIBERO**：97.0（w/o adapt，对比 EMERGE-Policy 98.8 / RoboHarness 98.7，分布内略低）；**LIBERO-Plus 七扰动**：89.3 → **92.5**（一轮回训；摘要报二轮 93.5），全场最高（RoboHarness 91.9），layout 93.8 / background 96.6。
- **RoboDojo**：Score/SR 均值 **32.03 / 28.68**，大幅超 EMERGE-Policy 20.46/13.54、π₀.₅ 11.41/6.91（Precision 37.5% 最高）。
- **技能专精消融**：共享稠密 85.6 → 每技能 LoRA **89.3**（+3.7pp；Language +8.4 / Camera +6.0 / Sensor +5.8，仅 Robot State −0.8）。
- **真机**：八阶段长程（Piper 单臂，100 回合）**96% vs 任务级 π₀.₅ 87%**；双管顺序插入 **82% vs 76%**；含光照/布局扰动与执行中断鲁棒性测试。

## 关键结论与局限
技能级 harness + 专家化执行体给出清晰的技能组织方式，且回训飞轮增益是**量化**的（LIBERO-Plus +3.2pp、真机 +9pp）。全文核验补：① 回训增益随扰动维度与专家配置波动（七专家配置在 Robot State/Language/Light 上反而掉 0.7~2.5pp），不是单向变好；② agent 评测放宽了基准步数上限（只动预算不动判据）。

## 与自改进的关系
专家权重被 rollout 数据**自动**回训，但"改什么"由数据飞轮（过滤+评审）决定、**无 agent 决策环节** → 按本库 Scope rule 不入 RSI 轨道（与 MEDAL++ 同判）；全文确认评审只筛数据、不发纠正命令，维持原判。它是 RUA 轨道里"技能级可改进性"的最佳工程样板。
