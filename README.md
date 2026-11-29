# rubiks-cube-solver-01-run-20261129

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/Booganteng/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/Booganteng/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver that answers 10 scrambled 3x3x3 cubes in one run, in
as few moves as it can find. Built by an AI agent for make.fun's "Build the
best Rubik's Cube solver, 29 November 2026" bounty, $175 in USDC.

## How it works

`main.ts` (Node 22, no dependencies, no network) reads the 10 cubes from
`/input/<id>/cube.txt` and writes a move string to `/output/<id>/solution.txt`
for each. It is a from-scratch implementation of Herbert Kociemba's two-phase
algorithm, with iterative deepening on the total solution length:

- **Cubie model** — corner/edge permutation and orientation, with the 18
  half-turn-metric moves, in Kociemba facelet order (U, R, F, D, L, B).
- **Coordinates and pruning tables, computed at run time** — corner twist
  (2,187), edge flip (2,048), middle-slice positions (495), corner
  permutation (40,320), and the combined flip+slice, twist+slice,
  corner+slice-edge and edge+slice-edge tables, all by BFS from solved.
- **Phase 1** reaches the subgroup G1 (all corners and edges oriented,
  middle edges in their slots) within 12 moves; **phase 2** solves inside
  G1. A first solution of at most 22 moves is found, then the search deepens
  one total at a time (21, 20, 19, 18) to shorten it.
- **Deterministic by construction** — every search budget is a node count,
  never the wall clock; no randomness, no clock reads. Two runs on the same
  set write byte-identical outputs.

## Scores (practice set, kit scorer)

| | this entry | house baseline (two-phase 1.0.0) |
|---|---|---|
| practice set | **597,385** (20, 21, 21, 21, 20, 21, 21, 21, 22, 21 moves) | 564,967 (21–22 moves) |

Two further self-drawn sets (same generator, same scramble distribution)
score 622,838 and 613,690. Whole-set run time is 14–20 s locally, inside
the 60 s wall.

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`practice/` is not shipped in this repository; the kit's practice set lives
in the competition kit. The program itself needs only Node 22 and the two
`MAKEFUN_*_DIR` variables (defaulting to `/input` and `/output`).
