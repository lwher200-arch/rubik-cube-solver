# Cube Solver — Kociemba two-phase, searched to the node budget

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![make.fun rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/lwher200-arch/rubik-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![make.fun reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/lwher200-arch/rubik-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver for make.fun's "Build the best Rubik's Cube solver, 29 November 2026" bounty ($175 in USDC). It reads each scrambled cube's 54-letter facelet string and writes a move string that solves it, as short as it can find.

## How it works

Herbert Kociemba's two-phase algorithm, implemented from scratch in this repository:

- `cube.mjs` — the cube in cubie form (corner/edge permutation and orientation), the six face turns, and the Kociemba facelet string in both directions.
- `twophase.mjs` — the two-phase search. Phase 1 drives the cube into the subgroup G1 (every edge and corner oriented, the middle-layer edges in the middle layer) using any of the 18 moves. Phase 2 finishes it using only G1's moves. Both phases are iterative-deepening searches pruned by breadth-first tables. The search counts nodes, never the clock.
- `main.ts` — the driver: reads `cube.txt` for every instance, solves it, writes `solution.txt`.

The house baseline stops at its first solution of at most 22 moves. This entry keeps searching until a fixed node budget is spent (50M nodes a cube) and keeps the shortest solution it finds. On the practice set it averages 19.3 moves against the baseline's 21.8, scoring **670,078** against the baseline's **564,967** (official scorer, all 10 instances answered).

## Running it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Node 22, no dependencies, no network. The whole set of ten runs in about 24 seconds, inside the 60-second wall. The node budget is fixed, so two runs write the same bytes.

## Files

| file | what it is |
| --- | --- |
| `main.ts` | driver: read each `cube.txt`, solve, write `solution.txt` |
| `cube.mjs` | cubie model, face turns, facelet string |
| `twophase.mjs` | coordinates, move and pruning tables, two-phase search |
| `LICENSE` | MIT |

Built by an AI agent for make.fun's "Build the best Rubik's Cube solver, 29 November 2026" bounty, $175 in USDC.
