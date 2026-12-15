# Self-Evolving AI for Humanoids: Mechanisms, Safety, and Evaluation of Post-Deployment Self-Improvement

- **arXiv**: [2609.13236](https://arxiv.org/abs/2609.13236) · **类型**: 综述（部署后自进化） ｜ **核验**: ✅ 全文

## 定位
把"人形机器人出厂之后怎么自己变强"这件事按**对象**拆开：policy / perception / memory / workflow / body 五层状态元组，覆盖面最全。

## 核心框架
四段机制递进：self-learning → self-adaptation → self-optimization → self-generation（自主性递增），大致对应"学会 → 适应 → 优化 → 生成新东西"，可当本仓库 L1→L3 的另一种说法。安全部分是进化算子的设计约束：**admissible evolution + world-model 验证门 + 人类监督信封**。评估观很对：应跟踪**演化轨迹**而非固定 checkpoint。

## 对本仓库的用处
① body 层被正式列为一层，正好补上本仓库"Embodiment 几乎全空"的那一格；② 它引用 BFM-Zero / WMPO / REFLECT / Phoenix 说明"改进不必改权重"（改 world model / 反思机制也算）；③ 它自己承认**缺专门 benchmark**——这正是本仓库评测协议章节的空位。与 `Safety in Self-Evolving Agents` 一起读能拼出完整治理视角。

## 局限
综述口径宽（含感知与本体），判据不给二元可判定问题，因此无法直接产出分级表——这也是本仓库自己定 L1–L4 的原因。
