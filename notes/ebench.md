# EBench Diagnosis: Direct Control vs. Harness-with-Policy under One Observation Protocol

- **arXiv**: [2610.35832](https://arxiv.org/abs/2610.35832) · **v1**: 2026-10-26 · **机构**: 未在摘要中列明
- **路线**: D · 同观察协议两配置对照诊断（direct control / harness-with-policy）
- **基座模型**: GPT-6-Astra · **动作接口**: direct-action vs. 委派 VLA/WAM
- **环境**: 🧪sim（EBench，本体见 arXiv 2606.18239） · **开源**: ⚠️ 未注明
- **Verif**: ✅ verified（摘要）

## 动机
同一前沿模型，直接控动作 vs. 包一层 harness 调策略，各自边界在哪？在**相同观察协议**下对照两种配置，避免观察差异污染结论。

## 架构与机制
- **Direct control**：模型直接出低层动作。
- **Harness-with-policy**：模型调 VLA/WAM 执行。
- 记录短板：策略调用时机差、无子目标规划、交还控制权时抓握被打断。

## 评测与结果
- Direct control：短程领先、泛化波动最小；长程/桌面/高精度接触落后。
- Harness-with-policy：调 VLA/WAM 后整体持平最强策略，token 大降。

## 关键结论与局限
- 两种配置互补：direct 短程反应快，harness 长程/接触更稳但受交接时机与子目标能力限制。
- 诊断基于 EBench 仿真；真机未覆盖。

## 与自改进的关系
**诊断研究**，无自改进闭环；对照准则不进 L1–L4 分级。
