# Strategos: An LLM Agent for Strategic Game Players

## One-line pitch
Build a single LLM-prior + bounded-search agent that plays the *role* of a strategic-game player — one architecture, evaluated across four strategic genres — and use it to measure (a) whether reasoning skills transfer across genres and (b) which reasoning sub-skills LLMs are systematically weak on.

The target is not "an agent that plays game X." It is **an agent that plays the kind of game a strategy player plays**.

## Research question
**Can a single LLM-prior + bounded-search agent generalize across strategic game genres, and where does its reasoning break down when decomposed into player-skill axes?**

Sub-questions:
1. **Transfer.** Does a prompt scaffold + search recipe tuned on one genre (e.g., turn-based tactics) carry over to others (4X, RTS, card), or does each genre require bespoke prompting?
2. **Skill decomposition.** When we score performance per player-skill axis — arithmetic, opponent modeling, long-horizon planning, resource management, rule comprehension — which axes are uniformly weak across genres? Which are genre-specific?
3. **Hybrid lift.** Where does adding bounded search on top of an LLM prior help most? In which genres does the LLM prior already saturate, and where is search the bottleneck?

## Why "strategic-game-player archetype" framing
Reviewers reading a single-game agent paper ask: *did you just overfit a prompt to one game?* The archetype framing pre-empts that critique. By evaluating one architecture across four genres simultaneously, the claim becomes about a **player class**, not a game policy — closer in spirit to how a human "strategy gamer" picks up a new strategic title quickly because the underlying skills transfer.

This positioning also distances us from existing single-game agent papers (POKELLMON, SwarmBrain, Vox Deorum) and from coverage-only multi-game benchmarks (DSGBench, GameBench).

## Target games (one per genre)
| Genre | Game | Why this one |
|---|---|---|
| **4X** | **Unciv** (open-source Civ-like) | Open source, scriptable, already has the **CivAgent** integration (NetEase Fuxi). Avoids Civ VI's commercial-API friction. |
| **RTS** | **MicroRTS** | Research-grade, Python API, sub-second sim. Real-time LLM latency makes commercial RTS (AoE/SC2) brutal; MicroRTS lets us isolate the strategic reasoning question from realtime engineering. |
| **Turn-based tactics** | **Into the Breach (ITB)** | Perfect information, small action space, per-turn ground truth, **zero prior LLM work as of May 2026**. The cleanest reasoning testbed in the set. |
| **Card / deckbuilder** | **Slay the Spire 2** (fallback STS1) | STS2 launched March 2026, ~500k early-access players, **no published LLM agent work yet**. Fallback to STS1 + CommunicationMod (proven path) if STS2 modding API isn't ready. |

