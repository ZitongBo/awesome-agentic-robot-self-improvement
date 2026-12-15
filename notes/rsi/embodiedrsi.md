# EmbodiedRSI: Active Continual Robot Learning via Hypothesis-Guided Co-Evolution

- **arXiv**: [2610.10498](https://arxiv.org/abs/2610.10498) · **venue**: `arXiv 2026`
- **级别**: `L3`（自述 RSI） ｜ **改进对象**: Skills & Behaviors ｜ **改进载体**: 代码 + 技能共演化（🧊frozen 基座）
- **骨干**: 冻结 VLA（SmolVLA，真机 SO-101 臂）+ 快慢双系统 agent ｜ **执行**: 🧪sim（RoboCasa365 / LIBERO-Pro）→ 🤖real 零样本迁移 ｜ **核验**: ✅ 全文 ｜ **开源**: —

## 一句话
自己决定"下一步做哪个物理实验"（信息价值选实验），代码与技能**成对共演化**，记忆按"对后续改进值不值"用 RL 学着留；物理试验被当稀缺资源主动分配，而不是随便烧。

## 机制
快系统维护**假设图**（代码/技能假设为节点、refines 为边，Beta 置信跟踪证据）→ Value-of-Information 实验选择：挑能区分相互竞争假设的物理实验 → 实验结果触发 Code-Skill Co-Evolution（候选"代码+技能"对与各自单独组件**同初始状态对照**，取证据支持的组合）→ 慢系统建分层记忆，Reward-Grounded Memory Learning 用 RL 按下游价值（后续任务提升、探索不确定性下降、实验效率）选择保留哪些记忆。基座 VLA 权重全程冻结。

## 新增的可执行单元
有：代码与技能假设经证据物化为新的可执行代码/技能（共演化明确产出新组合而非只调参）。

## 评测与数字
RoboCasa365：**77.0%** 总体 / **71.3%** Composite-Unseen（最优基线 40.1%）；LIBERO-Pro **86.8%**。真机（SO-101 + 冻结 SmolVLA，30 trials/条件）：总体 46.0→**71.3%** 零样本迁移仿真进化的 harness；筹码算术 10→**90%**、奥利奥入碗 70→86.7%、蛋糕叠罐 63.3→76.7%、毛巾折叠 26.7→46.7%，但**眼镜桥抓 60→56.7% 下降**。消融：共演化 71.3 vs 仅技能 55.6（Composite-Unseen）；VoI 选择 vs 随机探索（50 episodes）72.9 vs 27.1、AUC 0.635 vs 0.309；记忆学习 检索式 61.7 / 仅任务奖励 PPO 65.2 / 全量 71.3。LIBERO-Pro SPAT-T 案例：VoI 在 50 episodes 内滚动成功率到 100%（"物理 Aha moment"），随机选择到 100 episodes 仍在 75% 附近晃。

## 局限 · 为什么定这一级
"主动挑探索点"接近 L4 所需的元层判断，但假设形式与选择准则是人设的、不自我修订 → L3。眼镜抓取下降提醒：共演化不保证单调。作者自留的下一步（用 harness 选的轨迹在线更新模型权重）恰好是本仓库关注的"代码+权重双载体"方向。
