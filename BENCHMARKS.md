# Benchmarks used across the RUA notes

> Companion to the [RUA notes](./notes/README.md). This document records **which benchmarks each RUA / neighboring-route work evaluates on, the environment (sim / real), the reported metric, and the headline number**, plus a reverse lookup by benchmark.
>
> **Non-comparability warning (read first):** success rates come from different protocols, tool sets, memory budgets, episode counts, and success checkers. Some works report task progress (0–100), others success rate (SR), others completion count. Cross-paper numbers are **not a leaderboard**. Where a work uses a private real-robot task set with no public benchmark, it is marked *private real-robot tasks*.

## 1. Reverse lookup: benchmark → works

**Task-type legend:** 🦾 **操作** = fixed-base single/dual-arm contact manipulation · 🧭 **导航** = navigation to a target, no manipulation · 🚚 **移动操作** = base travels to a target then manipulates (long-horizon household) · 🔀 **混合** = benchmark ships both fixed-base and mobile-base tasks.

| Benchmark | Type | Domain / body | Scale | Works that use it |
|---|---|---|---|---|
| **RoboDojo** | 🦾 操作 | Dual-arm, Isaac Sim; 5 skill axes (memory / precision / long-horizon / open-vocab / generalization) | 42 tasks | HexaShell · Uni-Robot-Agent · Harness² · URAI · Kinex · X-Harness · PyRUA-Coder · LEAP · JustRUA |
| **LIBERO / LIBERO-Pro / Shift / Mem** | 🦾 操作 | Panda, robosuite+MuJoCo; spatial/object/goal/long-horizon + object/position/language/task shifts | 40 tasks; PRO shifts | EVA · LEAP · ORA · PyRUA-Coder · X-Harness · Cairn (LIBERO-Shift / Pro) · RoboLive · EmboEagle (LIBERO-Mem) · VLA cross-embodiment study |
| **RoboTwin 2.0 / C2R** | 🦾 操作 | Dual-arm ALOHA/AgileX, SAPIEN+cuRobo; clean-to-randomized stress | 50 tasks × 5 seeds | ORA · PyRUA-Coder · X-Harness |
| **RoboCasa / RoboCasa365** | 🔀 混合 | Household; fixed-base + mobile-base Panda | 37 fixed + 13 mobile | Obs-Guided Coordination · Kinex · LEAP · Trajectory Diagnosis · X-Harness |
| **RoboLab-120** | 🦾 操作 | 120-task agentic / policy leaderboard | 120 tasks | Astranomy · Embo-Harness · RobotUse · PyRUA-Coder · Praxis-1 |
| **BEHAVIOR-1K / OmniGibson** | 🚚 移动操作 | Virtual-home long-horizon, multiple embodiments | 50 episodes (CARIO); 5 embodiments (ANCHOR) | CARIO · ANCHOR |
| **SimplerEnv** | 🦾 操作 | Bridge / Google robot, SAPIEN | 6 tasks | X-Harness · Praxis-1 |
| **RoboMME** | 🦾 操作 | Memory, SAPIEN (ManiSkill fork), Panda | 16 tasks | X-Harness |
| **ManiSkill3** | 🦾 操作 | Contact primitives, SAPIEN, Panda | 14 tasks (8 core + 6 extended) | X-Harness |
| **VLABench** | 🦾 操作 | MuJoCo, Panda; ID / cross-category / common-sense / semantic / unseen texture | 49 tasks | X-Harness |
| **UniVTAC / OpenViTac** | 🦾 操作 | Simulated tactile manipulation | 16 tasks | ToaSt |
| **R2R-CE** | 🧭 导航 | Vision-language navigation | — | ANCHOR |
| **RMBench** | 🦾 操作 | Memory-loaded manipulation | — | EmboEagle |
| **LIBERO-Mem** | 🦾 操作 | Long-horizon memory subset | — | EmboEagle |
| **LIBERO-Shift** | 🦾 操作 | Moved objects + obstacles, held-out scenes | 1,941 scenes | Cairn |
| **MolmoSpaces** | 🦾 操作 | Competition setup | 320 episodes | Praxis-1 |
| **Noble Machines** | 🦾 操作 | Simulated long-horizon | 2 layouts | Praxis-1 |
| **EBench** | 🦾 操作 | Direct-vs-harness controlled comparison (本体 arXiv 2606.18239) | — | EBench diagnosis |
| **Moving-object real-time grasp** | 🦾 操作 | Real-time benchmark for grasping targets in motion | — | RoboLive |
| **Private real-robot tasks** | — (真机) | No public benchmark; task names given in paper | 3–7 tasks | Reins · Compass · MAESTRO (real/mobile) · URAI (real AgileX) · Harness² (real dual-arm) · Kinex (real dual-arm) · Embo-Harness (real 4 tasks) · RoboLive (real xArm6) · Cairn (real Franka) · Praxis-1 (real FR3) |