Games deliberately *not* picked, with reason:
- *Civilization VI* — Vox Deorum (Dec '25, Civ V) and the Civ6 MCP already cover this turf.
- *StarCraft II* — SwarmBrain, Adaptive Command, and ~3 other 2024–25 papers; saturated.
- *Age of Empires* — no good research instrument; commercial, no API.
- *Fire Emblem* — closed Switch title; access is impractical.
- *Pokémon (TCG/Battle)* — POKELLMON, Pokemon Tournament Eval, Pokemon Battle Agents already cover it.
- *Clash Royale* — commercial, anti-cheat, no API.

## Approach (sketch — firmed up in Phase 2)
- **One agent architecture across all four games.** LLM proposes a short list of candidate plans per turn (or per action-window in RTS); a bounded search procedure scores them via simulated rollouts; the best plan executes. The same scaffold runs everywhere — only the state serializer and action enumerator are game-specific.
- **State encoding:** structured text (grid / state-dict / card-list rendered to text). Pixel-in is explicitly out of scope; that's a separate research project.
- **Models:** Claude Opus 4.7 and Sonnet 4.6 as primary; one open-source comparator (Qwen3-72B class or DeepSeek-V3.1) for reproducibility.
- **Per-skill scoring.** Each game contributes per-turn ground-truth puzzles tagged by the skill the puzzle exercises (arithmetic, opponent modeling, long-horizon planning, resource management, rule comprehension). A failure on a multiplication-heavy puzzle counts toward "arithmetic" regardless of game.

## Prior work (May 2026)
The landscape has moved quickly. Closest neighbors:

**Single-game strategic agents (we extend / generalize):**
- **Vox Deorum** (FDG '26, arXiv 2512.18564) — hybrid LLM-macro + tactical-subsystem on Civ V. *Closest architectural match.* Single game only.
- **POKELLMON**, **Multi-Agent Pokemon Tournament** (arXiv 2508.01623), **Pokemon Battle Agents** (arXiv 2512.17308) — Pokémon battle agents. Single domain.
- **SwarmBrain** (arXiv 2401.17749), **Adaptive Command** (arXiv 2508.16580), **Society of Mind for RTS** (arXiv 2508.06042), **Memory-Augmented State Machine Prompting** (arXiv 2510.18395) — RTS / StarCraft II. All single-game.
- **Language-Driven Play** (DL.ACM, 2024) — LLM on Slay the Spire 1. Single game.

**Multi-game benchmarks (we differentiate):**
- **DSGBench** (arXiv 2503.06047) — direct competitor. Six strategic games, five capability dimensions. **What we add: per-skill failure decomposition tied to per-turn ground truth, and cross-genre transfer measurement (do prompt improvements move with you?). DSGBench is coverage; we are mechanism.**
- **CivBench** (arXiv 2604.07733) — Civ V evaluation. Single game.
- **GameBench** (arXiv 2406.06613) — broader strategic reasoning, mostly board / social games (less computational state).
- **lmgame-Bench / `lmgame-org/GamingAgent`** (ICLR 2026) — puzzles, platformers, RPG, adventure. **Explicitly does not cover strategic genres.** (Naming note: their repo is `GamingAgent`; ours is renamed `strategos` to avoid confusion.)
- **General Modular Harness** (arXiv 2507.11633) — perception/memory/reasoning modules across arcade-style games. Different domain.
- **GVGAI-LLM** (arXiv 2508.08501) — infinite procedural games.

**Transfer / generalization (closest in research question):**
- **Strat-Reasoner** (arXiv 2605.04906, May '26) — RL-based strategic reasoning that generalizes to unseen games within a training distribution. **We differ: cross-*genre* transfer (4X ↔ RTS ↔ TBT ↔ card), not within-genre generalization.**
- **MARSHAL** (arXiv 2510.15414) — self-play RL for strategic reasoning. Shows reasoning gains transfer beyond games. Complementary, not competitive.

**Other agent benchmarks (for completeness, not direct competitors):**
- BALROG (ICLR '25) — agentic LLM/VLM benchmark; documents near-0% on hard tactical games. None of our four targets are in BALROG.

## What this project is *not*
- **Not a pixel-in / vision-language agent.** Structured-text state only.
- **Not a single-game policy paper.** The unit of analysis is the *player archetype*, not the game.
- **Not a coverage benchmark.** DSGBench already covers six games; our contribution is per-skill mechanism and transfer, not breadth.
- **Not chasing SOTA on any one game** — there's no leaderboard across these four games simultaneously, and that's the point.

## Repository structure (planned)
```
strategos/
├── init.md                  # this file
├── plan.md                  # phase-by-phase roadmap
├── sim/
│   ├── unciv/               # 4X
│   ├── microrts/            # RTS
│   ├── itb/                 # turn-based tactics
│   ├── sts/                 # card (STS2 if API ready, STS1 fallback)
│   └── common/              # shared state-serializer and action-enumerator interfaces
├── agents/
│   ├── baselines/           # random, greedy, MCTS (per game)
│   ├── llm/                 # zero-shot LLM (one prompt scaffold, four games)
│   └── hybrid/              # LLM-prior + bounded search (the proposed agent)
├── eval/
│   ├── puzzles/             # per-game puzzles tagged by skill axis
│   └── runs/                # full-game evaluations
├── prompts/                 # shared scaffold + per-game state-serialization
└── results/                 # trajectories, metrics, plots
```

## Open questions / decisions deferred
- **Which two genres to ship first.** Phase 0 picks the two most-tractable of {Unciv, MicroRTS, ITB, STS2/STS1} based on the scout. The other two are Phase 3.
- **Per-skill axis definitions.** Need a precise operational definition for each axis before puzzle tagging. First draft in Phase 1.
- **Hybrid architecture variant.** (A) LLM proposes top-k, search verifies, vs. (B) LLM scores leaf states. Start with (A); revisit at end of Phase 2.
- **LLM cost ceiling.** $200/month exploration cap; revisit before Phase 3 full runs.
- **Advisor alignment.** Yilun Du's planning / world-models line. Hook: the search component as a learned world model per game, with cross-game transfer of the world-model prior as the natural extension. To surface before Phase 1.
- **STS2 vs. STS1.** STS2 just launched; modding API forming. Decide by end of Phase 0 scout.
