# TinyAstral: Transferring Self-Evolving Harnesses to Tiny Generalist Manipulation Agents

- **arXiv**: [2610.41216](https://arxiv.org/abs/2610.41216) · **venue**: `arXiv 2026`（v2）
- **级别**: `L3` ｜ **改进对象**: Harness & System ｜ **改进载体**: harness 代码 → 蒸馏进 4B 学生
- **骨干**: 冻结开源教师 + 前沿 LLM 编辑者 + 4B 学生 ｜ **执行**: 🧪RoboTwin ｜ **权重**: harness 冻结、学生另训 ｜ **核验**: ✅ 全文 ｜ **开源**: 项目页（代码未见）

## 一句话
两段式：先让前沿 LLM 读教师轨迹、提 harness 修订，**每次修订都要过配对统计检验**；再把定稿 harness 冻结，把教师轨迹（含推理与失败恢复）蒸馏进 4B 学生。

## 机制
harness = 工具 + 反馈 + 记忆 + 恢复逻辑。第一阶段 RSI 只改 harness，教师权重冻结；接受准则不是"均值涨了"，而是配对统计检验显著。第二阶段收集教师在该 harness 下的轨迹，训 4B 学生替换教师、沿用同一 harness——于是"harness 的增益"被搬进小模型。

## 新增的可执行单元
有：harness 演化带来的新工具/新恢复路径。

## 评测与数字
RoboTwin：教师 **33.4% → 63.6%**，4B 学生 **62.8%**。四个 harness 版本上学生都贴着各自教师，且**后版本训出更强的学生**；harness 增益可迁移到其他冻结规划器且无需重训。同 episode 对比：胜过开源 4B agent、开源 27B 的 harness-RSI 模型 SenseNova-RoboRSI，以及"自家教师 + 三个竞品 harness"的组合。三个未参与 RSI/训练的基准上接近 552B 规划器跑同一 harness；实测部署约用教师 **1/5** 加速器时间。

## 局限 · 为什么定这一级
"配对检验"是这条线里最该抄的严格性设计；把 harness 增益下沉到 4B 也是真问题的解法。但它只证明小模型能继承 harness，没证明 harness 能改进"如何改进" → L3。
