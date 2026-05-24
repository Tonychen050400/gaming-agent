# Project Plan — Strategos

Companion to [init.md](init.md). This file is the working roadmap; update as phases complete or scope changes.

## Status
- **Current phase:** Phase 0 (not started)
- **Last updated:** 2026-05-24
- **Genre coverage target:** 4X (Unciv) · RTS (MicroRTS) · Turn-based tactics (Into the Breach) · Card (Slay the Spire 2 / fallback STS1)

---

## Phase 0 — Four-genre simulator scout (target: 2–3 weeks)
**Goal:** Pick *two* games to ship in the MVP and document the other two as Phase 3 targets. The MVP must cross at least two genres — that's what makes the player-archetype claim credible. A single-genre MVP is a single-game agent paper, which is exactly what this reframe avoids.

### Tasks
- [ ] **Per-game scout (2 days each, parallelizable).** For each of {Unciv, MicroRTS, Into the Breach, Slay the Spire 2}, produce a one-page note in `sim/<game>/scout.md` covering:
  - Existing simulator / API / mod-loader status.
  - Faithfulness to the real game.
  - Steps-per-second (need ≥100 for search; ≥10 for slow search).
  - Headless / parallel runs.
  - License cleanliness.
  - Estimated integration effort in days.
- [ ] **`sim/decision.md`.** One table comparing all four. Pick the two-game MVP. Defer the other two to Phase 3 with a one-paragraph reason each.
- [ ] **Common interfaces.** Across the two MVP games, define one shared `State`, `LegalAction`, and `Reward` interface in `sim/common/`. This is the contract the single LLM+search agent will rely on.
- [ ] **Per-game ground-truth puzzle seeds.** ~15 hand-built puzzles per MVP game, each tagged with the skill axis it exercises (arithmetic / opponent-modeling / long-horizon / resource-management / rule-comprehension). These double as the Phase 3 eval set.
- [ ] **State serializer + action enumerator** for each MVP game.

### Decision gate
If after the per-game scouts, *fewer than two* games have a tractable sim path (existing or ≤2 weeks of integration work), **pause and reconsider scope**. Fallback orderings:
1. Drop RTS (highest engineering cost) and ship 4X + TBT + Card.
2. Drop 4X and ship MicroRTS + ITB + STS1.
3. Worst case: ship ITB + STS1 only — both have proven research-grade paths.

### Per-game scout notes (fill in during scout)

**Unciv (4X).** Open-source Civ-like, Java/Kotlin. CivAgent (NetEase Fuxi) already runs an LLM agent against Unciv — check whether their integration is reusable. Risk: their integration may be tied to a Chinese cloud LLM provider.

**MicroRTS (RTS).** Research-grade Python-bindable RTS. Used in academic AI competitions. The standard pick for RTS research. Risk: simpler than commercial RTS — may not capture the "RTS strategic player" experience reviewers expect. Mitigation: cite MicroRTS-competition lineage; argue strategic abstraction over realtime engineering.

**Into the Breach (TBT).** No published sim. Options: (a) Lua ITB Mod Loader for IPC, (b) clean-room Python reimplementation of the Rift Walkers + Vek subset, (c) memory-read via Cheat Engine (last resort). **Recommended path: (b)** — small subset, fully controllable, easy to extend with ground-truth puzzles. Effort estimate: 2 weeks.

**Slay the Spire 2 (Card).** STS2 launched Mar 2026, early access. STS1 has CommunicationMod, a proven research integration. Scout outcome should answer: is STS2 modding API mature enough to expose game state programmatically? If no → ship STS1 instead, with STS2 as Phase 4 extension.

### Deliverable
Two MVP sim packages where `python -m sim.<game>.demo` plays a random agent through a full game in under 60 seconds. `sim/decision.md` justifying the picks.

---

## Phase 1 — Baselines + skill-axis definition (target: 2–3 weeks)
**Goal:** Floor and ceiling numbers on both MVP games, with the skill-axis taxonomy operationalized.

### Tasks
- [ ] **Operationalize skill axes.** For each axis (arithmetic / opponent-modeling / long-horizon / resource-management / rule-comprehension), write a precise definition + 2–3 example puzzles from each MVP game that exemplify it. This taxonomy is itself a contribution.
- [ ] **Per-game baselines (run on both MVP games):**
  - Random legal action (sanity).
  - Greedy one-ply (`damage_dealt + damage_prevented − damage_taken` or genre-equivalent).
  - Pure MCTS (UCT, budget per move: 5s / 30s / 120s).
  - Exhaustive 1-ply optimal on the puzzle set (ceiling).
- [ ] **Cross-game baseline comparison.** Same scoring scheme, side-by-side. The first observable proof that the architecture generalizes is "MCTS works on both with the same hyperparameter family."

### Metrics logged from this phase forward
- **Per-skill accuracy** on puzzle set (the central metric for the paper).
- **Win rate** per full game (genre-appropriate definition).
- **Game-specific scoring** (e.g., building damage in ITB, score in STS, victory points in Unciv).
- **Wall-clock per move** and **sim steps per move**.
- **Cross-game variance** — for each baseline, std of per-skill accuracy across games.

### Deliverable
Results table: rows = baselines × games, columns = (per-skill accuracy, full-game metric, cost). This table seeds every later comparison.

---

## Phase 2 — One agent, two games (target: 4–6 weeks)
**The core research phase.** Zero-shot LLM first to read the raw ability; then the hybrid; *then* check that the same scaffold transfers from game A to game B without per-game prompt surgery.

