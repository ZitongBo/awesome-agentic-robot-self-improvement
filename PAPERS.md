# PAPERS — Per-Paper Grading Table & Mechanism Cards

Grading criterion (see [`GRADING.md`](./GRADING.md)): the single primary axis for L1–L4 is **whether the self-improvement adds, to the system's executable action/skill set, one action it could not perform before**. Secondary tags (validation strictness; whether base-model weights are touched) do not affect grading. Mechanism over self-description; mixed L2+L3 systems are split; unverifiable works are marked ⚠️.

Verification: "✅ full text" = arXiv full text read; "✅ verified" = verified on arXiv/conference from abstract + listing.

Per-paper reading notes: RUA notes are in [`notes/`](./notes/README.md); self-improvement notes are in [`notes/rsi/`](./notes/rsi/), boundary routes in [`notes/boundary/`](./notes/boundary/), surveys in [`notes/surveys/`](./notes/surveys/).

---

## Grading table

| Work | arXiv / venue | Grade | New executable unit (named / none) | Validation strictness | Weights | Verif. |
|---|---|:---:|---|---|---|:---:|
| Inner Monologue · [note](notes/rsi/inner-monologue.md) | 2207.05608 | **L1** | none | in-episode feedback | no | ✅ full |
| CAPE · [note](notes/rsi/cape.md) | 2211.09935 | **L1** | none | in-episode precondition | no | ✅ full |
| DoReMi · [note](notes/rsi/doremi.md) | 2307.00329 | **L1** | none | in-episode VQA | no | ✅ verified |
| COME-robot · [note](notes/rsi/come-robot.md) | 2404.10220 | **L1** | none | in-episode feedback | no | ✅ verified |
| REFLECT · [note](notes/rsi/reflect.md) | 2306.15724 | **L1** | none | in-episode failure summary | no | ✅ verified |
| Intrinsic Robot Rewarding · [note](notes/rsi/intrinsic-rewarding.md) | 2609.17115 | **L1** | none (reuses VLA reps for scoring; TRL4 demo) | internal scoring | no | ✅ verified |
| AgentChord · [note](notes/rsi/agentchord.md) | 2605.11951 | **L1** | none (pre-built task graph + preset recovery) | low-latency monitor | no | ✅ verified |
| CycleVLA · [note](notes/rsi/cyclevla.md) | 2601.02295 | **L1** | none (subtask backtracking + MBR; inference-time) | inference-time | no | ✅ verified |
| EmbodiedSkills · [note](notes/rsi/embodiedskills.md) | 2609.01281 | **L1~L2** | none (fixed skill interface preflight/verify) | pre/post checks | no | ✅ verified |
| Harness VLA · [note](notes/rsi/harness-vla.md) | 2607.08448 | **L2** | none (primitive library fixed, not expanded) | few-shot / in-episode | no | ✅ full |
| EmbodiSkill · [note](notes/rsi/embodiskill.md) | 2605.10332 | **L2** | none (edits text skills) | in-episode reflection | no | ✅ full |
| ABot-AgentOS / ABot-Claw · [note](notes/rsi/abot-agentos.md) [note](notes/rsi/abot-claw.md) | 2607.10350 / 2604.10096 | **L2** | none (edits memory pipeline; no code execution) | **held-out gated** | no | ✅ full/verified |
| ME-Brain-1.0 · [note](notes/rsi/me-brain.md) | 2609.24271 | **L2** | none (hierarchical memory + skill abstraction) | episode-level | no | ✅ verified |
| SafeMem · [note](notes/rsi/safemem.md) | 2609.08444 | **L2** | none (long-term semantic graph + risk prediction) | risk threshold | no | ✅ verified |
| BATON · [note](notes/rsi/baton.md) | 2608.16889 | **L2** | none (reusable subtask solutions in language memory) | invocation check | no | ✅ verified |
| SimplEvo · [note](notes/rsi/simplevo.md) | 2611.11509 | **L2** | none (self-written text memories only) | frozen at test time | no | ✅ verified |
| SERA · [note](notes/rsi/sera.md) | 2610.29560 | **L2** | none (editable harness over a fixed executor) | rollout-based selection | no | ✅ verified |
| Axiom-0 · [note](notes/rsi/axiom-0.md) | 2610.14155 | **L2** | none (representation + interface refinement) | — | yes | ✅ verified |
| FIND · [note](notes/rsi/find.md) | 2609.32069 | **L2** | none (residual RL on existing tasks) | before/after-view outcome judging | yes | ✅ verified |
| Compounding Physical RSI · [note](notes/rsi/compounding-rsi.md) | 2611.06654 | **L2** | none (failure-segment offline RL + interpolation) | offline RL, behavior regularized | yes | ✅ verified |
| ESI · [note](notes/rsi/esi.md) | 2611.18176 | **L2** (near L3) | none (joint prompt / interface / weight refinement) | — | yes | ✅ full |
| Grounded RSI · [note](notes/rsi/grounded-rsi.md) | 2611.39595 | **L2** (coord/config; self-graded L3–L4 on its six-level scale) | none (rewrites harness rules + evidence-cited facts; toolset fixed) | static gate + paired validation + held-out families | no | ✅ verified |
| R²SI · [note](notes/rsi/r2si.md) | 2612.11024 | **L2** (coordination-code) | none (revises shared instructions / Python tools / execution settings) | dev-task paired comparison | no | ✅ verified |
| NeuRobot · [note](notes/rsi/neurobot.md) | 2612.10197 | **L2** (weight-level) | none (VLM verifier gates self-generated practice data → policy updates) | VLM visual verification | yes | ✅ verified |
| ASPIRE · [note](notes/rsi/aspire.md) | 2607.00272 | **L3** | yes: new code-as-policy skills (e.g., Multi-Angle Approach) | held-out seeds | no | ✅ full |
| SHAPER · [note](notes/rsi/shaper.md) | 2608.11350 | **L3** | yes: train-free evolution of new reusable skills | target-env rollout | no | ✅ full |
| Zetta · [note](notes/rsi/zetta.md) | 2608.16590 | **L3** (with L2) | yes: GraspGen re-grasp / CAP placement / impedance control | **held-out two-stage** | no | ✅ full |
| RoboHarness · [note](notes/rsi/roboharness.md) | 2607.18060 | **L3** (variant) | yes: PDDLLM new predicates / Memory-Bridge handoff actions | online evidence + regression | ⚠️ partial (SIMPACT) | ✅ full |
| GaP · [note](notes/rsi/gap.md) | 2607.05369 | **L3** | yes: new directed computation graph (perception/planning/control nodes) | sim self-improve → real | no | ✅ full |
| RoboFoundry · [note](notes/rsi/robofoundry.md) | 2609.32862 | **L3** (with L2) | yes: `place_held_sim_object` / `pick_and_place_sim_object` new skills | in-place + capability-conditioned held-out | no | ✅ full |
| RATs (Playful Agentic) · [note](notes/rsi/rats.md) | 2606.19419 | **L3** | yes: distills play into a persistent skill library | execution diagnosis | no | ✅ full |
| RoboSkill · [note](notes/rsi/roboskill.md) | 2609.37810 | **L3** | yes: Explore-Execute-Evolve evolves the skill library | execution records | no | ✅ full |
| CaP-X / CaP-Agent0 · [note](notes/rsi/cap-x.md) | 2603.22435 | **L3** (CaP-RL variant updates weights) | yes: CaP-Agent0 synthesizes new skills | execution feedback / RL | ⚠️ partial (CaP-RL) | ✅ full |
| SEES · [note](notes/rsi/sees.md) | 2609.32698 | **L2** (weight-type) | none: atomic skills already in the library; only their reliability improves | task-specific success criteria | yes | ✅ verified |
| HarnessPAI · [note](notes/rsi/harnesspai.md) | 2609.29166 | **L3** | yes: revises executable task program; retains repair knowledge | cross-rollout retention | no | ✅ full |
| AdaHVLA · [note](notes/rsi/adahvla.md) | 2609.29204 | **L2** (coordination-code) | none: patches revise four fixed coordination decisions (context feed / stage advance / recovery / completion); no new callable unit | behavioral assessment | no | ✅ full |
| ETA / OpenETA · [note](notes/rsi/eta.md) | 2608.03924 | **L3** | yes: Planner-Interface-World turns interactions into reusable skills | outcome verification | no | ✅ full |
| RoboClaw · [note](notes/rsi/roboclaw.md) | 2603.11558 | **L2** (weight-type) | none: hand-designed EAP recovery actions + policy refinement | real on-policy | yes | ✅ verified |
| LRLL · [note](notes/rsi/lrll.md) | 2406.18746 | **L3** | yes: distills reusable policies/skills (no gradients) | experience distillation | no | ✅ full |
| Voyager · [note](notes/rsi/voyager.md) | 2305.16291 | **L3** | yes: ever-growing executable code skill library | self-verification | no | ✅ verified |
| Skill-Space Shooting · [note](notes/rsi/skill-space-shooting.md) | 2609.38178 | **L2** (weight-type) | none: skill library is fixed and human-taught; accepted repair segments land in policy weights (DAgger) | shared across tasks | yes | ✅ full |
| AdaRSI · [note](notes/rsi/adarsi.md) | 2610.20474 | **L3** (on-demand weights) | yes: new executable sub-steps (unseen composite 4.6→13.3%) | attribution + paired check | partial | ✅ full |
| Skill-RSI · [note](notes/rsi/skill-rsi.md) | 2610.25114 | **L3** | yes: frozen portable skill (compile product) | exam on layouts drawn after freezing | no | ✅ full |
| HERO · [note](notes/rsi/hero.md) | 2607.26809 | **L3** | yes: new closed-loop visuomotor policies from recurring interactions | autonomously bootstrapped | — | ✅ verified |
| Criticality World Model · [note](notes/rsi/criticality-wm.md) | 2607.28251 | **L2** (weight-type) | none: specialist policies + inference-time risk gate | risk-score curriculum | yes | ✅ verified |
| PyRUA-REAL · [note](notes/rsi/pyrua-real.md) | 2611.06768 | **L3** | yes: agent-free programs + cross-task skill library | real-world trials (seeds differ from baselines) | no | ✅ full |
| ReSkill · [note](notes/rsi/reskill.md) | 2611.10510 | **L3** | yes: revised stages / handoffs / failing skills in a task graph | full-task paired comparison | no | ✅ full |
| TinyAstral · [note](notes/rsi/tinyastral.md) | 2610.41216 | **L3** | yes: evolved harness distilled into a 4B student | paired statistical test per edit | no | ✅ full |
| EmbodiedEvo · [note](notes/rsi/embodiedevo.md) | 2610.18867 | **L3** | yes: reusable code skills + diagnostic lessons | one playground scene per task | no | ✅ full |
| COHERE · [note](notes/rsi/cohere.md) | 2612.27471 | **L3** | yes: validated skills + composite tools, cross-embodiment reuse (44/51 skills, 29/33 tools) | async Reviewer usefulness + safety gate before merge | no | ✅ verified |
| WBC-Agent · [note](notes/rsi/wbc-agent.md) | 2612.32725 | **L3** | yes: body-part skill programs + self-generated exploration curriculum | simulation feedback | no (distills into deployable policies) | ✅ verified |
| ENPIRE · [note](notes/rsi/enpire.md) | 2606.19980 | **L3→L4 nascent** | yes: evolves training infra + algorithm code | physical feedback loop | yes | ✅ full |
| AgenticRobotics · [note](notes/rsi/agentic-robotics.md) | 2608.07555 | **L3→L4 nascent** | yes: evidence-gated train-eval-improve transactions | evidence-gated promotion | — | ✅ full |
| RegenHarness · [note](notes/rsi/regenharness.md) | 2609.27612 | **L2** (config-type) | none: revises harness configuration (context rules / task templates / routing / recovery) over a fixed skill set | evidence-gated | no | ✅ full |
| EmbodiedRSI · [note](notes/rsi/embodiedrsi.md) | 2610.10498 | **L3→L4 nascent** | yes: turns interaction into better code/skills | co-evolution | no | ✅ full |
| RPG · [note](notes/rsi/rpg.md) | 2610.02204 | **L3→L4 nascent** | yes: new symbolic skills + refine + system-prompt revision | cross-task test + merge | no | ✅ full |
| EmbodiRSI · [note](notes/rsi/embodirsi.md) | 2609.38905 | **L2** (weight-type) | none: agent-directed data acquisition lands in policy weights; recursion is in *what experience to gather*, the learning recipe is fixed | 10 vs 200 real trajectories | yes | ✅ full |
| **PhysEvo** · [note](notes/rsi/physevo.md) | 2610.08995 | **L3 + first physical L4 lower bound** | yes: joint-level control / observation tools / reusable skills; **meta-agent improves & reuses its own diagnostic tools** | in-dev Revise→Test→Select + held-out layout | no | ✅ full |
| RPSI-Nav · [note](notes/rsi/rpsi-nav.md) | 2611.23774 | **L4** | yes: navigation program **and** the improvement rules that revise it | improver-vs-improver control (+2.5 SR) | no | ✅ full |
| RoboACE · [note](notes/rsi/roboace.md) | 2611.13034 | **L4 (lower bound)** | yes: the practice-selection procedure itself is revised | evolved then frozen, deployed | no | ✅ full |
| Hyperagents · [note](notes/rsi/hyperagents.md) | 2603.19461 | **L4 (sim/software)** | yes: editable meta-agent evolves the modification mechanism; robotics evidence is simulated reward design | across-run accumulation | — | ✅ verified |
| Darwin Gödel Machine · [note](notes/rsi/darwin-godel-machine.md) | 2505.22954 | **L4 (software, non-embodied)** | yes: self-rewrites code + improves its code-rewriting ability | coding-benchmark empirical | — | ✅ verified |

