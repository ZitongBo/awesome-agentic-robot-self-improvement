# Self-Evolving AI for Humanoids: Mechanisms, Safety, and Evaluation of Post-Deployment Self-Improvement

- **arXiv**: [2609.13236](https://arxiv.org/abs/2609.13236) · **类型**: 综述（部署后自进化）

## 定位
把"人形机器人出厂之后怎么自己变强"这件事按**对象**拆开：policy / perception / memory / workflow / body 五层，覆盖面最全。

## 核心框架
四段机制递进：self-learning → self-adaptation → self-optimization → self-generation。这四段大致对应"学会 → 适应 → 优化 → 生成新东西"，可以当作本仓库 L1→L3 的另一种说法。

## 对本仓库的用处
① body 层被正式列为一层，正好补上本仓库"Embodiment 几乎全空"的那一格；② 它把 safety 与 evaluation 放在同一篇里，配 `Safety in Self-Evolving Agents` 一起读，能拼出完整的治理视角。

## 局限
综述口径宽（含感知与本体），判据不给二元可判定问题，因此无法直接产出分级表——这也是本仓库自己定 L1–L4 的原因。
