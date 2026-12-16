# From Sliding Windows to Self-evolving Lifelong Memory: VLA Memory Paradigms

- **arXiv**: [2610.23319](https://arxiv.org/abs/2610.23319) · **类型**: 综述（VLA 记忆，10 页短文；海南比勒费尔德应用科技大学 Yong Wang、Keyuan Luo 等） ｜ **核验**: ✅ 全文（HTML 死链，经 PDF 核验）

## 定位
专门讲 VLA 的记忆：**Scope–Persistence 双维**分六范式——sliding window（OpenVLA）→ implicit fusion（π₀/OpenPI）→ explicit retrieval（MemoryVLA/MemER/KEMO/Embodied-RAG）→ training-period（MAP-VLA/GR-2）→ deployment-time persistent（ELLMER/RoboMemory/KARMA/ECHO）→ **self-evolving lifelong memory（新兴前沿）**。

## 核心观点
- 六维对比（Scope / Memory Form / Persistence / Speed / Forgetting / **OSS maturity**）+ 四生命周期机制（representation / retrieval / update / consolidation）。
- **能力与开源成熟度负相关**：越强的记忆机制（persistent / self-evolving）越没有可用实现（OSS=Low/No mature implementation）；"persistent deployment-time memory 与 self-evolving memory 因缺少全栈实现仍是开放挑战"。
- 明确承认：**全自动自进化记忆在当前 VLA 系统里尚未被证明**（paradigm 6 只是"prospective"）。
- benchmark 批评到位：现有评测只测任务级指标，缺记忆保留率 / 检索有效性 / 记忆效率的量化协议——与本库 BENCHMARKS 章的观察一致。

## 对本仓库的用处
解释为什么 L2 里记忆型工作这么多（BATON、ME-Brain、SafeMem、SimplEvo）：记忆是当前最便宜、最稳的留存手段，也是 L3 技能库的存储底座；其六范式阶梯与本库 L1（前三范式）/L2（第四五范式）/L3+（第六范式）大致对齐，可作外部参照系。

## 局限
只谈记忆，不谈"记忆里的东西能否变成可执行动作"，因此无法区分 L2 与 L3；评分是代表性系统间的相对定性比较、非绝对测量（作者自述）；10 页短文，参考文献含数篇离题自引（行人过街预测），严谨性一般，引用其分类框架可以、引其评级须回原文核对。
