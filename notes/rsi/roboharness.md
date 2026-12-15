# RoboHarness: Memory-Driven Orchestration of Heterogeneous Robot Policies

- **arXiv**: [2607.18060](https://arxiv.org/abs/2607.18060) · **venue**: `arXiv 2026` · **机构**: Huawei Noah's Ark
- **级别**: `L3`（变体） ｜ **改进对象**: Harness & System ｜ **改进载体**: 符号谓词 + 交接动作（+ 部分权重）
- **骨干**: 多策略异构编排 ｜ **执行**: 🤖real ｜ **核验**: ✅ 全文 ｜ **开源**: ⚠️ 部分（SIMPACT 低层抓取位姿微调）

## 一句话
PDDLLM 学会**新的符号谓词**，Memory-Bridge 合成**交接动作**——把"什么时候该换策略"从人写规则变成可学习资产。

## 机制
多策略（异构 VLA/控制器）→ PDDLLM 用谓词描述"当前处于哪种可执行前置状态"，谓词集合可扩张 → Memory-Bridge 记忆化地合成策略之间的交接动作 → SIMPACT 顺带微调低层抓取位姿。判据是"在线证据 + 回归检查"。

## 新增的可执行单元
有：新符号谓词 + 新交接动作（两者都是此前不可执行/不可判定的单元）。

## 评测与数字
LIBERO-Plus **91.9%**。

## 局限 · 为什么定这一级
"predicate" 与 "handoff action" 都属于新增可执行单元 → L3。注意部分权重被微调（SIMPACT），这是次要标签，不影响级别；但开源只到部分组件，复现要打折。
