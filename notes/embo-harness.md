# Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness

- **arXiv**: [2611.31201](https://arxiv.org/html/2611.31201v1) · **v1**: 2026-11 · **机构**: 未在摘要中列明（项目页 dravenalg.github.io/projects/Embo-Harness）
- **路线**: D · 综述/受控诊断研究（harness 设计空间拆解）
- **基座模型**: GPT-6-Astra（xhigh reasoning）；可接 VLA · **动作接口**: 短固定长度 EEF 绝对动作 chunk；多动作序列；VLA refinement/selection
- **环境**: 🧪sim（RoboLab-120）+ 🤖real（四任务 20 试验） · **开源**: ⚠️ 项目页可见
- **Verif**: ✅ full（HTML 摘要 + 维度表 + 结论片段）

## 动机
前沿多模态模型可直接在闭环 harness 里当策略，但**什么设计原则有效、强性能来自什么能力**仍不清楚。Embo-Harness 是一套系统研究 frontier-model-as-policy harness 的框架。

## 架构与机制（四维设计空间）
- **Prompting**：文本提示 + 高分辨率多视角视觉输入。
- **Planning**：上下文管理、规划策略、模型与推理强度选择。
- **Action execution**：动作表示、chunk 大小、异步推理。
- **Tool use**：动作工具 + 策略模型集成（VLA selection / VLA refinement）。
- 蒸馏出六条经验结论成一份 recipe：优先利用模型原生视觉推理与工具能力，而非手工计划/技能/动作先验。

## 关键发现
- 短多动作序列约占 30%，平均每序列 3 个动作；三种模式：接近-抓取-退回、放下-释放-撤回、重复先前序列。
- **VLA selection**：前沿模型判断何时自己执行/委派给 VLA——提速但掉性能（模型难准确评估 VLA 能力，倾向过度委派）。
- **VLA refinement**：VLA 提动作、前沿模型修正后执行——性能最佳。
- 受控干预表明：模型操作表现更依赖**准确空间目标估计**，而非显式低层关节/轨迹生成。

## 评测与结果
- RoboLab-120：**83.3%** SR，超最强报告基线 **26.2pp**。
- 真机四任务：20 次零样本试验成功 **15** 次。

## 关键结论与局限
- 论点：性能主要来自空间感知而非低层动作理解；手工先验/技能不是必需。
- 结论绑定当前前沿模型能力；灵巧操作、locomotion、触觉仍需额外低层/动态能力。

## 与自改进的关系
**诊断/综述性质**，无部署后自我改进；对照准则不进 L1–L4 分级，作为 RUA harness 设计参考归档。
