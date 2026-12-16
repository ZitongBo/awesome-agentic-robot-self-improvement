# BATON: Long-Horizon Manipulation via Agentic Subtask Exploration and Transition-aware Memory

- **arXiv**: [2608.16889](https://arxiv.org/abs/2608.16889) · **venue**: `arXiv 2026`（v1 [cs.RO] 2026-08-17，USC / UCF；全名 *Don't Drop the Baton*）
- **级别**: `L2` ｜ **改进对象**: Memory & Knowledge ｜ **改进载体**: 语言记忆（子任务解法 + 转移契约）
- **骨干**: 冻结 π₀-family VLA（Harness VLA 配置）+ LLM coding agent（explorer / verifier / scheduler 三角色） ｜ **执行**: 🧪sim（RoboMemArena，千步级） ｜ **核验**: ✅ 全文 ｜ **开源**: —

## 一句话
冻结 VLA 不动，把"子任务解法"探索-固化成语言记忆，并把子任务之间的**三种转移**（invocation / handoff / lookahead）显式写成可检查的契约——长程任务的失败大多死在接缝上，不在技能上。

## 机制
- **子任务即探索单位**：整任务探索代价 ~Tᴷ 且失败无法归因；Baton 先分解成 K 个子任务 + K−1 个 handoff 边界，逐个在短程域探索（代价 ~T·K），成功解法（staging waypoints + VLA 调用 + 终止检查，全部符号化感知查询）写入记忆，再分层向外组合验证。
- **转移感知记忆**（节点存解法与失败条目，**边存契约**）：
  ① **invocation transition**：verifier 看腕部相机，就绪条件满足才放行 VLA_ACT（如"两指出现在门把手两侧"）；
  ② **handoff transition**：边界记 entry condition，前任残留（如夹爪残留横转）由 verifier 用解析原语修复后再进下一子任务；
  ③ **lookahead transition**：scheduler 读剩余计划，从**同一子任务的多个竞争解法（rival strategies）**中选后继能继承的那个（侧抓进微波炉 vs 深顶抓运液体）。
- **写回即自我改进**：执行违反契约就写回、把违规解法在该转移下封禁；解法集随"服务过的边界"增长，教训附着在转移上、一次付费、跨任务继承。全程零参数更新。

## 新增的可执行单元
无（新内容是既有解析原语 + VLA_ACT 的编排程序与契约，不新增能力）——但 rival 解法是**可复用的运行时策略资产**，比纯"检索条目"更接近技能库。

## 评测与数字
**RoboMemArena**（26 个千步家庭任务，4 类：transferring 4 / occlusion 11 / counting 7 / sequence 4；探索只在 seed 50，评测 seeds 51/52 取均值）：
- **TSR 57.7 / CSR 78.8**，超最强已报系统 FrameSamp+Modul（46.1 / 63.9）**+11.6 / +14.9pp**，且**两项均超过 GT 记忆 oracle**（46.1 / 64.8）。
- 分类 TSR：occlusion 50.0（此前所有方法 ≤39.1）、counting 68.8、sequence 83.4、transferring 39.4（落后系 task 19 的 BDDL 场景在 held-out seed 上定义有误，任何 rollout 都记 0）。
- 对照：整任务探索的 Harness VLA 26.9 TSR（occlusion 类 0，20 回合预算内根本 bootstrapping 不出来）；纯 VLM GPT-5.4 仅 8.7 TSR。Baton 把 73% 的已完成阶段转化为完成任务（表内最高）。

## 局限 · 为什么定这一级
"transition-aware"是 L2 里少见的精细设计（大多数记忆系统只存解法、不存接缝；HiMe 甚至刻意删除竞争条目，恰把边界信息删没了），且写回-封禁回路是真 agent 闭环（诊断失败→改契约/封解法→产出改动），符合本仓库收录标准。但它改的始终是"怎么调用既有能力"的记忆与契约，不改动作集 → **L2**。数字全在仿真；真机与跨任务集的转移复用率未测。
