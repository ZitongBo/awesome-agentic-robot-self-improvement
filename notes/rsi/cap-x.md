# CaP-X: Benchmarking and Improving Coding Agents for Robot Manipulation

- **arXiv**: [2603.22435](https://arxiv.org/abs/2603.22435) · **venue**: `arXiv 2026`
- **级别**: `L3`（CaP-RL 变体动权重） ｜ **改进对象**: Skills & Behaviors ｜ **改进载体**: 自合成技能库（代码）+ 可选 RL 权重
- **骨干**: coding agent（CaP-Bench 评 12 个模型） ｜ **执行**: 🧪sim（CaP-Gym / Robosuite / LIBERO / BEHAVIOR）+ 🤖real（Franka、R1Pro 轮式人形） ｜ **核验**: ✅ 全文 ｜ **开源**: 📂open

## 一句话
既是基准也是方法：CaP-Bench 给"代码智能体在操作上能到哪"划刻度，CaP-Agent0 从成功执行里**自合成持久技能库**，CaP-RL 再叠一层权重级更新且 sim2real gap 极小。

## 机制
CaP-Gym：agent 写程序组合感知/控制原语控机器人，四级抽象分层（S1 特权状态 → S4 低层）。CaP-Agent0 三件套：多轮视觉差分（VDM，把观测落成结构化文本）、**自合成技能库**（正则抽 S3 成功 rollout 里的函数 → LLM 归纳常复现的任务无关逻辑 → 提升为持久技能，现 9 个函数；单遍合成但设计上可迭代）、并行推理（9 查询单模型或 GPT-5.2+Claude Opus 4.5+Gemini-3-Pro 各 3）。CaP-RL：GRPO 在特权 S1 层后训 Qwen2.5-Coder-7B，修掉"跳步"与幻觉状态，带来因果时序与动态几何推理。

## 新增的可执行单元
有：自合成技能库条目（9 个持久函数）；技能被明确定义为"从成功执行中发现的"，非人写 API。

## 评测与数字
CaP-Bench：12 模型趋势——人为高层抽象好使、抽掉就掉，靠多轮交互/执行反馈/视觉差分/技能合成/并行推理可补回（人类参照 88.5%）；CaP-Agent0（Gemini-3-Pro）7 任务中 **4 个持平或超过人类程序**。真机 R1Pro 轮式人形 BEHAVIOR 取收音机/汽水罐（25 trials/任务）：搜索失败可自适应换策略、抓倒罐可重采抓姿恢复。CaP-RL（仿真 100 trials/任务；真机 Franka 25 trials）：Cube Lift 25→**80%**、Cube Stack 4→**44%**、Spill Wipe 30→**93%**；真机 Cube Lift 24→**84%**、Cube Stack 12→**76%**（人类专家 93/73/100 仿真、92/84 真机）；S1 训练零样本迁移到 S2 与真机，抽象感知 API 让视觉 gap 几乎消失。

## 局限 · 为什么定这一级
同一篇里 L3（新技能）与权重更新（CaP-RL，次要标签）并存，判 L3 并把权重部分单列。技能库当前只做单遍合成（作者称可迭代）；CaP-RL 收敛依赖特权 S1 层规避感知噪声。作为基准，它是这条线的公共刻度：模型代际爬升曲线 + "依赖设计者脚手架"的警告。
