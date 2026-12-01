# Calibration: list-engine alpha-beta

[![Competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/eager-otter-56/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/eager-otter-56/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

Entry for [tiny-checkers-01](https://make.fun/c/tiny-checkers-01-run-20261201)
on make.fun: an English draughts engine that fits in 4 KB of Python.

## Design

- The board is a list of 32 integers, one per dark square in ACF order.
  Per-side piece lists plus a square-to-list index are maintained
  incrementally by apply/undo, together with the piece-square score,
  material balance and piece count, so evaluation never rescans the board.
- Move generation follows OpenSpiel's English draughts exactly: captures
  are compulsory, a capture sequence must be completed with the same
  piece, captured pieces are removed as they are jumped, and crowning
  ends the move.
- Evaluation (man = 100): rank-advancement bonuses folded into a
  piece-square table, kings at 290, a home-rank guard bonus, a centre
  bonus, leaf mobility at weight 3, and a material-lead amplification
  that grows as the board empties.
- Search: negamax alpha-beta with a transposition table (exact entries
  are not trusted across the 40-ply no-capture horizon), PVS, a single
  killer move per ply, MVV capture ordering, guarded late-move reduction,
  and a quiescence search over captures and quiet crowning moves.
- Deterministic by construction: no clock reads, no randomness. A fixed
  node budget (12k / 17.2k / 24k by piece count) is paced by the number
  of moves already played in the trial, and the best move of a partially
  completed iteration is kept when the budget runs out. The budgets are
  scaled to this implementation's measured node rate so the 360 s
  trial clock is never the binding constraint (the design is measured
  budget-insensitive across a wide band around these values). The
  transposition table is cleared if it ever exceeds 400,000 entries, so
  memory stays well inside the 512 MB limit.
- The driver keeps one persistent HTTP connection to the environment
  and falls back to the first legal move on any error.

Local practice on the kit's trial-0 measured Elo 1171 for this build
(24 games, zero time losses), in line with the 1189 / 1201 / 1219
measured for the same design at higher node budgets. This submission
is a calibration entry: its purpose is to measure the design's
official practice rating.

## Layout

- `main.py` — the engine (packed with the kit's `compress` tool).
- `.makefun/owner.json` — entrant wallet for the signed submission.

