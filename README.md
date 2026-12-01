# tiny-checkers-01

A checkers (English draughts, OpenSpiel dialect) engine in one 4 KB
`main.py`, Python 3.13 standard library only. It plays the make.fun
house gauntlet through the env at `MAKEFUN_ENV_URL`.

`main.py` is an LZMA payload unpacked and run with `exec`; the payload
is a minified copy of a readable engine kept outside the repository.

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
13,000,000-node pool for the trial, shared out by the games left and the
moves already played in this game. The same positions always give the same
moves, so a replay plays the same games.
