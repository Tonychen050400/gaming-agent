# Project Plan — ITB Tactical Reasoning Agent

Companion to [init.md](init.md). This file is the working roadmap; it should be updated as phases complete or scope changes.

## Status
- **Current phase:** Phase 0 (not started)
- **Last updated:** 2026-05-24

---

## Phase 0 — Simulator & infrastructure (target: 2–3 weeks)
**Goal:** Have a programmatic ITB environment where an agent can read state, propose actions, step the simulator, and get a reward signal. Without this nothing else can happen.

### Tasks
- [ ] **Scout existing options** (timebox: 2 days). In order of preference:
  1. Search for any public Python/JS ITB simulator (GitHub, itch.io, modding forums).
  2. Investigate the ITB Mod Loader (Lua) — can it expose state over IPC?
  3. Memory-reading approach (à la EldenRL via Cheat Engine). Last resort — fragile, OS-locked.
  4. Clean-room Python reimplementation. Most work, most control.
- [ ] **Pick a path.** Decision criteria: faithfulness to game, speed (need ≥100 steps/sec for search), ease of headless / parallel runs, license cleanliness.
- [ ] **Implement or wrap.** Minimum viable scope: 8×8 grid, Rift Walkers squad (Combat / Cannon / Artillery mech), Vek faction (3–4 enemy types), 3 mission types (Protect Buildings, Time Attack, Hold the Line). Skip pilots, weapons-shop, time-pod upgrades for now.
- [ ] **Write ground-truth tests.** ~30 hand-built puzzles with known optimal solutions (zero-damage clears). These double as a regression suite and as the Phase 3 eval set seed.
- [ ] **State serializer.** Two formats: structured dict (for code) and rendered text grid (for LLMs).
- [ ] **Action enumerator.** Given a state, list all legal (mech, target_tile, action) tuples.

### Decision gate
If after the 2-day scout no faithful sim exists AND a Python reimplementation looks like more than 3 weeks of work, pause and reconsider game choice (fallback: Slay the Spire via CommunicationMod, which has a proven API).

### Deliverable
A `sim/` package where `python -m sim.demo` plays a random agent through a full mission in under 30 seconds.

---

## Phase 1 — Baselines (target: 2 weeks)
**Goal:** Establish floor and ceiling numbers before introducing LLMs.

### Tasks
- [ ] **Random legal-action agent.** Sanity check that the sim runs end-to-end. Expected: catastrophic loss rate.
- [ ] **Greedy one-ply agent.** Score each action by `(damage_dealt + damage_prevented) − damage_taken`; pick the joint action that maximizes the sum. This is the *real* baseline — many ITB players intuitively play close to this.
- [ ] **Pure MCTS agent.** UCT over (turn-1-action, turn-2-action) pairs with simulated rollouts. Budget per move: 5s, 30s, 120s — report all three.
- [ ] **(Stretch) Exhaustive 1-ply optimal.** On the puzzle set, enumerate every legal joint action and pick the dominator. This is the ceiling for single-turn play.

### Metrics to log from this phase forward
- **Win rate** per mission type (4-mission islands).
- **Damage taken to buildings** per mission (the actual ITB scoring metric).
- **Action match rate vs. optimal** on the puzzle set.
- **Wall-clock per move** and **sim steps per move** (so we can compare against LLM later).

### Deliverable
A results table: rows = baselines, columns = (puzzle accuracy, mission win rate, island win rate, mean building damage). This table is the comparison baseline for every subsequent agent.

---

## Phase 2 — LLM agents and the hybrid (target: 4–6 weeks)
The core research phase. Order matters: zero-shot first to get a read on raw LLM ability, then hybrid.

### 2a. Zero-shot LLM (1–2 weeks)
- [ ] **Prompt scaffolding.** Pass the text-rendered grid + intent overlay + legal-action list. Ask for a (mech, action) plan for the current turn with a brief justification.
- [ ] **Models:** Claude Opus 4.7, Claude Sonnet 4.6, one open-source comparator (Qwen3-72B or DeepSeek-V3.1). Don't add more models until the eval protocol is locked.
- [ ] **Eval on the puzzle set first.** Cheaper, faster, exposes failure modes per-turn rather than per-mission.
- [ ] **Failure-mode taxonomy.** Categorize wrong moves: (a) arithmetic error (misread damage/HP), (b) missed forced-move opportunity, (c) ignored enemy intent, (d) hallucinated mechanic. This taxonomy *is* a contribution — it tells us where to put the search.

