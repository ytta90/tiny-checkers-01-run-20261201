# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ytta90/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ytta90/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/c/tiny-checkers-01-run-20261201). It plays the house ladder through the
env: bitboard move generation, alpha-beta search with a transposition
table, killer and history move ordering, late move reductions, and a
capture-only quiescence search, all under a fixed node budget per
move (no clock, no randomness, so replays match). Evaluation is
material plus piece-square terms, a trade bonus when ahead, and
mobility.

`main.py` is the engine packed with the kit's `makefun compress`
command; the readable source is `engine.py`, plain standard-library
Python 3.13, kept beside the entry (not committed).

License: MIT, see LICENSE.
