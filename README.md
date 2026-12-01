[![Competition Badge](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Rank Badge](https://make.fun/badge/tiny-checkers-01-run-20261201/BeastOrange/tiny-checkers-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Reward Badge](https://make.fun/badge/tiny-checkers-01-run-20261201/BeastOrange/tiny-checkers-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

Deterministic 8x8 English draughts engine in <= 4,096 bytes of Python 3.13 (stdlib only).
Features bitboard/array move generation, iterative-deepening negamax with alpha-beta pruning, PVS, aspiration/fail-soft, transposition table, killer/history ordering, capture-extension quiescence, and positional evaluation under a fixed node budget.

## Verification
- 32-ballot move equivalence vs `engine_v5`: 0 mismatches
- Determinism: 0 mismatches
- 6-game spot check vs kit starter: 5W 1D 0L
- Practice `trial-0`: 6W 13D 5L, Elo 1306
