# GaP: Graph-as-Policy Multi-Agent Self-Learning Harness for Variational Automation

- **arXiv**: [2607.05369](https://arxiv.org/abs/2607.05369) · **venue**: `arXiv 2026`
- **级别**: `L3` ｜ **改进对象**: Harness & System ｜ **改进载体**: 有向计算图（新节点/新边/新参数）
- **骨干**: 多 agent（Orchestration + Skill Agents，Gemini-3.1-Flash-Lite）+ MORSL 模块化技能库 ｜ **执行**: 🧪sim 自改进 → 🤖real 固化执行 ｜ **核验**: ✅ 全文 ｜ **开源**: 📂open

## 一句话
策略就是一张有向计算图：multi-agent harness 从模块化技能库合成图，再在自生成的内部仿真里并行彩排、迭代改图结构和参数，成图交给边缘解释器固化执行——真机运行期没有 LLM。

## 机制
Orchestration Agent 把 VA（Variational Automation，几何/位姿有变化的持续作业）任务切成功能段 → 各 Skill Agent 从 MORSL 合成局部子图（perception / planning / control 原子节点）→ 汇总接线成可执行图 → 在自动生成的内部仿真（Isaac）里并行彩排 N 个采样实例，注册前后状态推断动作结果 → 失败实例做几何根因定位（占据体 / 铰接体）→ Graph Update 改图（换功能等效节点、改边、改代码参数），直到"成功率×吞吐"加权分进入平台期 → 成图送边缘图解释器反复执行。图生成与图测试分离，防止单个 coding agent 刷分作弊。

## 新增的可执行单元
有：新的图结构（节点/边/拓扑 + 参数）本身就是新的可执行单元，且固化后可离线跑。

## 评测与数字
自建 8 个 VA 基准（4 仿真 + 4 真机）；表 1 共 5500 试次（每格 100 实例）。位置扰动下 VLA 崩得快：π0.5 从 LIBERO-object 0.96 掉到 LIBERO-Pro 0.24 / basket_swap 0.15 / mixed_all 0.20，MolmoAct2 同样掉到 0.10–0.43；**GaP 全程 0.93–0.97**。打包任务 fixed/varied：TipTop 0.34/0.46，**GaP 0.99/0.98**。单 agent 无自学习的 CaP-X 只有 0.01–0.22。GaP 也可以当 VLA 前处理：先把腕相机带到预抓取位再交给 VLA，MolmoAct2 w/GaP 在 mixed_all 0.20→0.66（两倍以上）。真机：单次 pick-and-place 平均 95 s（TipTop）vs **67 s**（GaP）；真机含 UR5 插拔 USB-C（力控探孔）、便携灶爆米花、Franka 双臂翻转板条箱（仿真）。

## 局限 · 为什么定这一级
图是留得下、跑得动、无需模型在环的可执行单元 → L3；运行期解释器不再改图 → 不进 L4。两处防误读：① **基准 I/II 上没跑自学习**（首图即高分），表 1 的分数主要体现结构先验 + 多 agent 分工，自学习的增量没有被单独剥离成消融；② 假设环境几何已知（只未知物体位置），CaP-X 对比被作者自己声明"不公平"，只是单 agent 消融。TipTop 失败多因 M2T2/cuRobo/cuTAMP 规划不出可行解。
