# RoboLive（边界参考）

- **arXiv**: [2612.15093](https://arxiv.org/abs/2612.15093) · **路线**: Latent2Target + 多速率 harness
- **执行**: 🧪 + 🤖xArm6 ｜ **核验**: ✅ verified ｜ **不判级**：不是工具/CaP agent

## 是什么
直接从 VLM 的 attention 里读数出**连续动作目标**（Latent2Target），再用多速率 harness 把慢的 VLM 推理和快的控制分开跑。

## 关键结果
LIBERO-PRO **6× 加速**；RoboLab 8 个合取任务零样本；真机 xArm6 **24/25**。

## 为什么是边界
它把"动作"从语言/代码输出搬到**隐空间读出**，绕过了 tool 调用与代码合成——所以既不是 T 类也不是 C 类 RUA。它证明的是"VLM 内部已经有动作信息"，属于接口层发现，而非 agent 编排。

## 与本仓库的关系
读它的价值在一条判断上：如果 attention 真能直接给出动作目标，那么"agent 每步付一次 token"的成本结构会被改写。这也是它被收进来当对照的理由。