## 2. Per-work results

### A. Closed-frontier-model + fixed harness

| Work | arXiv | Benchmark | Env | Sim type | Metric | Headline result |
|---|---|---|---|---|---|---|
| Reins | [2611.16632](https://arxiv.org/abs/2611.16632) | Private dual-arm tasks (5); shell-game ablation | 🤖real | — 仅真机 | Episode SR | GPT-6.1 Sol **88%** on 5 real tasks; without harness every shell-game trial fails, **8×** time |
| CARIO | [2612.10357](https://arxiv.org/abs/2612.10357) | BEHAVIOR-1K (50 episodes); simulated restaurant; real wheeled dual-arm multi-stage delivery | 🧪 + 🤖 | 🚚 移动操作 | Task progress (0–1) | **0.681** vs 0.520 same-model handwritten-flow baseline; real delivery completes all 3 runs |
| ANCHOR | [2612.02981](https://arxiv.org/abs/2612.02981) | R2R-CE (navigation); OmniGibson (5 embodiments, household) | 🧪sim | 🧭 导航 + 🚚 移动操作 | SR / partial-completion q | R2R-CE **48.0 → 63.0**; OmniGibson q **26.6 → 67.3** (beats demo-trained 2025 BEHAVIOR champion) |
| EVA | [2612.09399](https://arxiv.org/abs/2612.09399) | LIBERO (2,000 ep); LIBERO-Plus (2,016); LIBERO-Pro (3,000 paired); real UFACTORY 850, 5 tasks | 🧪 + 🤖 | 🦾 操作 | SR; trial time; VLM calls | LIBERO **89.75%** (Spatial 93.0 / Object 96.2 / Goal 83.8 / Long 86.0); LIBERO-Pro **83.2%** vs Guava 64.4%; real 5.2× faster (58s vs 301s); VLM calls 10.2 → 4.2/episode; multi-waypoint ablation 69 → 82% |
| LEAP | [2611.36564](https://arxiv.org/html/2611.36564v1) | RoboDojo; RoboCasa365; LIBERO-Pro; 3 real tabletop tasks | 🧪 + 🤖 | 🦾 操作 + 🔀 混合 (Casa365) | SR; pre-run judge accuracy | LIBERO-Pro **48.0 → 95.0%**; RoboDojo **73.8%**; RoboCasa365 **90.1%**; real 13/15 rollouts; 30/30 trajectories judged correctly before running |
| Compass | [2611.37941](https://arxiv.org/html/2611.37941v1) | Private real dual-arm: Pack box · Pack earphone · Count fruit · Puzzle (ARX X5) | 🤖real | — 仅真机 | Avg SR | **6.7% → 76.7%** (+70.0pp) over frozen base policies; beats VoxPoser, online agent, waypoint-handoff variants |
| Obs-Guided Coordination | [2612.12633](https://arxiv.org/abs/2612.12633) | RoboCasa, 50 tasks × 30 episodes | 🧪sim | 🦾 操作 | SR; VLA calls; control steps | **85.60%** (no-memory 66.13%; 39-episode split 85.95 / 66.56); VLA calls **−15.5%**, control steps **−11.1%** |
| HexaShell | [2610.23479](https://arxiv.org/html/2610.23479v1) | RoboDojo 42 tasks; real same-loop | 🧪 + 🤖 | 🦾 操作 | SR / progress score | **39.7%** SR, **48.0** progress; push 92.5%, memory 65.0%, tight insertion 8.3%; triangulation +8.7 pts vs Depth Anything V2 |

### B. Open-weight / retrainable RUA

| Work | arXiv | Benchmark | Env | Sim type | Metric | Headline result |
|---|---|---|---|---|---|---|
| Uni-Robot-Agent | [2611.01560](https://arxiv.org/pdf/2611.01560) | RoboDojo; 19 real tasks | 🧪 + 🤖 | 🦾 操作 | RoboDojo score; real competitiveness | RoboDojo **31.39** (vs GPT-6 Astra–RoboProbe 28.97 and several VLA/WAM baselines) |
| ORA | blog · UCSD Hao AI Lab | RoboTwin C2R (250 cases); LIBERO-Pro (800 cases) | 🧪sim | 🦾 操作 | SR | RoboTwin **69.2%** (173/250); LIBERO-Pro **81.4%** (651/800); no VLA, no robot training, no task memory |
| PyRUA-Coder 1.0 | [2612.17172](https://arxiv.org/abs/2612.17172) | LIBERO · RoboDojo · RoboTwin 2.0 · RoboLab-120; real Franka FR3 dual-arm | 🧪 + 🤖 | 🦾 操作 | SR; tokens/round; zero-shot transfer | RoboTwin 2.0 (unseen robot + engine) **57.1%**, 3.8× strongest VLA/WAM; two unseen benchmarks **+6.6 / +12.1pp**; tokens **−18–45×**, ~1s/inference round; zero-shot real-time on real FR3 |

### C. Harness / tool auto-construction and evolution

| Work | arXiv | Benchmark | Env | Sim type | Metric | Headline result |
|---|---|---|---|---|---|---|
| Harness² | [2611.41846](https://arxiv.org/html/2611.41846v1) | RoboDojo 8 fine-grained tasks; zero-shot real dual-arm | 🧪 + 🤖 | 🦾 操作 | SR | **69.0%** (best single-task leaderboard mean 38.5%); 2 insertion tasks beat π0.5 (post-trained on 100 real demos/task); reaches leaderboard level within hours from an empty library |
| URAI | [2609.39018](https://arxiv.org/pdf/2609.39018) | RoboDojo 5 tasks × 4 frozen execution agents; real AgileX dual-arm 7 tasks | 🧪 + 🤖 | 🦾 操作 | Aggregate SR; calls; tokens; time | Aggregate **18.0 → 53.0%**; pre-written program 24% vs two-agent decide-after-call 56%; 1.3–1.5× faster, 1.5–1.7× fewer tokens; real: bottle cap 3/3, tic-tac-toe 3/3, block-in-bowl 3/3, hot-dog 10/10, toss blocks 7/10, pour blocks 10/10, fold clothes 8/10 |
| Kinex | [2612.12448](https://arxiv.org/abs/2612.12448) | RoboDojo; RoboCasa; real dual-arm zero-shot | 🧪 + 🤖 | 🦾 操作 + 🔀 混合 (Casa) | SR; real time; API cost | RoboDojo **77.4 → 79.8%**; RoboCasa **41 → 82%** zero-shot cross-model; real time **−32%**, API cost **−49%** |
| MAESTRO | [2511.00917v3](https://arxiv.org/pdf/2511.00917v3) | Private 8-task tabletop suite (progress 0–100); mobile manipulation suite (n=5/task) | 🧪 + 🤖 | 🦾 操作 + 🚚 移动操作 | Task progress (0–100) | Full toolset + harness **76.9%**; no harness 33.0%; no added tools 32.3%. Per-task MAESTRO: bowl 98.0 · fold towel 68.0 · open cabinet 68.0 · rotate cube 88.0 · cut banana 92.0 · hang mug 69.0 · clean table 93.2 · erase-then-stack 63.0 |

### D. Large-scale diagnosis & benchmarks

| Work | arXiv | Benchmark | Env | Sim type | Metric | Headline result |
|---|---|---|---|---|---|---|
| X-Harness | [2611.34778](https://arxiv.org/abs/2611.34778) | 8 sim benchmarks, 267 tasks, 470k rollouts: RoboMME 16 · LIBERO/Pro 40 · ManiSkill3 14 · RoboTwin 2.0 50 · RoboCasa365 50 · RoboDojo 42 · SimplerEnv 6 · VLABench 49; 6 VLMs, 15 VLA/WAM checkpoints | 🧪sim | 🦾 操作 + 🔀 混合 (Casa365) | Score / SR | Reference recipe X-Harness, no weight updates, **up to +42.8 pts** across memory, reasoning, domain shift |
| JustRUA | [2611.16009](https://arxiv.org/abs/2611.16009) | RoboDojo | 🧪sim | 🦾 操作 | SR | **29.7 → 50.3**; clean harness (full episode history + per-action early stop) biggest gain; scene geometry helps most; experience reuse is "not a free lunch" |
| EBench diagnosis | [2610.35832](https://arxiv.org/abs/2610.35832) | EBench (本体 2606.18239), same observation protocol | 🧪sim | 🦾 操作 | SR; token cost | Direct control leads short-horizon, smallest variance, trails long-horizon / desktop / high-precision contact; harness-with-policy matches strongest policy at much lower token |
| Astranomy | project page · NVIDIA SRL | RoboLab-120 | 🧪sim | 🦾 操作 | SR; s/inference call | Best **74.8%** (Agentic Policy); average **18.56 s/inference call** |
| Embo-Harness | [2611.31201](https://arxiv.org/html/2611.31201v1) | RoboLab-120; 4 real tasks, 20 zero-shot trials | 🧪 + 🤖 | 🦾 操作 | SR | RoboLab-120 **83.3%** (+26.2 pts vs strongest reported baseline); real **15/20** |
| ToaSt | [2612.10533](https://arxiv.org/abs/2612.10533) | UniVTAC / OpenViTac, 16 simulated tactile tasks | 🧪sim | 🦾 操作（触觉） | CaP SR; per-episode cost | Astra **73.6 → 85.3%**; Claude Fable 5.2 **78.9 → 96.7%**; cost **−15% / −31%** |
| Trajectory Diagnosis | [2612.05648](https://arxiv.org/html/2612.05648v1) | RoboCasa365, 193 collected failure trajectories, 44 tasks | 🧪sim | 🔀 混合 (Casa365) | MAIN / LOCAL coverage; unsupported claims | MAIN **94.52%**, LOCAL **88.05%**; unsupported definite claims 8 → 3 trajectories |

### E. Neighboring routes (boundary reference)

| Work | arXiv | Benchmark | Env | Sim type | Metric | Headline result |
|---|---|---|---|---|---|---|
| RoboLive | [2612.15093](https://arxiv.org/abs/2612.15093) | LIBERO-PRO (simulator not paused); real-time moving-object grasp benchmark; real xArm6 | 🧪 + 🤖 | 🦾 操作 | SR; speed | LIBERO-PRO **6× faster** than strongest RUA baseline, top SR at every time budget; wins moving-object grasp where all baselines fail; real xArm6 zero-shot; latent probe 17× faster than decoded boxes |
| EmboEagle | [2611.31173](https://arxiv.org/abs/2611.31173) | RMBench; LIBERO-Mem; real-world vs VoLoAgent | 🧪 + 🤖 | 🦾 操作 | Avg SR; VLM calls | RMBench **91.3%** (+8.0pp); LIBERO-Mem **90.6%** (+9.8pp); adaptive gate cuts VLM calls **−74.2%** (91.3% vs 93.7% SR); real success over VoLoAgent with identical executor weights |
| Cairn | [2611.34914](https://arxiv.org/html/2611.34914v1) | LIBERO-Shift (1,941 held-out scenes); LIBERO-PRO; real Franka | 🧪 + 🤖 | 🦾 操作 | SR | LIBERO-Shift π0.5 **24.5 → 95.1%** (beats fine-tuning π0.5 on same layouts, no LIBERO-standard degradation); LIBERO-PRO **54.4 → 81.1%**; real obstacle avoidance at reach limit |
| RobotUse | [2610.04929](https://arxiv.org/html/2610.04929) | RoboLab, 120 episodes | 🧪sim | 🦾 操作 | SR | **54/120 (45.0%)**; +6.67pp vs CaP-X, +25.00 vs Open Robot Skill; above mini-SWE 20.83%, π0.5 30.75%, Cosmos 3 42.25% |
| VLA cross-embodiment | [2611.41730](https://arxiv.org/abs/2611.41730) | LIBERO sim; 5 public VLA checkpoints, 12 policy-gripper pairs | 🧪sim | 🦾 操作 | SR per 120 episodes | 15° yaw probe calibration: **18–74 → 87–114** successes /120; wrist-image features rank visual risk but miss gripper-physics failures; two undocumented OpenVLA settings alone swing SR by 20 pts |
| Praxis-1 | [2612.04352](https://arxiv.org/pdf/2612.04352) | RoboLab-120; MolmoSpaces (320 ep); real FR3 (100 ep); SimplerEnv; Noble Machines | 🧪 + 🤖 | 🦾 操作 | SR | RoboLab-120 **555/1200 (46.25%)** (top open WAM); MolmoSpaces 147/320 (45.9%); real FR3 88/100; SimplerEnv 80.0; Noble 15/15, 8/10 |

## 3. Coverage observations

- **Most-used sim benchmarks:** RoboDojo (9 works) and the LIBERO family (10+) are the RUA main stage; RoboTwin 2.0, RoboCasa/365, RoboLab-120 are the next tier.
- **Real-robot evidence is thin and task-private:** most real evaluations run 3–7 in-house tasks without a public suite; cross-paper real-robot comparison is not supported.
- **Metrics are not aligned:** SR, 0–100 progress, completion counts, s/episode, VLM calls, tokens, API cost are mixed; always read the column before comparing two rows.
- **Tactile and navigation are niche:** ToaSt is the only tactile-benchmark work; ANCHOR the only navigation (R2R-CE).
- **Task-type skew: manipulation dominates.** Of the sim evaluations, almost all are fixed-base 🦾 manipulation; 🚚 mobile manipulation appears only in CARIO (BEHAVIOR-1K), ANCHOR (OmniGibson), MAESTRO (mobile suite), and the 13 mobile-base tasks inside RoboCasa365; 🧭 pure navigation appears only in ANCHOR's R2R-CE segment. No RUA work evaluates locomotion-only or whole-body navigation benchmarks.
- **Diagnostic works reuse the same suites:** X-Harness, JustRUA, EBench, Embo-Harness, RobotUse concentrate on RoboDojo / RoboLab-120 / LIBERO, which is why harness-ablation conclusions and agent-SR numbers partially share test beds.
- **Checkers may overstate completion:** ORA notes the official success checker can overstate task completion; treat headline SR as an upper bound until reproduced.
