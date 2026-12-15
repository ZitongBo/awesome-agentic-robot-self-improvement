# Towards Agentic Robots: Model, Data, Environment, and Harness

- **arXiv**: [2610.20442](https://arxiv.org/abs/2610.20442)（2026-10-14，港中文 Dahua Lin / Xiangyu Yue 组 + 复旦） · **类型**: 综述（agentic robots 全景） ｜ **核验**: ✅ verified（摘要 + HTML 关键节）

## 定位
第一篇把 **harness** 与 Model / Data / Environment 平级的全景综述。分类规模：4 域 17 类——Model 5（Training / Perception / Planning / Robot Control / Adaptation）、Data 3（Collection / Annotation / Refinement）、Environment 3（Reconstruction / Task Generation / Benchmarking）、Harness 6（17 类作者自述互相重叠）。

## 核心框架
Harness 章给出逐系统对照表：每系统按 **Skill 形态 × 来源 × 复用 × 更新机制** 四列展开，收录 RoboCodeX、Agentic Skill Discovery、RoboClaw、ENPIRE、AgenticRobotics、HarnessPAI、RACaP——与本库 Track 2 的 L3 名单高度重合。Update 列的判语（"Skill-library revision"、"Registry promotion: live use untested"、"Code frozen at deployment"）就是"新增可执行单元"判据的综述版。

## 对本仓库的用处
- Update 列可与 PAPERS.md "新增可执行单元"列互校；
- 其开放问题"难以判断 agent 到底贡献了什么、决策能否可靠物理执行"，是本库"基座红利 vs harness 红利"判断（Praxis-1 边界笔记）的综述级佐证。

## 局限
分类学综述，不做判级、不做验证严格性评估；细节以 HTML 全文为准，本笔记只核验到关键节。
