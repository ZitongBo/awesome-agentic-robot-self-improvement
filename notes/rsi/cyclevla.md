# CycleVLA: Proactive Self-Correcting VLA via Subtask Backtracking and MBR Decoding

- **arXiv**: [2601.02295](https://arxiv.org/abs/2601.02295) · **venue**: `arXiv 2026`（v1 [cs.RO] 2026-01-05，Oxford + Cambridge）
- **级别**: `L1` ｜ **改进对象**: Control Interface / Observation ｜ **改进载体**: 推理时策略（回溯 + 解码）
- **骨干**: OpenVLA + diffusion action expert（微调出 stop/progress 头） ｜ **执行**: 🧪sim（LIBERO 四套件） ｜ **核验**: ✅ 全文 ｜ **开源**: —（正文未给代码链接）

## 一句话
在子任务边界预测"即将失败"（前兆式，而非事后），回退到恢复前置条件的最早子任务重试，重试时用 MBR 解码从 N=8 个采样动作块里选共识轨迹——长程错误复合正是死在边界上。

## 机制
- **进度感知微调**：LLM（GPT-4.1）把演示分解成子任务，按夹爪状态段对齐时间戳；动作维 7→9，新增 stop 信号 s_t 与进度 p_t（0.1 分桶），末步过采样 ×8；与动作联合回归、无独立分类头。
- **VLM 失败预测器/规划器**：进度达 τ_p=0.9 时查 GPT-5.2（第三人称+腕部视角，CoT），输出 transit 或 backtrack（退到恢复缺失前置条件的最早子任务，如掉了就退到抓取）；回退靠**逆放记录的 delta 动作**恢复状态。
- **MBR 解码**：随机种子采 N=8 个动作块假设，按预测末端执行器轨迹的 pairwise L2 距离选期望风险最小者（免费共识选择，无外部 verifier）。

## 新增的可执行单元
无。是同一策略在时间轴上回退与重采样。

## 评测与数字
- **LIBERO**（Spatial/Object/Goal/Long，50 回合 × 3 seeds，四套件联合训练）：**97.6 / 98.1 / 91.7 / 93.6，均值 95.3**——超 GR00T N1（93.9）与 FPC-VLA（86.9），Long 套件 93.6 为全表最高。
- **欠训练 checkpoint 同样受益**：200K 步 73.2→**80.0**（+6.8）、350K 83.2→**89.2**（+6.0）、500K 89.3→**95.3**（+6.0）——补救约半个 checkpoint 的差距。
- **MBR 消融**：N=4→8 提升最大、16 后饱和；L2 优于 L1/L∞/cos/r；弱模型受益更多。
- **开销**：test-time scaling 使总时延 +~30%（A10 215.3s / A100 76.9s，动作 rollout 占大头，MBR 本身 <0.1%）。
- **消融亮点**：always-on MBR 上界 96.9（但 464.3s）；"预测到失败就直接判负"下界 79.7 ≈ 无纠错基线——反证 VLM 预测有效；同时暴露 **VLM sycophancy**（让预测失败就倾向说失败）。

## 局限 · 为什么定这一级
"会回头看"但不会"记住回头看学到的东西"：跨 episode 无留存 → L1。它说明**推理时的自我纠正再精巧也不升级别**，这正是本仓库把 L1/L2 分开的原因。全文核验修正旧版：① 评测全部在 **LIBERO 仿真**（"real robot experiments to be added"），旧记"🤖real"有误；② 回退假设状态可逆，不可逆场景（打翻液体）不适用。
