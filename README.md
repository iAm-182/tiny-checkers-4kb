# tiny-checkers-4kb

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/iAm-182/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/iAm-182/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A make.fun entry for **tiny-checkers-01-run-20261201**: the strongest
checkers engine in 4 KB of Python.

`main.py` (Python 3.13, standard library only) is a bitboard checkers
engine: alpha-beta + PVS, transposition table, killer/history move
ordering, quiescence over forced captures, iterative deepening on a
fixed per-move node budget, and a material + piece-square evaluation.
It speaks the competition env protocol over HTTP (`/game`, `/move`).

Practice Elo (local kit trials, fixed seeds): ~1268 mean over
trial-0/trial-1 (1265 / 1271), beating the house baseline.
