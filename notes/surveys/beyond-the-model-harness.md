# Beyond the Model: A Survey of Harness Software for Embodied Agents

- **arXiv**: preprints.org [202611.1642 v1](https://www.preprints.org/manuscript/202611.1642)（2026-11-17，SJTU Hongwei Xue / Bin Xu / Jun Xiao 等，DOI 10.20944/preprints202611.1642.v1） · **类型**: 综述（harness 软件层） ｜ **核验**: ✅ 全文（**非归档预印本，引用须标注**）

## 定位
第一个把 **embodied agent harness** 定义为"模型之外的软件层"并做系统综述的工作，覆盖 2022–2026-09-30 文献 + 7 篇 2026-10 预印本；自述约 1/5 引文非归档（集中在 self-evolution 与 monitoring）。

## 核心框架
五职责 × **在线/离线两阶段**：在线（planning / memory / monitoring）负责执行当前任务，离线（skill acquisition / **self-evolution**）负责建设能力，记忆与技能库把两阶段接起来；每职责非必选。方法族逐个带"需要什么、在哪失效"：planning 三段（生成 / 可行性检查 / 动态重规划）、skill acquisition 三范式（程序合成 / 示范 / 奖励）、memory 三段、monitoring 三段（规避 / 检测 / 恢复）。与两篇同期 harness 综述（Zeng 六职责 runtime、Huang 控制面）的关键分歧：**把技能获取与参数更新算进 harness**，理由是机器人的技能不像 shell/编辑器那样现成。
- **§3.5 self-evolution** 是全书最值钱的一节：经验获取（真机自练 SOAR/FIND/RAX、人类示范 TRANSIC/DROC、仿真生成 LRLL/EmbodiRSI/RISE）→ 能力改进（模型外更新 ICAL/ASPIRE/RoboHarness、参数训练 LOTUS/InSight/HERO/RECAP、选择与留存 RPG/RoboFoundry/RegenHarness/TAIL/CLARE/RETAIN/When-Robots-Sleep）→ **RSI 递归迭代**（EmbodiRSI/ENPIRE/RAX/Eureka/HARBOR）。
- **对 RSI 证据的诚实评估**（作者自写，可直接引）：EmbodiRSI 只报两轮更新；SEAR 用预算对齐的重开与无记忆对照；*Who Improves the Robot?* 结论"独立验证的递归增益尚未确立"；*What Stops RSI in Robotics?* **123 轮迭代没跑通冰箱任务**，归因于关系感知弱、早期技能过拟合、评测与记忆误导。"改更多轮 ≠ 端到端更强"。

## 对本仓库的用处
五职责是拆 harness 的现成模板，可对 RUA 轨道每个系统标注"改在哪一职责"；§3.5 与本库 RSI 轨道几乎同题——它按"经验获取/能力改进/递归"分类，本库按 L1–L4 分级，两表可以互相映射；其 RSI 证据评估段是本库"诚实规则"的独立佐证（同判：持续改进的可信证据稀缺）。

## 局限
非归档预印本、约 1/5 引文非归档（作者自己声明），引用须标注来源；无判级、无验证严格性维度（本库 GRADING 的用武之地）；开放问题六项（效率 / 鲁棒 / 泛化 / 模型可得性 / 多机器人 / 评测）只列不答；安全一节把"记忆与自进化存了什么"列为未受保护的攻击面——对 L2+ 系统是真问题。