### 2a. Zero-shot LLM (1–2 weeks)
- [ ] **Shared prompt scaffold.** One template, parameterized by `{rules_summary, state_serialization, legal_actions, request}`. The same template runs on both MVP games. If we end up needing radically different prompts per game, that's a finding (not a failure) — log it.
- [ ] **Models:** Claude Opus 4.7, Claude Sonnet 4.6, one OSS comparator. Lock the set before running ablations.
- [ ] **Eval on the puzzle set first.** Cheaper, surfaces per-skill failures before paying for full-game runs.
- [ ] **Failure-mode tagging.** Every wrong move on a puzzle gets tagged with the skill axis it failed on. The histogram across both games is the first cross-genre signal.

### 2b. LLM-prior + bounded-search hybrid (2–4 weeks)
- [ ] **Architecture: (A) LLM proposes top-k, search verifies.** k=5–10 candidate plans; bounded-depth rollout per candidate; argmax.
- [ ] **Caching.** Identical (state, prompt) → cached LLM response. Aggressive — otherwise the four-game scale-up blows the budget.
- [ ] **Ablations.** k ∈ {1, 3, 5, 10}; depth ∈ {0, 1, 2}; with/without legal-action overlay; with/without few-shot examples.
- [ ] **Transfer check.** Tune the scaffold on game A. Run unchanged on game B. Report per-skill delta. This is the central transfer experiment.

### Decision gate (end of Phase 2)
Two conditions, evaluated independently:
1. Hybrid beats both pure-LLM and pure-MCTS on the puzzle set by ≥10 pp per-skill accuracy. *On both MVP games.*
2. Scaffold tuned on game A retains ≥80% of its lift when applied unchanged to game B.

**If 1 fails:** switch to architecture (B), or pivot to a "negative result" failure-mode paper.
**If 2 fails:** that's actually a publishable finding — *strategic reasoning skills don't transfer across genres in current LLMs* — but the framing of the paper changes from "we built a generalist agent" to "we measured the limits of cross-genre transfer". Pick a lane.

### Deliverable
Working hybrid agent + extended results table covering all baselines, ablations, and the transfer experiment.

---

## Phase 3 — Genre expansion + full evaluation (target: 3–4 weeks)
**Goal:** Promote one of the deferred genres into the eval, and gather paper-grade numbers.

### Tasks
- [ ] **Integrate game #3** (the most tractable of the two deferred from Phase 0). Run the same agent unchanged. The fact that the agent runs on a *new genre with no retuning* is the headline transfer result.
- [ ] **Expand puzzle set.** 15 → ~30 per game, stratified by skill axis. Total ~90 puzzles.
- [ ] **Full game runs.** ≥30 seeds per (agent, game). Mean ± stderr.
- [ ] **Per-skill cross-genre table.** Rows = skill axes, columns = games. Each cell = accuracy. This is the centerpiece figure.
- [ ] **Human baseline.** Recruit 3–5 players *per game* via Reddit / Discord / lab. Anchor "good performance" per game.
- [ ] **Cost ledger.** Dollar cost per agent per full game per genre.
- [ ] **(Stretch) Integrate game #4.** Only if Phase 3 budget allows.

### Deliverable
Final results, plots, error bars. Cross-genre skill table. Cost ledger. Human-baseline numbers.

---

## Phase 4 — Writeup (target: 2–3 weeks)
- [ ] **Target venue decision** before drafting (shapes framing). Realistic options: ICLR 2027, COLM 2026, ACL 2027 (agents track), NeurIPS 2026 workshop on LLM agents.
- [ ] Outline → draft → figures → revision.
- [ ] **Open-source release:** simulators, agents, puzzle set, prompts, raw trajectories. Without this the contribution is invisible.

---

## Risks and mitigations
| Risk | Likelihood | Mitigation |
|---|---|---|
| Fewer than two sims tractable in Phase 0 | Medium | Fallback orderings in the Phase 0 decision gate. Worst case: ITB + STS1, both proven. |
| DSGBench publishes an update covering per-skill axes | Medium | Re-check arXiv monthly. Our differentiator becomes the transfer experiment, not coverage. |
| Vox Deorum extends to other genres before we ship | Low-Medium | They explicitly framed themselves as Civ-specific; unlikely. If they do, lean harder on the skill-axis decomposition (which they don't do). |
| Scaffold transfer fails (Phase 2 decision gate) | Medium | Reframe as "limits of cross-genre transfer in LLMs" — still publishable, different framing. |
| LLM API costs balloon with four games | High | Aggressive caching from day 1. $200/month exploration cap; revisit before Phase 3. Expensive ablations go to the smaller model. |
| Reviewers say "this is just DSGBench + skill tags" | Medium | The transfer experiment is the answer. We are measuring whether tuning carries; DSGBench is not. |
| Advisor finds project off-thesis | Medium | World-model hook: search component as a learned world model per game; cross-game world-model transfer ties cleanly to Yilun's line. |

## Open decisions (resolve as we go)
- [ ] Which two MVP games (Phase 0 gate).
- [ ] STS2 vs. STS1 (Phase 0 gate).
- [ ] Skill-axis definitions (Phase 1).
- [ ] LLM models in scope (lock by end of Phase 2a).
- [ ] Hybrid architecture (A) vs. (B) (Phase 2 gate).
- [ ] Whether to add a learned world model (depends on advisor alignment).
- [ ] Target venue + deadline (lock at start of Phase 4).