---

## Notes on the levels

- **L1 (~9 works):** closed-loop correction / inference-time self-correction; resets to zero. Note that Intrinsic Robot Rewarding, AgentChord, CycleVLA, and EmbodiedSkills look sophisticated but do not persist improvement into a new action across episodes → L1.
- **L2 (20 works):** persistent improvement without a new executable action. Split into **content-type** (changes memory / text skills / declarative policy; 9), **weight-type** (an agent decides the change, an optimizer lands it in weights; tagged `weights`; 9 — Axiom-0, FIND, Compounding Physical RSI, ESI, SEES, RoboClaw, Criticality World Model, EmbodiRSI, Skill-Space Shooting), and **coordination-code / config-type** (2 — AdaHVLA revises four fixed coordination decisions of its harness; RegenHarness revises harness configuration over a fixed skill set). SEES / RoboClaw / Criticality-WM (batch 2) and AdaHVLA / Skill-Space Shooting / EmbodiRSI / RegenHarness (batch 3) were re-graded from L3 (or nascent) to L2 in the full-text pass of 2026-12-15: each improves the reliability, coordination, or data supply of existing units without adding a nameable executable unit. Works whose improvement is only an optimizer, with no agent deciding what to change, are out of scope and not listed.
- **L3 (20 works):** adds at least one previously infeasible executable unit (new skill / grasp synthesis / graph / predicate / harness program).
- **L3→L4 nascent (4 works — ENPIRE, AgenticRobotics, EmbodiedRSI, RPG):** self-described as "toward RSI" but with no evidence of recursively improving the improvement mechanism itself.
- **L4:** **PhysEvo** touches the physical lower bound (meta-agent improves/reuses its own diagnostic tools) but keeps a fixed meta-loop skeleton → weakest instance; Hyperagents is closest to full L4 but simulated; the Darwin Gödel Machine is a software-domain instance.

