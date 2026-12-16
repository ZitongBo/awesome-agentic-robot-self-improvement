# Reins: Frontier Multimodal Models Driving Real Robot Arms on Long-Horizon Tasks, Zero-Shot

- **arXiv**: [2611.16632](https://arxiv.org/abs/2611.16632) · **v1**: 2026-11-12 · **机构**: MIT CSAIL + Harvard（Pengfei Ye、Edward H. Adelson 等）
- **路线**: A · 闭源前沿模型 + 固定 harness（真机长程）
- **基座模型**: GPT-6.1 Sol（Ultrafast）/ GPT-6 Astra / Claude Opus 5.5（现成，不微调） · **动作接口**: 18 工具（find=RGB-D 上 SAM 3 / measure≈1.6mm）+ 报接触（move_until_contact，关节电流）与夹持（close_gripper 回报 holding）的原子动作
- **环境**: 🤖real（双臂 6-DoF AirBot Play，头部+腕部 RGB-D，5 长程任务×5 回合/条件） · **开源**: ⚠️ code will be released upon publication
- **Verif**: ✅ 全文

## 动机
前沿模型能规划、能调工具，但直接驱动真机长程接触密集操作时，**手臂在动、模型在想，两边都是盲的**：执行期模型看不到场景变化，思考期机器人停住。

## 架构与机制
- **Actor + 条件动作链**：单次调用内 `do(...)` 串联 ≤8 个调用/16 次执行，每步带检查 ρ_i、until 条件 u_i、重复上限 n_i，**首个检查失败即停**（式 1）——guarded move 的运行时版本（对照：Show-Harness 的动作块是开环的）。
- **Narrator**：第二个模型实例以 1Hz 盯头相机（每窗 ≤20 帧 + 移臂时腕帧），按例外回报 `what_happened`（只报增量/更正/NO CHANGE，静默窗合并）；式 2 给出关键时滞结论：**窗口时长=上一次调用时延，最新帧已陈旧 1–2 个时延**——Sol（1–6s）看洗牌 8–11 个窗口，Astra/Opus（3–40s）只看 2–4 个。
- **回合内记忆四件套**：物体注册表（id+3D 位姿，画进每帧图）、测量形状（遮挡后仍有效的基座系点）、任务台账（plan/mark_step，有未决步 done 会被拒）、双臂持有物状态。
- **场景孪生**：单张头帧构建 MuJoCo 就绪孪生（附录 C），为持续学习预留（本篇未闭环训练）。

## 工具 / 接口
自然语言提示，**无任务特定代码、无技能库**；动作结果含实测数值（如"gripper 未动 24.9→24.8mm，不是 grasp"）。

## 评测与结果（全文核验补入）
- 五任务（猜杯/抽屉 3–4mm 唇/折毛巾/折衬衫/双臂清扫）：GPT-6.1 Sol **88%** 真机回合成功；三模型都每次开得了抽屉。
- **猜杯区分度最高**（场景在 actor 思考时被洗牌）：无 narrator Sol 2/5；Astra 的 narrator 4/5 追住红物，Opus 0/5（两次赢是瞎猜）；**无 harness Sol 全挂**（60 次调用空夹 6–9 次，耗时 8×）。
- 成本实测：按帧计 token（Opus 600–700/帧 vs GPT-6 ~240/帧），缓存策略对比（滑窗把每调用成本从 $0.24 抬到 $0.85）——工程细节全公开。

## 关键结论与局限
收益主要来自 harness：运行时条件链 + 独立 narrator 补感知盲区，而非模型变强。局限（作者自述）：任务知识只走自然语言提示；接触只靠关节电流与夹爪开度；单平台、每条件 5 回合；慢 narrator 报告快变化必滞后（式 2 是结构性的）。

## 与自改进的关系
**L1 边界（in-episode 反馈恢复）**：工具/动作集固定、经验不跨任务留存。但 future work 写得很具体：把成功回合蒸成可复用的动作链+检查、在场景孪生里预演——即"经验→可执行资产"的 L2/L3 预留位，与 BATON 的转移契约是同一直觉。
