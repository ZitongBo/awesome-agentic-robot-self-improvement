# Beyond the Model: A Survey of Harness Software for Embodied Agents

- **arXiv**: preprints.org [202611.1642 v1](https://www.preprints.org/manuscript/202611.1642)（2026-11-17，SJTU Hongwei Xue / Bin Xu / Jun Xiao 等，DOI 10.20944/preprints202611.1642.v1） · **类型**: 综述（harness 软件层） ｜ **核验**: ⚠️ 摘要级（摘要 + 引言；**非归档预印本，引用须标注**）

## 定位
第一个把 **embodied agent harness** 定义为"模型之外的软件层"并做系统综述的工作，覆盖 2022–2026 文献（约 1/5 引文非归档）。

## 核心框架
五职责分解：planning / skill acquisition / memory / monitoring / **self-evolution**——最后者正是 RSI 轨道在 harness 上的接口位。散件归位：SayCan 的可行性打分、CaP 的生成式调 API 程序、ConceptGraphs 的物体图、DoReMi 的执行期约束检查、SOAR 用自采数据改进策略。引 Anthropic Frontier Red Team：模型分数与机身和控制接口同样相关。

## 对本仓库的用处
五职责是拆 harness 的现成模板，可对 Track 1 每个系统标注"改在哪一职责"；self-evolution 职责的空缺即本库 RSI 判据要填的格子。

## 局限
非归档预印本、约 1/5 引文非归档，引用须标注来源；无判级、无验证严格性维度；开放问题（效率 / 鲁棒 / 泛化 / 模型可得性 / 多机器人 / 评测）只列不答。
