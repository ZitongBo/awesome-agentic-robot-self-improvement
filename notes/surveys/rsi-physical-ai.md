# Recursive Self-Improvement in Physical AI: Mechanisms, Evidence, and Evaluation

- **arXiv**: [2610.38266](https://arxiv.org/abs/2610.38266) · **类型**: 综述（机制 + 证据 + 评估） ｜ **核验**: ✅ 全文

## 定位
第三条独立的物理 AI 分类学，切口是"**持久能力**"与"**产生它的改进过程**"之间的连接。

## 核心框架
L0–L3 四级 rubric 逐字为：task-local adaptation → persistent capability gain → inherited process revision → verified improver gain。关键区分是 **learner（被改的东西）vs improver（改东西的东西）**。L3 的证据门槛最值得抄：**shared learner starts + matched budgets + independent tests**，且分 common-data 与 interactive 两种对照。

## 对本仓库的用处
"learner / improver"这对词是本仓库 L3/L4 分界最干净的表达方式；它的 common-data / interactive 对照正好是 SEAR 那套控制条件的另一种说法，可直接搬进评测协议设计。

## 局限
其 L0≈本仓库 L1（回合内、reset 即丢），L1 把本仓库 L2 与 L3 合并成"持久能力增益"——**不区分"既有动作变可靠"与"新增可执行单元"**，对能力扩张方式的分辨率低于本仓库 L1–L4。
