# Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents

- **arXiv**: [2607.08448](https://arxiv.org/abs/2607.08448) · **venue**: `arXiv 2026`
- **级别**: `L2` ｜ **改进对象**: Skills & Behaviors（记忆侧） ｜ **改进载体**: 记忆（轨迹符号化 + 成功规则 + 失败模型）
- **骨干**: 冻结 VLA + 六个解析式原语 ｜ **执行**: — ｜ **核验**: ✅ 全文 ｜ **开源**: —

## 一句话
冻结 VLA、固定六个原语，靠三层记忆（任务记忆 / 全局记忆 / 失败模型）把 VLA 逼成可靠的原子动作。

## 机制
Task Memory 存"这个任务成功过的原语序列"（已符号化），Global Memory 存成功判据与失败模式，agent 在调用前检索、调用后写入。原语库**明确声明不在部署中扩张**——这是它停在 L2 的直接原因。

## 新增的可执行单元
无。原语始终是那六个。

## 评测与数字
LIBERO-Pro **82.4%**。

## 局限 · 为什么定这一级
记忆越攒越厚，可执行动作集不变 → L2。它的价值是给出"纯记忆型 harness"的性能上界，方便和其他 L2 系统对齐比较。