### 2b. LLM-prior + search hybrid (2–4 weeks)
- [ ] **Architecture pick.** Two options:
  - **(A) LLM proposes top-k, search verifies.** LLM emits k=5–10 candidate joint actions; search rolls each out to depth 2 and picks best.
  - **(B) LLM as value function.** Search expands normally; LLM scores leaf states. Higher API cost.
  - Start with (A); it's cheaper and easier to debug.
- [ ] **Caching.** Identical (state, prompt) → cached LLM response. Without this, costs explode.
- [ ] **Ablations.** k ∈ {1, 3, 5, 10}, search depth ∈ {0, 1, 2}, with/without intent overlay in prompt, with/without few-shot examples.

### Decision gate (end of Phase 2)
If hybrid does **not** beat both pure-LLM and pure-MCTS on the puzzle set by a meaningful margin (target: ≥10 pp puzzle accuracy improvement), stop and rethink. Possible pivots: switch architecture to (B), add a learned value head, or reframe as a "negative result" paper documenting *why* LLM priors don't help in tactical games.

### Deliverable
Working hybrid agent + extended results table covering all baselines and ablations.

---

## Phase 3 — Full evaluation (target: 2–3 weeks)
**Goal:** Go from "works on puzzles" to "works on full runs" and gather the numbers that will appear in the paper.

### Tasks
- [ ] **Expand puzzle set.** 30 → 100 hand-built puzzles with optimal solutions. Stratify by mechanic (push, smoke, water, fire) and turn count (1–3).
- [ ] **Full mission runs.** ≥50 seeds per (agent, mission-type). Report mean ± stderr.
- [ ] **Full island runs.** 4-mission sequences. This is the closest analog to "winning the game".
- [ ] **(Stretch) Two-island runs.** Tests *cross-mission resource management* — but only if Phase 2 results justify the cost.
- [ ] **Human baseline.** Recruit 3–5 ITB players (Reddit /r/intothebreach, lab) to play the puzzle set. We need *somewhere* to anchor "good" performance.
- [ ] **Cost ledger.** Per-agent dollar cost per mission. This number goes in the paper.

### Deliverable
Final results, plots, error bars. Cost ledger. Human-baseline numbers.

---

## Phase 4 — Writeup (target: 2–3 weeks)
- [ ] Target venue decision. Realistic options: ICLR 2027, COLM 2026, ACL 2027 (agents track), or workshop at NeurIPS 2026. **Pick before drafting** — shapes the framing.
- [ ] Outline → draft → figures → revision.
- [ ] Open-source release: simulator, agents, puzzle set, prompts, raw trajectories. Hard requirement — without it the contribution is invisible.

---

## Risks and how we'll handle them
| Risk | Likelihood | Mitigation |
|---|---|---|
| No good ITB simulator and reimplementation takes >3 weeks | Medium | Phase 0 decision gate. Fallback to Slay the Spire (CommunicationMod exists). |
| Zero-shot LLM is already near-optimal on puzzles | Low | Would itself be a publishable result ("frontier LLMs solve tactical puzzles zero-shot"). Pivot framing, don't abandon. |
| Hybrid gives no measurable lift | Medium | Decision gate at end of Phase 2. Either switch to architecture (B), or pivot to a negative-result / failure-mode paper. |
| Scooped by a 2026 paper on ITB or a near-identical setup | Low-Medium | Re-check arXiv monthly. If scooped, lean into the *failure taxonomy* angle — orthogonal contribution. |
| LLM API costs balloon | Medium | Hard $200/month cap during exploration. Aggressive caching. Move expensive ablations to the smaller model. |
| Advisor finds project off-thesis | Medium | Surface this conversation now, not at month 3. Possible angle: learned world model for ITB → ties to Yilun Du's planning/world-model line. |

## Open decisions (will resolve as we go)
- [ ] Simulator path (Phase 0 gate).
- [ ] LLM models in scope (lock by end of Phase 2a).
- [ ] Hybrid architecture: (A) propose+verify vs. (B) LLM-as-value-fn.
- [ ] Target venue + deadline (lock at start of Phase 4).
- [ ] Whether to add a learned world model — depends on whether advisor wants tighter thesis alignment.
