# Intrinsic Robot Rewarding (IRR): Reusing VLA Representations for Autonomous Evaluation and Policy Improvement

- **arXiv**: [2609.17115](https://arxiv.org/abs/2609.17115) · **venue**: `arXiv 2026`（v1 [cs.RO] 2026-09-15，Deggendorf Institute of Technology）
- **级别**: `L1`（**立场/提案文**，回路未闭合） ｜ **改进对象**: Control Interface / Observation（评审通道） ｜ **改进载体**: 评分器（复用 VLA 表征）
- **骨干**: 冻结 VLA 视觉编码器（DINOv2/SigLIP）+ kNN 参考库评分 ｜ **执行**: 🤖real（COMAU Racer 3 TRL-4 demo，仅基线） ｜ **核验**: ✅ 全文 ｜ **开源**: —

## 一句话
把冻结 VLA 的中间表征 + 模仿示范的成功终点直接拿来当"任务是否成功"的自动评分器（参考库 + kNN 距离 → 指数分），减少人工打标——**这是一篇提案**，评分器本身尚未接入策略改进回路。

## 机制
- **参考库**：每个任务把示范成功终点嵌入（冻结编码器、池化、L2 归一）存为 Z⁺；指令选库，一库多原型（允许多种合法终态）。
- **评分**：kNN 平方距离 d_g → s=exp(−d/τ_g)；可选 persistence 分（窗口内取 min 防瞬时误匹配）；阈值 η_g 判成功/失败（提议指标：误报 ≤2%、灵敏度 ≥90%）。
- **规划中的改进回路**：模仿 VLA 冻结 + **residual RL（SAC）**学有界笛卡尔修正，IRR 分做终态奖励——论文明确这是 "proposed research"，不是已报结果。
- 定位诚实处：作者区分了 positive-only 与 calibrated 变体、独立人工审计（盲标视频）不回流训练、"类似 ≠ 完成"的 near-miss 案例显式列出。

## 新增的可执行单元
无。

## 评测与数字（全文核验补入）
**IRR 部分零实验**——全部是 reward 形式化 + RQ1–RQ4 + 评测设计。唯一数字来自基线 demo 系统（引自一篇 in-preparation 稿）：245 条示范、**28/50（56%）**成功、20 次超时、2 次奇异位形/急停，成功回合 39.16±9.50s；失败主因是末端没对准物体（8/22）——正是 IRR 想用 outcome 反馈修的地方。

## 局限 · 为什么定这一级
它提供的是 L2/L3 回路里"验证器"那一块零件，自己不成回路 → L1。且比一般 L1 更"前"：**连验证器的有效性都还没测**（RQ1 误报率、RQ2 增益全是待答问题）。放在本仓库是因为**诚实验证**是自进化的瓶颈：没有便宜的自动评分，就没有可持续的自我改进——这篇把"复用现有表征做评分器"这个工程直觉写得最清楚，可当作验证器设计的 checklist。
