# Self-evolving Embodied AI

- **arXiv**: [2602.04411](https://arxiv.org/abs/2602.04411)（National Science Review） · **类型**: 综述（具身自进化） ｜ **核验**: ✅ 全文

## 定位
把具身自进化拆成五个软件级组件——**memory self-updating / task self-switching / environment self-prediction / embodiment self-adaptation / model self-evolution**——加一个硬件级 physical embodiment evolution，靠软硬件共同进化闭环运转。

## 核心框架
它有一句判别力很强的话：**adaptive intelligence 改的是"给定系统产生的行为"，self-evolving intelligence 改的是"产生行为的那个系统"**。五块的分法偏"能力清单"而不是"改进落在哪一层"；其中 embodiment self-adaptation 与 model self-evolution 两块正好对应本仓库的两端（Embodiment 空档、权重型 L2）。五组件间双向耦合：本体约束变化会反过来改变记忆相关性与任务切换。

## 对本仓库的用处
当术语词典用：很多论文里的 "self-evolving" 落到这五块之一，能快速判断它到底在改什么。"改行为 vs 改产生行为的系统"这句可直接用作 Scope rule 的通俗版表述。

## 局限
v1 早于 2026 下半年那批 L3/L4 工作（v2 已补新综述但框架不变），缺"元层"维度，无法区分 L3 与 L4；判据不给二元可判定问题，无法直接产出分级表。
