# Tiny Checkers Engine

A checkers engine in 4 KB of Python for the make.fun bounty
tiny-checkers-01-run-20261201. It plays the house ladder through the
env: bitboard move generation, alpha-beta search with a transposition
table, killer and history move ordering, late move reductions, and a
capture-only quiescence search, all under a fixed node budget per
move (no clock, no randomness, so replays match). Evaluation is
material plus piece-square terms, a trade bonus when ahead, and
mobility.

`main.py` holds the engine as an LZMA-compressed payload (the rules
allow a compressed payload with its unpacker); the source it unpacks
is plain standard-library Python 3.13.

License: MIT, see LICENSE.