---

## Full-text mechanism cards

### Harness VLA · 2607.08448 → L2
Frozen VLA + six analytic primitives, with the primitive library explicitly not expanded at deployment; Task/Global Memory stores symbolized successful sequences and success rules / failure models. Executable action set constant → L2.

### EmbodiSkill · 2605.10332 → L2
Frozen executor; Skill-Aware Reflection self-classifies trajectories into four types → targeted edits to the **text** procedural skill's body/appendix; no new executable skill → L2.

### ABot-AgentOS · 2607.10350 → L2 (boundary)
A failure-driven loop turns memory failures into **declarative JSON-DSL** evo-assets, promoted via split-wise held-out gating. States it does **not execute generated code**; only changes the content pipeline → L2. Shows "gate" and "who diagnoses" are secondary tags that cannot lift L2 to L3.

### ASPIRE · 2607.00272 → L3
Coordinator-actor; diagnoses from per-primitive traces → synthesizes code repairs → distills **new reusable skills** into a library (e.g., Multi-Angle Approach); LIBERO-90 → LIBERO-Pro Long zero-shot 31% vs 4%.

### Zetta · 2608.16590 → L3 (with L2)
Harness {critic, recovery, tool}, all code. The monitoring-only critic is L2 in nature; it synthesizes **GraspGen re-grasp / CAP placement / impedance control** ("beyond the base VLA's capabilities") → L3. Held-out two-stage protocol; LIBERO-Pro 34.5%→90.8%.

