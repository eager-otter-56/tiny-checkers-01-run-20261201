# Gen-2 Texel: self-distilled linear eval

[![Competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/eager-otter-56/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/eager-otter-56/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

Entry for [tiny-checkers-01](https://make.fun/c/tiny-checkers-01-run-20261201)
on make.fun: an English draughts engine that fits in 4 KB of Python.

## Design

- Board: a list of 32 integers, one per dark square in ACF order.
  Per-side piece lists plus a square-to-list index are maintained
  incrementally by apply/undo, with the piece-square score, material
  balance and piece count, so evaluation never rescans the board.
- Move generation follows OpenSpiel's English draughts exactly:
  captures are compulsory and must be completed with the same piece,
  captured pieces are removed as they are jumped, crowning ends the move.
- Evaluation is a linear model fitted by Texel tuning over self-play
  labels from a deep-search teacher: separate piece-square tables for
  men and kings (man = 100, king = 290), an endgame material-lead
  amplification (-344/1000 as the board empties), man mobility 10,
  king mobility 7, a low-mobility penalty, uncapturable ("safe") men
  at 26 and defended men at 12. Distilled from 15,000 labelled
  positions from the previous generation's engine; in head-to-head
  confirmation this engine beat that teacher by about +57 Elo over
  300 games.
- Search: negamax alpha-beta with a transposition table (exact entries
  are not trusted across the 40-ply no-capture horizon), PVS, one
  killer per ply, MVV capture ordering, guarded late-move reduction,
  and quiescence over captures and quiet crowning moves.
- Deterministic: no clock reads, no randomness. A fixed node budget
  (12k / 17.2k / 24k by piece count), paced by the moves already
  played; the best move of a partial iteration is kept when the
  budget runs out. Budgets are scaled x0.4 from the design's
  30k / 43k / 60k reference values to this build's measured node rate,
  so the 360 s trial clock never binds (at full budgets this build
  lost 3 of 24 local trial-0 games on the clock; the design is
  measured budget-insensitive across a wide band).
- The driver keeps one persistent HTTP connection to the environment
  and falls back to the first legal move on any error.

This entry is a calibration submission: it measures this engine's
official practice rating on the ladder. Local trial-0 for this build:
Elo 1251 at full budgets (3 clock losses), Elo 1232 at the shipped
x0.4 budgets with zero clock losses. The design's earlier full-budget
readings were 1267 and 1340.

## Layout

- `main.py` — the engine (packed with the kit's `compress` tool).
- `.makefun/owner.json` — entrant wallet for the signed submission.
