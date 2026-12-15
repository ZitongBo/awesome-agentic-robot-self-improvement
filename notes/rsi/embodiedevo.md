# EmbodiedEvo: Self-improving Coding Agents for Physical Intelligence

- **arXiv**: [2610.18867](https://arxiv.org/abs/2610.18867) · **venue**: `arXiv 2026`
- **级别**: `L3` ｜ **改进对象**: Skills & Behaviors ｜ **改进载体**: 代码技能 + 诊断经验（Lessons）
- **骨干**: coding agent（Astra/xhigh） ｜ **执行**: 🧪sim（RoboDojo-Sim） ｜ **核验**: ✅ 全文 ｜ **开源**: 📂open

## 一句话
coding agent 在每个任务的单个 Playground 场景上把物理反馈蒸馏成可复用代码技能 + 诊断经验，**冻结**后交给全新 agent 去未见场景执行。

## 机制
Playground 是持久循环：改代码 → 执行 → 物理反馈 → 修订 Skills 与 Lessons。Skills = 把固定原语组合成带校验的参数化控制程序（如 rim_pick：接近 + 对位 + 闭合 + 提起后校验是否抓到）；Lessons = 适用条件 / 观察到的失败模式 / 诊断与恢复指引。Freeze 之后 Test 场景各开全新 agent、workspace、Python 命名空间、模拟器，harness 只读、禁 reset、不回写。模型参数、任务目标、机器人接口全程不变。失败任务也能产出可用知识（"未完成 ≠ 无收获"是它明确验证的主张）。

## 新增的可执行单元
有：代码技能。井字棋基线两次空抓、烧掉三分之一预算仍 0 成功；evolved agent 用继承的 rim_pick 第 38 步就留住棋子，0→100% SR。

## 评测与数字
全量 RoboDojo-Sim（2026-10-09 榜单快照）：Score **44.48** / SR **37.82%**，两项均第一——超最强 WAM VPP2 +5.22 分/+5.56pp，超 VLA Simate-beta +10.53/+9.86，超 Agent+VLA PhysicalRSI +8.21/+6.44。配对 dev 集（每任务 5 场景）：无 wiki 14.77 分/8.50% → **38.64 分/30.17%**（+23.87 分/+21.67pp），双方都有 wiki 时仍 +21.75/+21.72。任务级：井字棋 0→100%、积木堆叠 0→100%、模仿分拣 0→80%、传送带匹配 60→100%；记忆依赖类任务增益最大。经验可跨模型：Astra 的经验给 Sol **+8.86pp**、给 Luna **+5.50pp**（产出经验与用经验是两种能力）。成本：Skills/Lessons 每 episode **$5.732** vs 同源 Raw History **$12.203**（**−53.0%**，SR 30.17% vs 29.78% 基本持平）；比无经验 $4.058 仍贵 41.3%。

## 局限 · 为什么定这一级
技能是实打实的新可执行单元 → L3。不进 L4：演化与晋升规则固定，Test 阶段只读、不再演化；只在单场景上学，精细接触控制（插接、液体处理）仍是主要失败面。
