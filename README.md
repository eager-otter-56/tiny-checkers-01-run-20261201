# Gen-2 Texel + runtime kings EGTB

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
  labels (piece-square tables, mobility, safe/defended men), and
  negamax alpha-beta with a transposition table, PVS, killers, MVV
  ordering, guarded late-move reduction and capture quiescence.
- On top of that, at import time the engine builds a complete
  kings-only endgame tablebase: every position with no men and 1–2
  kings per side — 493,024 states including side to move — solved by
  retrograde analysis reusing its own move generator. Each state
  stores win/draw/loss, distance to mate in plies, and a termination
  type (win by capture vs win by blockade).
- In scope, `ev` returns the exact table value (±(50000 − DTM)), but
  only when the win or loss still converts under the 40-ply
  no-capture draw rule given the current quiet counter: capture-type
  endings convert iff quiet + DTM ≤ 40, blockade-type iff ≤ 39;
  anything else scores as a draw. Out-of-scope positions use the
  heuristic evaluation unchanged.
- The table was verified exhaustively against an independently built
  reference: all 493,024 states agree on outcome and DTM, all
  termination types agree, and 1,429 conversion-rule cases at the
  boundary quiet values agree. Generation takes about 13–19 s and
  stays well inside the memory cap.
- Deterministic: no clock reads, no randomness. Fixed node budgets
  (12k / 17.2k / 24k by piece count, paced by moves played), scaled
  x0.4 from the design's 30k / 43k / 60k reference values: at full
  budgets this build lost 6 of 24 local trial-0 games on the clock
  (Elo 1256); at the shipped budgets local trial-0 scored Elo 1305
  with zero clock losses.

This entry measures the EGTB variant's official practice rating
against the same engine without the table (practice Elo 1192).

## Layout

- `main.py` — the engine (packed with the kit's `compress` tool).
- `.makefun/owner.json` — entrant wallet for the signed submission.
