# tiny-checkers-01

[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/MilkCross/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/MilkCross/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers (English draughts, OpenSpiel dialect) engine in one 4 KB
`main.py`, Python 3.13 standard library only. It plays the make.fun
house gauntlet through the env at `MAKEFUN_ENV_URL`.

`main.py` is the output of the official `makefun compress` step; the
readable engine source it is built from is not committed.

## Provenance and build

The engine was written and tuned in an earlier agent session (1ec05c3c),
whose transcript records its development. In a later session the readable
source from that work (`tc-tools/main_readable.py`) was copied unchanged
into the repository as `engine_src.py` and compressed with the competition
kit's CLI, run from the repository root:

    NODE_USE_ENV_PROXY=1 node <kit>/cli/makefun.mjs compress \
        "$PWD/engine_src.py" --out "$PWD/main.py"

`engine_src.py` is not committed (repository size limit); rerun compress
after any change to it.

## The engine

- 32-square bitboards; bit-parallel capture detection, so per-piece jump
  search runs only for pieces that can capture.
- Negamax alpha-beta with iterative deepening, PVS, late-move reductions,
  a transposition table, killer moves and a history table. Search goes on
  through forced captures; a single reply is extended one ply. The 40-ply
  no-capture draw and the 400-ply cap are scored as draws inside the search.
- Evaluation: material (man 100, king 130), piece-square tables, a trade
  term that grows the side ahead's lead as pieces come off, mobility, and
  in endgames a pull of the stronger side's kings toward the enemy.

## Determinism

No clock, no randomness. Each move's node budget comes from a fixed
18,000,000-node pool for the trial, shared out by the games left and the
moves already played in this game. The same positions always give the same
moves, so a replay plays the same games.

## v2 build

v2 raises the pool from 13M (v1) to 18M nodes and makes the search about
15% faster per node without changing it: the leaf no-move test is folded
into the mobility count, mobility uses merged shifts, and the king hunt
term uses distance rings. A fixed-node self-play trace is identical to
v1's at the same node count. Local results on the kit's 7 practice
trials (official env, real 360 s clock): Elo 1319, 1326, 1347, 1275,
1302, 1353, 1270, mean 1313.1 (v1 at 13M: 1290.6). Max thinking was
249 s of 360 s in any trial.