### RoboHarness · 2607.18060 → L3 (variant)
PDDLLM learns **new symbolic predicates**; Memory-Bridge synthesizes **handoff actions** → L3. SIMPACT additionally tunes low-level grasp poses → secondary tag "partial weights."

### RoboFoundry · 2609.32862 → L3 (with L2)
System-as-Policy; the hierarchical skill surface adds atomic skills/compositions (`pick_and_place_sim_object`) → L3; the context surface's SAVE/RETRIEVE/UTILIZE scheduling is L2. Capability-conditioned held-out promotion.

### GaP · 2607.05369 → L3
Generates **new directed computation graphs** (perception/planning/control nodes) from a modular skill library; after self-improvement in sim, runs the graph on real robots.

### PhysEvo · 2610.08995 → L3 + first physical L4 lower bound
A single frozen model plays both task-agent and meta-agent roles (not editable: model weights, robot dynamics, evaluator).
- **L3 evidence:** joint-level control (recovers an obstructive IK-folded posture a TCP interface cannot); active + retrospective observation tools; reusable manipulation skills.
- **L4 crux:** the meta-agent improves and reuses its own diagnostic tools; a trajectory-review tool built in one round supports a later correction ("inherits a way to improve, not only a way to act").
- **Why still the weakest L4 instance:** the Revise→Test→Select meta-loop skeleton is fixed; the meta-agent edits diagnostic *tools*, not the *selection logic*.
- **Results:** frozen single model, no weight updates. RoboDojo 68.14/100, 62% SR; 8 Astra-hard tasks 55% vs 1.25%; AgileX PiPER real robot 90.60/100, 84% SR.
