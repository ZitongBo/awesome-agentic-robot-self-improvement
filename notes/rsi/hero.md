# Practice Makes Policies (HERO): Bootstrapping and Consolidating Robotic Capabilities from Zero Human Demonstrations

- **arXiv**: [2607.26809](https://arxiv.org/abs/2607.26809) · **venue**: `arXiv 2026`（v1 [cs.RO] 2026-07-29，上交 + Sussex）
- **级别**: `L3` ｜ **改进对象**: Skills & Behaviors ｜ **改进载体**: 可复用行为 → 闭环视觉运动策略
- **骨干**: 分层 agent（Gemini-3-Flash 编排 + L1 启发式 / L2 范例迁移 / L3 π₀.₅ 反射策略） ｜ **执行**: 🤖real（Franka Panda + 4×RealSense D435i） ｜ **核验**: ✅ 全文 ｜ **开源**: —（项目页 hero-agent.github.io）

## 一句话
类比"反复练习形成肌肉记忆"：从**零人类示范**起步，自举经验 → 靠经验迁移快速攒可复用行为 → 把反复出现的交互**固化成高效的闭环视觉运动策略**。

## 机制
- **三级能力谱**：L1 Heuristic Bootstrapper（VLM 关键点标注 + Depth-Anything-3 重建，4 个原语 grasp/place/push/pull 零样本拼装）；L2 Exemplar Accelerator（MT3 式刚体运动迁移：word-level LCS 检索历史成功轨迹 → PointNet++ 出旋转初值 + GICP 精配准 → 整条示范轨迹 warp 到新场景）；L3 Reflexive Policy（π₀.₅ 视觉运动，**用自采数据训练 10k 步/任务**）。
- **双回路编排**：**H2E2R 演化**——未见子任务走 L1，有可迁移范例走 L2，成功轨迹自动评估入库（94.5% 正确接收/拒绝），任务完成后自动生成"反向任务"复位场景（成功率 84.3%），攒够后过滤、训 L3；**R2E2H 执行**——L3 优先、失败回退 L2、再回退 L1（各层最多 3 次重试），每步后 orchestrator 判 {successful, failed, call_human} 并重规划。

## 新增的可执行单元
有：固化出来的闭环视觉运动策略（此前不可执行的交互，且是权重级新能力）。

## 评测与数字（全文核验补入）
- **自主采集**（4 任务：Package Picking / Block Stacking / Drawer Search / Cuboid Discovery）：共 **664** 条正/反向子任务轨迹，人工介入仅 **1.03s/子任务**，最长 **46** 个连续自主循环零介入；数据贡献 L2 58.4% / L1 41.6%，采集效率 L2 **1.32** vs L1 0.85 成功条/分钟。
- **执行**（30 回合/任务）：完整 HERO **86.0% SR / 3.9min**（96.7/66.7/86.7/93.3），> L1+L3 82.7 > L1-only 76.0 > L3-only 70.0 > L2-only 66.7；去掉重规划全面掉 10~12pp。扰动下 L3 子任务 SR 67.2%，L1/L2 开环扛不住。
- **部署画像**：成功子任务 **86.7% 由 L3 直接完成**（L2 回退 6.5%、L1 6.8%）——"肌肉记忆"闭环形成；延迟 L1 46.6s > L3 37.9s > L2 21.0s/子任务。
- **失败分析**（120 回合）：73 无失败；执行级 33（L3 策略执行错 17 为主）+ 编排级 14（规划错 12、监视仅 2）；41 次中间失败经闭环恢复 30 次 → 总 103 成功。

## 局限 · 为什么定这一级
"零示范"是这条线里最有分量的设定，固化产物是可执行策略而非技能条目，判 L3 站得住。全文核验补齐旧版两个缺口：① **会更新权重**——L3 每任务用自采数据训练（2×A100 5h），数据由 agent 自选自评；② 规模化稳定性有失败分析兜底。真正卡 L4 的是原语空间仍是人工预设（grasp/place/push/pull），作者自认"无法自主发现新技能抽象"——这就是 L3 与 L4 的边界。
