# Who Improves the Robot? Toward Physical Recursive Self-Improvement

- **arXiv**: [2610.18842](https://arxiv.org/abs/2610.18842) · **类型**: position + 分类学（L0–L5） ｜ **核验**: ✅ 全文

## 定位
本仓库最直接的**互补对照**：同样问"谁在改进机器人"，给出 L0–L5 框架，并把 **L5 留给"可被独立验证的递归增益"**。它对 Physical RSI 的定义是双更新：**任务执行系统（harness H + 参数模型 Θ）与改进过程 Φ 同时被物理经验持久更新，且后续改进更有效**。

## 核心框架
两个正交切分：能力层 vs 元层；任务内增益 vs 跨任务增益。Φ 分 Adapt / Train / Ver 三段，另有**独立评估器 E**——Φ 不可读、不可训、不可改 E 的题目与评分（"会讨好自己验收标准的 Ver 不算变强"）。结论很硬：**surveyed literature does not yet demonstrate Physical RSI**。物理 grounding 定义：改动必须依赖"机器人行动时实际发生了什么"（真实世界或物理仿真）；仅来自世界模型 / 人类 / 内部信号的改动不算。

## 对本仓库的用处
① "独立验证"这条要求比本仓库的 L4 判据更严，值得吸收；② 组件归位示例可直接抄：LRLL / ASPIRE 的技能库属 H、ENPIRE 的训练代码属 Φ、MEDAL++ 的 reward classifier 属 Φ；③ `CROSSWALK.md` 已做 L0–L5 ↔ L1–L4 的逐条映射。

## 局限
L5 目前无实例（物理域），框架上半段是空的；physical grounding 把世界模型验证门的价值压得偏低（本仓库口径里 world-model 门是有用的候选筛选器）。
