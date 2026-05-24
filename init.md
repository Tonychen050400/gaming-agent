# Tactical Reasoning Agents for Into the Breach

## One-line pitch
Build an LLM+search hybrid agent for Into the Breach (ITB) and use it to measure *tactical reasoning under perfect information* — a capability axis that the current LLM-game-agent literature (Pokémon, Werewolf, StarCraft, NetHack) does not isolate cleanly.

## Research question
**How well can current frontier LLMs perform tactical reasoning when the game state is fully observable, the branching factor is small, and per-turn decisions admit a "correct" answer?**

Sub-questions:
1. How does zero-shot LLM play compare to a pure search agent (MCTS / exhaustive enumeration) on the same per-turn puzzles?
2. Does using an LLM as a *policy/value prior* on top of search produce gains over either component alone?
3. Where exactly do LLMs fail — single-turn arithmetic (damage/push math), multi-turn planning, or rare-mechanic edge cases?

## Why Into the Breach
- **Perfect information.** Enemy intents for the next turn are visible. Removes the hidden-state confound that conflates "bad memory" with "bad reasoning" in NetHack, Pokémon, etc.
- **Small action space per turn.** ~3 mechs × ~30 reachable (move, action) tuples ≈ a few thousand legal joint actions per turn. Search is tractable; an LLM prior actually pays off.
- **Bite-sized episodes.** A mission is 4–5 turns. A full run is ~21 missions. Per-mission evaluation gives high statistical power on a modest compute budget.
- **Per-turn ground truth.** Many turns have a provably optimal (zero-damage) solution. Lets us compare agent moves against optimal, not just against win rate.
- **Empty literature.** As of May 2026 there is no peer-reviewed agent paper on ITB (see [thesis-adjacent survey notes below](#prior-work)).

## Approach (sketch, will firm up in Phase 2)
- **Agent class:** LLM-prior + bounded search. The LLM proposes a short list of candidate plans per turn; a search procedure (MCTS or beam over the next 1–2 turns) scores each by simulated rollouts; the highest-scoring plan is executed.
- **State encoding:** structured text (grid + units + intents) rather than pixels. Pixel-in is a separate research project we're explicitly *not* doing.
- **Baselines:**
  - Random legal action
  - Greedy (maximize immediate damage / minimize incoming damage, one-ply)
  - Pure MCTS (no LLM)
  - Zero-shot LLM (no search)
  - Hybrid (ours)
- **Models:** primarily Claude (Opus + Sonnet) and one open-source comparator (e.g., Qwen3 or DeepSeek-V3 class) so results are reproducible without API access.

## Prior work
See [thesis-adjacent survey](../thesis/) for full details. Most relevant references:
- BALROG (Paglieri et al., ICLR 2025) — agentic LLM/VLM benchmark; documents near-0% on hard tactical games. ITB is *not* in BALROG.
- Bottom-Up Skill Evolution (Pan et al., arXiv 2505.17673, May 2025) — closest in spirit; LLM agent on Slay the Spire + Civ V. Pixel-in.
- SOL (Henaff et al., arXiv 2509.00338, Sep 2025) — NetHack hierarchical RL backbone; potentially relevant for a future RL baseline but not a direct comparator.
- No ITB-specific published work as of May 2026.

## What this project is *not*
- Not a pixel-in / vision-language agent. State encoding is structured text.
- Not a new benchmark suite. We focus on one game, deeply.
- Not chasing SOTA on a leaderboard — there is no leaderboard. Contribution is a clean reasoning measurement + a hybrid method.
- Not connected to the camera-controlled video-gen thesis. Separate track.

## Repository structure (planned)
```
gaming_agent/
├── init.md                  # this file
├── plan.md                  # phase-by-phase roadmap
├── sim/                     # ITB simulator (Phase 0 deliverable)
│   ├── rules/               # mechanic implementations
│   ├── scenarios/           # mission definitions
│   └── tests/               # ground-truth puzzle tests
├── agents/
│   ├── baselines/           # random, greedy, MCTS
│   ├── llm/                 # zero-shot LLM agents
│   └── hybrid/              # LLM-prior + search
├── eval/
│   ├── puzzles/             # curated single-turn puzzles w/ optimal solutions
│   └── runs/                # full-mission and full-island evaluations
├── prompts/                 # prompt templates & few-shot examples
└── results/                 # logged trajectories, metrics, plots
```

## Getting started (placeholder — fills in after Phase 0)
1. Decide simulator path (see plan.md Phase 0).
2. `pip install -e .` once `pyproject.toml` exists.
3. Run sanity baseline: `python -m agents.baselines.random --mission tutorial_1`.

## Open questions / decisions deferred
- **Simulator path.** Reimplement ITB core in Python? Hook into the real game via the Lua ITB Mod Loader? Use a community sim if one exists? Resolved in Phase 0.
- **Scope of mechanics.** Vanilla mechs only, or all squads + pilots? Recommendation: start with Rift Walkers (the default squad) and 1–2 enemy factions; expand only if early results warrant.
- **LLM cost ceiling.** Need a hard budget before kicking off full-mission runs. Tentative cap: $200/month API spend during exploration, revisit before full eval.
- **Connection to advisor's interests.** Yilun Du's group is world-models / planning-heavy. Is there a hook (e.g., learned world model for ITB, used by search) that would make this project a better fit for the lab? Open discussion item.
