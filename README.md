[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/w931022969-rgb/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/w931022969-rgb/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

A checkers engine in a single `main.py` (<= 4 KB) for the make.fun
tiny-checkers bounty. Bitboard move generation (compulsory captures,
multi-jumps, crowning ends the move), negamax alpha-beta search with a
transposition table, capture extensions that do not consume depth, and a
fixed node budget per move (never a clock), so every move is a pure
function of the position and replays byte for byte.

Evaluation: material (man 100, king 285) scaled up as pieces come off,
advancement bonuses for men, and a centrality bonus for kings.

The readable source the entry was built from is `source.py` in the build
workspace; `main.py` is its compressed form produced by the kit's
`compress` command.

License: MIT (see LICENSE).
