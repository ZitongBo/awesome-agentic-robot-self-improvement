# COME-robot: Closed-Loop Open-Vocabulary Mobile Manipulation with GPT-4V

- **arXiv**: [2404.10220](https://arxiv.org/abs/2404.10220) · **venue**: `ICRA 2025`（BIGAI / 清华 / UCLA，v1 2024-04-16）
- **级别**: `L1` ｜ **改进对象**: Control Interface / Observation ｜ **改进载体**: prompt / 计划（回合内）
- **骨干**: GPT-4V ｜ **执行**: 🤖real（移动操作：差速底盘 + Kinova Gen3 7-DoF） ｜ **核验**: ✅ 全文 ｜ **开源**: —（项目页 come-robot.github.io）

## 一句话
用 GPT-4V 做开放词汇移动操作的闭环：动作原语封装成 Python API、多模态反馈回灌，失败后由 VLM 读图诊断并重规划，桌面对照 CaP* 提升 27.5pp、移动操作提升 25pp。

## 机制
- **Actions as APIs**：6 个原语（explore_global / explore_local / report_observation / navigate / grasp / place）实现为返回多模态反馈（object map、腕部相机图像、布尔成功）的 Python 函数；感知栈 Grounded SAM + ConceptGraphs 场景图，抓取 Contact-GraspNet + MoveIt/RRT，导航 RTAB-Map + frontier 探索 + FMM。
- **GPT-4V as brain**：system prompt（角色 / 反馈处理 / 机器人配置 / API 文档 / CoT+JSON 规范 / tips）→ 生成可执行代码 → 执行反馈（含 report_observation 拍的图）回灌 → 迭代重规划，直至完成或人工终止。
- 闭环三能力：主动感知（调探索 API 补全场景）、situated commonsense（"要倒水的杯子"→选空杯）、失败恢复（视觉验证抓取、重抓、修正误检）。

## 新增的可执行单元
无。子任务都在预定义的移动操作原语集合内。

## 评测与数字
真实卧室 8 任务（桌 4 × 10 回合、移动 4 × 5 回合，回合间换布局）：
- **桌面**：SR **30/40（75%）** vs CaP* 19/40（47.5%）；SSR 123/140 vs 98/138。
- **移动操作**：SR **13/20（65%）** vs CaP* 6/20（30%）；SSR 101/122 vs 76/125。
- **恢复率**：重规划步骤 31/38 成功（RR 17/29 + 14/23）；失败统计（Table IV）：漏检恢复 100%，抓取失败 17/23，验证后仍有 6 个误检（3 个致任务失败）。

## 局限 · 为什么定这一级
所有状态随回合结束清空 → L1。全文核验修正旧版两处：① 旧写"+35%"实为 **+25~27.5pp**（abstract "~25%"）；② 恢复全靠 VLM 读图即时诊断，无跨回合记忆。它是"移动操作 + 闭环"的 L1 上限样本：任务更难，但自进化的层级没变。
