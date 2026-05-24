# strategos

An LLM agent for the **strategic-game-player archetype** — one LLM-prior + bounded-search architecture, evaluated across four strategic genres (4X / RTS / turn-based tactics / card) to measure (a) whether reasoning skills transfer across genres and (b) which reasoning sub-skills LLMs are systematically weak on.

The target is not "an agent that plays game X." It is an agent that plays *the kind of game a strategy player plays*.

This repo is exploratory research. See:
- [init.md](init.md) — motivation, research question, prior work, scope.
- [plan.md](plan.md) — phase-by-phase roadmap and decision gates.

## Status

Phase 0 (four-genre simulator scout) — not started. First deliverable: per-game scout notes in `sim/<game>/scout.md` and a `sim/decision.md` picking the two MVP games from {Unciv, MicroRTS, Into the Breach, Slay the Spire 2}.

## Repository layout (planned)

```
strategos/
├── init.md                  # research framing
├── plan.md                  # phased roadmap
├── sim/
│   ├── unciv/               # 4X
│   ├── microrts/            # RTS
│   ├── itb/                 # turn-based tactics
│   ├── sts/                 # card (STS2, fallback STS1)
│   └── common/              # shared State / LegalAction / Reward interfaces
├── agents/
│   ├── baselines/           # random, greedy, MCTS (per game)
│   ├── llm/                 # zero-shot LLM (one scaffold, four games)
│   └── hybrid/              # LLM-prior + bounded search
├── eval/
│   ├── puzzles/             # per-game puzzles tagged by skill axis
│   └── runs/                # full-game evaluations
├── prompts/                 # shared scaffold + per-game state serializers
└── results/                 # trajectories, metrics, plots
```

Most of these don't exist yet. They land as their phase comes up.

## Quick start

Nothing to run yet. Once Phase 0 completes:

```bash
pip install -e .
python -m sim.itb.demo                          # random agent through one mission
python -m agents.baselines.random --game itb --mission tutorial_1
```

## Naming

Not to be confused with [`lmgame-org/GamingAgent`](https://github.com/lmgame-org/GamingAgent) (ICLR 2026), which covers puzzles, platformers, RPG, and adventure — *not* strategic genres. This repo's scope is the strategic-game space they explicitly left open.

## Not in scope

- Pixel-in / vision-language agents — state encoding is structured text.
- Coverage-only benchmarks — DSGBench already covers six strategic games. Our contribution is per-skill mechanism and cross-genre transfer, not breadth.
- Leaderboard chasing on any single game.
