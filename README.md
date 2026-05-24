# gaming-agent

Tactical reasoning agents for **Into the Breach** (ITB) — an LLM + bounded-search hybrid, with the goal of measuring how well frontier LLMs reason under perfect information when per-turn decisions admit a "correct" answer.

This repo is exploratory research. See:
- [init.md](init.md) — motivation, research question, prior work, scope.
- [plan.md](plan.md) — phase-by-phase roadmap and decision gates.

## Status

Phase 0 (simulator scout) — not started. The first deliverable is a one-page decision memo in `sim/decision.md` covering candidate sim paths (existing Python sim, ITB Mod Loader IPC, memory-reading, clean-room reimplementation) and the pick.

## Repository layout (planned)

```
gaming-agent/
├── init.md              # research framing
├── plan.md              # phased roadmap
├── sim/                 # ITB simulator (Phase 0)
├── agents/
│   ├── baselines/       # random, greedy, MCTS
│   ├── llm/             # zero-shot LLM agents
│   └── hybrid/          # LLM-prior + search
├── eval/
│   ├── puzzles/         # curated single-turn puzzles w/ optima
│   └── runs/            # full-mission and full-island runs
├── prompts/             # prompt templates & few-shot examples
└── results/             # trajectories, metrics, plots
```

Most of these don't exist yet. They land as their phase comes up.

## Quick start

Nothing to run yet. Once Phase 0 completes:

```bash
pip install -e .
python -m sim.demo                              # random agent through one mission
python -m agents.baselines.random --mission tutorial_1
```

## Not in scope

- Pixel-in / vision-language agents — state encoding is structured text.
- A new benchmark suite — this is one game, studied deeply.
- Leaderboard chasing — there is no ITB leaderboard. The contribution is a clean reasoning measurement and a hybrid method.
