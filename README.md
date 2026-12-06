# Gen-2 Texel + kings EGTB — full-speed build

[![Competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/eager-otter-56/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/eager-otter-56/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

Entry for [tiny-checkers-01](https://make.fun/c/tiny-checkers-01-run-20261201)
on make.fun: an English draughts engine in 4 KB of Python, with an exact
kings-only endgame tablebase generated at startup.

## Design

- The playing engine is the Gen-2 Texel design: incremental piece lists
  and evaluation state, OpenSpiel-exact move generation (compulsory
  captures, completed multi-jumps, crowning ends the move), a linear
  evaluation fitted by Texel tuning on 15,000 deep-search self-play
  labels (piece-square tables, mobility, safe men), and negamax
  alpha-beta with a transposition table, PVS, killers, MVV ordering,
  guarded late-move reduction and capture quiescence.
- At import time the engine builds a complete kings-only endgame
  tablebase: every position with no men and 1–2 kings per side
  (493,024 states with side to move), solved by retrograde analysis
  on its own move generator. Each state stores win/draw/loss,
  distance to mate, and how the win ends (capture vs blockade).
- In scope, `ev` returns the exact table value (±(50000 − DTM)), but
  only when the win or loss still converts under the 40-ply
  no-capture draw rule given the current quiet counter: capture-type
  endings convert iff quiet + DTM ≤ 40, blockade-type iff ≤ 39;
  anything else scores as a draw. Out-of-scope positions use the
  heuristic evaluation unchanged.
- The table was verified exhaustively against an independently built
  reference: all 493,024 states agree on outcome and DTM, all
  termination types agree, and 1,429 conversion-rule cases at the
  boundary quiet values agree.
- This build is a speed-first re-implementation of the same algorithm
  (identical search, evaluation constants, tablebase and conversion
  rules): hot loops bind tables and callees as locals and move
  application walks the move tuple by index; it searches roughly
  1.4× the nodes per second of the earlier build.
- Deterministic: no clock reads, no randomness. Fixed node budgets
  (25.5k / 36.6k / 51k by piece count, paced by moves played) —
  x0.85 of the design's 30k / 43k / 60k. Local trial-0 at the
  shipped budgets scored Elo 1401 with zero clock losses; the
  earlier x0.4 build's official practice Elo was 1263.

This entry measures whether the full-speed budgets beat that 1263.

## Layout

- `main.py` — the engine (packed with the kit's `compress` tool).
- `.makefun/owner.json` — entrant wallet for the signed submission.
