# RUA Index & Reading Notes

> Scope: a frontier MLLM/VLM acts as an agent that drives a physical robot through policy code (CaP), tool calls, or a hybrid harness. End-to-end VLA/WAM policies and pure software agents are out of scope; they appear only as baselines or neighboring routes.

## How these notes relate to the L1–L4 grading

This is the **RUA reference track** of the main list. Most RUA systems are fixed-harness / frozen-weight with no post-deployment self-improvement loop, so they do **not** enter the L1–L4 table in the README above. Each note records a `Relation to self-improvement` line:

- **L1** — in-episode feedback/recovery only, resets to zero.
- **L2** — retained text/tool/memory, but the executable action set does not grow.
- **L3** — retains a previously infeasible executable unit (new skill/primitive/localizer).
- **L4** — improves the diagnosis/validation/promotion mechanism itself.
- **offline** — trained offline; no online loop (baseline archive only).
- **diagnostic** — survey/ablation study, no self-improvement claim.

⚠️ = grade or fact pending full-text re-check.

## A. Closed-frontier-model + fixed harness

| Work | arXiv | Backbone / interface | Environment | Benchmark & headline result | Note |
|---|---|---|---|---|---|
| Reins | [2611.16632](https://arxiv.org/abs/2611.16632) | GPT-6.1 Sol / Astra / Opus 5.5 · atomic actions + conditional chains | 🤖real dual-arm | 5 real tasks 88% SR; no-harness shell game all fail, 8× time | [reins.md](./reins.md) |
| CARIO | [2612.10357](https://arxiv.org/abs/2612.10357) | general coding agent · Python/tool | 🧪 BEHAVIOR + 🤖 mobile dual-arm | 50 BEHAVIOR episodes 0.681 progress (handwritten-flow 0.520) | [cario.md](./cario.md) |
| ANCHOR | [2612.02981](https://arxiv.org/abs/2612.02981) | swappable stateless VLM planner · typed primitives | 🧪 R2R-CE, OmniGibson | R2R-CE 48.0→63.0; OmniGibson q 26.6→67.3 | [anchor.md](./anchor.md) |
| EVA | [2612.09399](https://arxiv.org/abs/2612.09399) | frozen VLM + local IK controller · sparse multi-pose plan | 🧪 LIBERO/Plus/Pro + 🤖 UFACTORY 850 | LIBERO-PRO 83.2% vs Guava 64.4%; real 5.2× faster | [eva.md](./eva.md) |
| LEAP | [2611.36564](https://arxiv.org/html/2611.36564v1) | LM writes Lean 4 action family · pre-execution verifier | 🧪 RoboDojo/RoboCasa365/LIBERO-Pro + 🤖 | LIBERO-Pro 48.0→95.0%; RoboDojo 73.8%; RoboCasa365 90.1% | [leap.md](./leap.md) |
| Compass | [2611.37941](https://arxiv.org/html/2611.37941v1) | GPT-6-Astra + compiled task field · frozen VLA chunks | 🤖real dual-arm ARX X5 | 4 real tasks 6.7%→76.7% avg SR | [compass.md](./compass.md) |
| Observation-Guided Coordination | [2612.12633](https://arxiv.org/abs/2612.12633) | coding planner + VLA tool with internal Monitor | 🧪 RoboCasa | 50 tasks×30 85.60% (no-memory 66.13%); VLA calls −15.5% | [obs-handoff.md](./obs-handoff.md) |
| HexaShell | [2610.23479](https://arxiv.org/html/2610.23479v1) | Codex + GPT-6-Astra · one Python cell per round | 🧪 RoboDojo + 🤖 | RoboDojo 39.7% SR / 48.0 progress; triangulation +8.7 vs depth net | [hexashell.md](./hexashell.md) |

## B. Open-weight / retrainable RUA

| Work | arXiv | Backbone / interface | Environment | Benchmark & headline result | Note |
|---|---|---|---|---|---|
| Uni-Robot-Agent | [2611.01560](https://arxiv.org/pdf/2611.01560) | Qwen3.8-FlashNext · shared tool API; CaP/Hybrid/Clean | 🧪 RoboDojo + 🤖 19 tasks | RoboDojo 31.39 (vs Astra–RoboProbe 28.97) | [uni-robot-agent.md](./uni-robot-agent.md) |
| ORA | blog (UCSD Hao AI Lab) | DeepSeek-V4.1-Flash · ReAct, no VLA | 🧪 RoboTwin C2R, LIBERO-Pro | RoboTwin 69.2%; LIBERO-Pro 81.4% | [ora.md](./ora.md) |
| PyRUA-Coder 1.0 | [2612.17172](https://arxiv.org/abs/2612.17172) | 27B code-action agent · RCD + RL, sim-trained | 🧪 4 sim + 🤖 Franka FR3 dual-arm | tokens −18–45×; ~1s/round; RoboTwin 2.0 57.1%, 3.8× strongest VLA/WAM | [pyrua-coder.md](./pyrua-coder.md) |

## C. Harness / tool auto-construction and evolution

| Work | arXiv | Backbone / interface | Environment | Benchmark & headline result | Note |
|---|---|---|---|---|---|
| Harness² | [2611.41846](https://arxiv.org/html/2611.41846v1) | coding agent auto-builds harness: skills/localizers/scripts | 🧪 RoboDojo + 🤖 real dual-arm | 8 fine tasks 69.0% (best single-task mean 38.5%); 2 insertion tasks > π0.5 | [harness2.md](./harness2.md) |
| URAI | [2609.39018](https://arxiv.org/pdf/2609.39018) | programming + execution agents · persistent tool library | 🧪 RoboDojo + 🤖 AgileX 7 tasks | aggregate SR 18.0→53.0%; 1.3–1.5× faster, 1.5–1.7× fewer tokens | [urai.md](./urai.md) |
| Kinex | [2612.12448](https://arxiv.org/abs/2612.12448) | 3-layer harness · CaP/CaS distillation | 🧪 RoboDojo/RoboCasa + 🤖 real dual-arm | RoboDojo 77.4→79.8%; RoboCasa 41→82% zero-shot cross-model; real time −32%, cost −49% | [kinex.md](./kinex.md) |
| MAESTRO | [2511.00917v3](https://arxiv.org/pdf/2511.00917v3) | VLM coding agent + tool library · plan–act–replan | 🧪 + 🤖 tabletop & mobile | 76.9% progress (no harness 33.0%, no tools 32.3%); matches/beats SOTA VLA zero-shot | [maestro.md](./maestro.md) |

## D. Large-scale diagnosis & benchmarks

| Work | arXiv | Focus | Benchmark & headline result | Note |
|---|---|---|---|---|
| X-Harness | [2611.34778](https://arxiv.org/abs/2611.34778) | 470k rollouts, 8 sim, 6 VLM, 15 VLA/WAM; harness×policy fit recipe | reference harness +42.8 pts across memory/reasoning/domain shift | [x-harness.md](./x-harness.md) |
| JustRUA | [2611.16009](https://arxiv.org/abs/2611.16009) | decompose harness / action interface / experience reuse / scene geometry | RoboDojo 29.7→50.3; clean harness + early-stop biggest gain | [justrua.md](./justrua.md) |
| EBench diagnosis | [2610.35832](https://arxiv.org/abs/2610.35832) | direct control vs harness-with-policy, same observation protocol | harness-with-policy matches strongest policy at much lower token; direct leads short-horizon | [ebench.md](./ebench.md) |
| Astranomy | project page (NVIDIA SRL) | Direct / Agentic / Orchestrated policy roles | RoboLab-120 best 74.8% (Agentic); 18.56 s/inference call | [astranomy.md](./astranomy.md) |
| Embo-Harness | [2611.31201](https://arxiv.org/html/2611.31201v1) | survey/taxonomy: prompting · planning · execution · tool use | RoboLab-120 83.3% (+26.2pp); real 15/20 zero-shot | [embo-harness.md](./embo-harness.md) |
| ToaSt | [2612.10533](https://arxiv.org/abs/2612.10533) | tactile → compact text/code-judgable state; direct + CaP | CaP SR 73.6→85.3 (Astra), 78.9→96.7 (Fable 5.2); cost −15%/−31% | [toast.md](./toast.md) |
| Trajectory Diagnosis | [2612.05648](https://arxiv.org/html/2612.05648v1) | 4-stage evidence-grounded diagnosis (L1–L4) for harness RSI | 193 failures/44 tasks: MAIN 94.52%, LOCAL 88.05%; unsupported claims 8→3 | [trajectory-diagnosis.md](./trajectory-diagnosis.md) |

## E. Neighboring routes (not canonical RUA — boundary reference)

| Work | arXiv | Route | Headline | Boundary note |
|---|---|---|---|---|
| RoboLive | [2612.15093](https://arxiv.org/abs/2612.15093) | Latent2Target: read continuous action target from VLM attention; multi-rate harness | LIBERO-PRO 6× faster; RoboLab 8 conjunctive zero-shot; real xArm6 24/25 | latent action routing, not tool/CaP agent |
| EmboEagle | [2611.31173](https://arxiv.org/html/2611.31173v1) | subtask-conditioned WAM + latent adaptive routing gate + memory-guided recovery | Astra 67→92%, time −60.5%; Qwen3.6-27B 10→18%, −61.1% | fine-tuned WAM backbone; gate decides VLM intervention |
| Cairn | [2611.34914](https://arxiv.org/html/2611.34914v1) | object-centric 3D trajectory prior steers frozen VLA, mutual refinement | LIBERO-Shift π0.5 24.5→95.1%; LIBERO-PRO 54.4→81.1%; real Franka obstacle avoidance | prior + frozen VLA, no agent loop |
| RobotUse | [2610.04929](https://arxiv.org/html/2610.04929) | intent-based harness: main agent language intent, subagent visual grounding, fixed backend; playbook accumulates guidance | RoboLab 54/120 (45.0%); +6.67 vs CaP-X; successive playbook refinements improve performance | closest to L2: playbook text retained, backend fixed ⚠️ |
| VLA cross-embodiment failure modes | [2611.41730](https://arxiv.org/html/2611.41730v1) | public VLA checkpoints across embodiments: base/gain/camera-sensitive failures + training-free fixes | failure-mode analysis | VLA portability study, not an agent system |
| Praxis-1 | [2612.04352](https://arxiv.org/pdf/2612.04352) | WAM base model (video pretraining → control) | RoboLab-120 555/1200 (46.25%), top open WAM; real FR3 88/100 | policy model; harness calls it, it is not the agent |

## Benchmark ecosystem used across RUA notes

- **RoboDojo** — primary RUA leaderboard, dual-arm 42 tasks, five dimensions.
- **RoboTwin 2.0 / C2R** — clean-to-randomized manipulation, cross-embodiment stress.
- **LIBERO / LIBERO-Pro** — spatial/object/goal/long-horizon + position/task/semantic/task perturbations.
- **RoboCasa / RoboCasa365** — long-horizon household, many tasks × episodes.
- **RoboLab-120** — 120 tasks, agentic and policy leaderboard.
- **BEHAVIOR-1K / OmniGibson** — virtual-home long-horizon, multiple embodiments.
- **EBench** — direct-vs-harness controlled comparison (本体 arXiv 2606.18239).
- **UniVTAC / OpenViTac** — simulated tactile manipulation.
- **R2R-CE** — vision-language navigation.

> Non-comparability warning: success rates come from different protocols, tool sets, memory budgets, and success checkers; cross-paper numbers are not a leaderboard.
