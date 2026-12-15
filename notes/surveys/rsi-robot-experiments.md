# Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show

- **arXiv**: [2612.06775](https://arxiv.org/abs/2612.06775)（2026-12-04，Zhaoqing He / Hang Li / Xian Pu / Li Wang） · **类型**: 综述（实验设计） ｜ **核验**: ✅ 全文关键节（实验设计节）

## 定位
与本库定位最像的 RSI 综述：把每个 reported gain 追溯到**改了哪个工件 / 反馈来自哪个环境 / 用什么对照评**。覆盖 robot policies、skill libraries、reward / curriculum、agent-written training code、hardware redesign。

## 核心框架
配对实验设计：Δ(B) = E[Y_H(u1) − Y_H(u0)] 按多预算报出 + 报"发现 u1"的成本；**预算作向量**（robot-hours / simulator steps / model calls / GPU-hours / 人介入 / 制造时间）；三重对照 = 同预算 fresh retries / 继承同策略但冻结修订机制 / 相同 logged 轨迹；另有 interactive 对照组。验证纪律：独立测试集不可用于调停止规则；报被拒假设；试验顺序跨站点 counterbalance；罕见失效报 exposure 分母；测 context reset 后留存、新任务学习进展、旧任务 backward transfer（LIBERO lifelong 口径）。

硬结论：AdaRSI 选择性适配用 **34% GPU 时间 + 36% 示范**超过全步适配（RoboCasa365 Composite-Unseen）；"改进过程被改"的唯一直接实验优势在独立复跑间**未定**；保守 reset 规则会靠保留简单状态虚增成功率（Leave No Trace 前向 + reset 联合学习是对策）。

## 对本仓库的用处
比 *Who Improves the Robot?* 的"独立验证"更可操作：Δ(B) + 预算向量 + 三重对照可直接抄进评测协议章节；其"改进过程被改"未定的结论与本库 L4 只给 1 + 2 下沿一致。

## 局限
综述自身不做新实验；hardware redesign 一节证据最薄；数字以原文为准。
