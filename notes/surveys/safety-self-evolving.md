# Safety in Self-Evolving Agents: A Survey

- **arXiv**: [2610.00093](https://arxiv.org/abs/2610.00093) · **类型**: 综述（安全 / 治理） ｜ **核验**: ✅ 全文

## 定位
能力之外的另一半：一旦经验变成**可复用状态**（权重、记忆、工具、技能、工作流），过去的事件就成了未来的原因。它把安全对象从"单次响应/动作"换成"**影响在状态转移间的演化**"。

## 核心框架
**SAVER** 转移中心框架：Substrate（影响住在哪）× Adaptation（哪种操作：添加/抽象/激活/修改/传播/迁移/遗忘）→ Violation（破坏哪些属性：provenance/authority/scope/privacy/integrity/recoverability）→ Exposure（在哪暴露）→ Response（能否遏制/修复/吊销）。最小分析单元是 **substrate–adaptation 配对**——同一条内容作为瞬态上下文无害、作为持久记忆不安全、编译成 workflow 规则或带工具技能后变关键。

## 对本仓库的用处
① 给"验证严格性"标签提供安全侧解释（门控、审计、rollback 为什么必要）；② 它指出证据空白恰在 **descendant repair 与适应恢复后的评估**——即"修好了之后后代是否干净"，这正是自进化系统评测协议要补的；③ 与 AgenticRobotics 的假晋升率、防篡改检测拼成"可信自进化"一节。

## 局限
治理视角，不给能力分级，也不提供可复用的物理域评测协议。
