# AgentChord: Proactive Failure Recovery through an Agentic Task Graph

- **arXiv**: [2605.11951](https://arxiv.org/abs/2605.11951) · **venue**: `RSS 2026`（CUHK-Shenzhen / DexForce；全名 *From Reaction to Anticipation*）
- **级别**: `L1` ｜ **改进对象**: Control Interface / Observation ｜ **改进载体**: 任务图（预置恢复分支 + 编译监视器）
- **骨干**: MLLM（GPT-5 级）编曲三 agent：composer / arranger / conductor ｜ **执行**: 🧪 EmbodiChain + 🤖 AgileX CobotMagic 双臂 ｜ **核验**: ✅ 全文 ｜ **开源**: 📂open（github.com/Jasonxu1225/AgentChord）

## 一句话
执行前就把"可能失败的分支和对应恢复"编进任务图（forward-moving recovery branch），运行时靠编译好的低延迟监视器触发预挂恢复边，零 MLLM 重规划。

## 机制
- **composer**：指令 + 观测 → 有向任务图（节点=语义子目标，边=约束感知转移）。
- **arranger**：对每条名义边预测失败模式 f(z_t)（标量违反函数：位姿漂移 / 倾斜 / 未夹稳 / 跟踪丢失 / 关系失配），生成恢复节点、恢复边与映射 ρ；按 **forward-moving 原则过滤**（禁止回退）。
- **conductor**：分层约束求解器（Dual Annealing 全局 + SLSQP 局部；receding-horizon 路径规划 M=5）把图编译成可中断程序 + 监视器；运行时违反持续超窗即切换到预编译恢复边，**不重规划、不回退**。
- 恢复是"提前设计好的"，不是运行时推理出来的。

## 新增的可执行单元
无。恢复路径在部署前已存在于图中；原子动作库（grasp/place/rotate_eef 等 10 个）固定。

## 评测与数字
- **仿真**（EmbodiChain，3 任务 × 随机掉落扰动 p_p=0.05/0.10）：平均 SR **99.2**（CaM 97.5 / DRM 92.5 / ReKep 92.5 / IM 79.2）；平均耗时 **41.5s**（ReKep 54.4 / CaM 78.1 / DRM 105.9）。
- **真机**（6 长程双臂任务，扰动 1–2 次/回合）：平均 SR **77.5**（CaM 72.5 / DRM 66.7 / ReKep 65.0 / IM 59.2）；平均耗时 **92.2s**（ReKep 107.1 / CaM 130.9 / DRM 143.5）。最难：fold towel 55%、coffee tray 60%。
- **消融**（Table V，3 任务）：预编译恢复边 vs 回退变体 AC-BT：SR 86.7 vs 73.3，耗时 105.6 vs 128.4s——**forward-moving 分支贡献 > 监视器本身**。
- **数据反哺**（IV-E）：Sim2Real-VLA 用 40 条轨迹微调，一半换成 AgentChord 生成的失败-恢复轨迹 → 26/50 → **39/50**（RDT 16、π0 20、GR00T N1.5 15）。

## 局限 · 为什么定这一级
图是静态资产，运行时不新增节点、不修改恢复策略 → L1。全文核验后确认：① 失败分析（IV-D）指出三类失误——arranger 漏掉罕见/复合失败、恢复时 IK 不可行、监视器选错特征（夹爪开度 vs 相对距离）；② IV-E 的数据反哺是**离线辅助**，策略改进不在部署回路里，不改判级。这解释了"图上做恢复"看起来 agentic 却仍停在 L1：改进没有跨回合累积。
