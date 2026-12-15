# A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve

- **arXiv**: [2507.21046](https://arxiv.org/abs/2507.21046) · **venue**: `TMLR 2026` ｜ **核验**: ✅ 全文

## 定位
软件侧最系统的分类学（77 页）。正文组织为三基础维度 **what / when / how**，标题里的 **where 指部署域**（通用 vs 编程 / GUI / 金融 / 医疗 / 教育），不是"改哪一层"——引用时别搞反。

## 核心框架
What = 改哪个组件：model / context（memory + prompts）/ tools / **architecture**（单/多 agent）；When = intra-test-time（ICL）vs inter-test-time（SFT / RL）；How = reward-based / imitation & demonstration / population-based，横切维度 online-offline、on-off-policy、reward 粒度。Evaluation 独立成章：adaptivity / generalization / efficiency / safety × static / short-horizon / long-horizon。

## 对本仓库的用处
① "改哪个组件"的术语与本仓库"改进对象"六维高度重合，可直接借它的词汇描述 harness 层；② 它把 intra/inter-test-time 分开，正是本仓库 L1 与 L2+ 的分界线；③ 其评估目标清单（尤其 retention）是本仓库评测协议章节的现成骨架。也方便解释为什么"改 workflow"在具身域会升级成 L3（workflow 一旦是代码，就可能新增可执行单元）。

## 局限
软件域的 workflow ≠ 物理执行，缺少"新动作是否物理可行"这一层判断；abs 摘要写三维度、标题写四问，引用时以正文三维度为准。
