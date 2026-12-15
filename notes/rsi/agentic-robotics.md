# You Don't Need To Stay in The Loop (AgenticRobotics)

- **arXiv**: [2608.07555](https://arxiv.org/abs/2608.07555) · **venue**: `arXiv 2026`
- **级别**: `L3`（自述 toward RSI） ｜ **改进对象**: Harness & System ｜ **改进载体**: 证据门控的交易式改进流水线（skills + 工具注册表 + 训练配方代码）
- **骨干**: LLM controller + 一次性 worker agents + 策略训练后端 ｜ **执行**: 🧪sim（LIBERO-10 / SmolVLA） ｜ **核验**: ✅ 全文 ｜ **开源**: —

## 一句话
把编码 agent 的循环搬到"改机器人策略"上：train–evaluate–improve 做成证据门控、可崩溃恢复的事务。标题是**操作性主张**——人可以离开，不是"选得比人好"；实测里人手选最后 checkpoint 反而赢了所有测量驱动选择器。

## 机制
不可变目标绑定 controller；每轮 Bind→Analyze→Act→Measure→Score→Commit 事务：commit 键崩溃恢复、controller 自己解析评估输出、append-only 证据账本。一切执行物（策略/训练管线/采集台）都是工具：标准化 MCP 调用面、每次调用留记录、五级质量标签（unvalidated→effective→ineffective→stale→deprecated）由测量设置、Wilson 下界排名、**工件变更即作废**。Skills 是可编辑的 Markdown 工作流（29 个 loop skills）。物理与控制面完全解耦。

## 新增的可执行单元
有：工具生命周期 skills（构建/打包/验证/重验）与配方代码改动是新可执行工作流；策略本身也在训练中获得新行为。

## 评测与数字
门控的代价是更少的假晋升而非更好的选择：假晋升 **0.001/次**（硬化后）vs 0.005–0.021（出厂）；可选停止下 anytime-valid；kill 注入零丢失/重复效应；签名验证器检出 **6/6** 类工件篡改。改进战役（SmolVLA / LIBERO-10，目标 ≥70%，起点 55% checkpoint）：27 轮跨 5 天（约 3 天 GPU），round 2 的线性 task-vector soup 测得 63% 封王，此后重配比/续训/动作视界/TIES/自模仿/重训/共蒸馏全部 47–55%；champion 复评 1,200 episodes 池化 **56.5%**——63% 是 metric-best 观测不是能力估计；K=27 选优带来 +9.8pp 乐观偏差。另一筛选复现战役 10 配置 7 个 100%、全部过 90% 门。

## 局限 · 为什么定这一级
本仓库最推崇的一种诚实：不吹性能，吹**审计性**，并把自己输的地方写出来（"挑 checkpoint 不如人"）。判 L3 依据是 skills/工具生命周期工作流与配方代码是新可执行单元；它没有改进"如何改进"（晋升规则固定）→ 不进 L4。
