# HyperAgents (DGM-H): Open-Ended Evolution of Self-Improving Agents

- **arXiv**: [2603.19461](https://arxiv.org/abs/2603.19461) · **venue**: `arXiv 2026`（v1 [cs.AI] 2026-03-19，UBC/Vector + FAIR@Meta + NYU；Jenny Zhang、Jeff Clune 等）
- **级别**: `L4`（仿真/软件域参照） ｜ **改进对象**: Diagnostic / Meta mechanism ｜ **改进载体**: 可编辑的 meta agent（自己的代码）
- **骨干**: 冻结 FM + 工具（bash / 文件编辑）的自指超 agent ｜ **执行**: 🧪sim（含 Genesis 机器人奖励设计） ｜ **核验**: ✅ 全文 ｜ **开源**: 📂open（github.com/facebookresearch/Hyperagents）

## 一句话
把 agent 拆成"干活的 task agent"和"改自己的 meta agent"，合并进**同一个可编辑程序**并让 meta agent 也能改自己——产生未来修改的机制本身进入演化空间（metacognitive self-modification），因此不再依赖 DGM 那个"评测任务与自我改写技能恰好对齐"的隐含假设。

## 机制
- **超 agent**：task agent + meta agent 同为一个 Python 程序（图灵完备，可改任意代码），meta 修改目标包括 meta 自身 → 不再有"meta-meta 无穷倒退"，层级坍缩进单一可编辑对象。
- **DGM-H**：继承 DGM 的档案库开放式探索（按表现 ∝、按成功子代数反比 概率选父），交替"元认知自改写 / 评测入库"两阶段；主实验中**父选择机制固定不可改**（E.5 有初步探索），以隔离超 agent 自改写的贡献。
- 跨域联合优化：同一 run 同时优化 paper review + robotics reward design，任一域分阶段评测不过 → 全部记零，迫使超 agent 学会分配算力（算力感知规划是自发涌现的 meta 改进之一）。

## 新增的可执行单元
有（修改机制层面的新单元：持久记忆、表现追踪基建、自动偏差检测、prompt 模板系统等都是被超 agent 自己发明的）。

## 评测与数字（全文核验补入；5 run 中位数 + bootstrap CI）
- **Polyglot 编码**（80 迭代，对齐 DGM 设定）：训练子集 0.140→**0.340**，全量 0.084→**0.267**——与 DGM（0.142→0.307）相当，但 DGM-H 没为编码做任何手工定制。
- **Paper review**（测试集）：0.0→**0.710**（CI 0.590–0.750），超静态基线 AI-Scientist-v2 reviewer（0.630）与手工定制的 DGM-custom（0.590）；原版 DGM 直接用 = **0.0**（其指令生成机制是编码专用的）。
- **机器人奖励设计**（Genesis 四足，训练=向前走，测试=最大化躯干高度）：0.060→**0.372**，超默认奖励 0.348；DGM-H 几乎总能想出"跳起来"的奖励，DGM-custom 常卡在"站高"局部最优。
- **消融两个都塌**：w/o self-improve 0.0 / 0.213，w/o open-ended 0.0 / 0.116——元认知自改写和档案库缺一不可。
- **跨域迁移（imp@50，IMO 数学阅卷）**：初始 meta 和 DGM 迁移 agent 增益 ≈0；从 paper review/机器人域长出的**超 agent 迁移后 imp@50 = +0.630**——"学会如何自我改进"是可迁移、可跨 run 复利的。

## 局限 · 为什么定这一级
结构上是最干净的 L4 定义（可编辑 meta 层 + 经验证据 + 5 run 统计）。但具身证据只到**仿真奖励设计**（奖励函数 → RL 训练四足），**没有真机操作证据** → 只能作为对照，不能算物理 L4。其余缺口：父选择机制仍固定（自指不彻底）、FM 冻结（改进上限被推理能力卡住）、成本高（附录 D.2 有估算）。
