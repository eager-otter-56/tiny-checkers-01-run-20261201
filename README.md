# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/eager-otter-56/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/eager-otter-56/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (8x8 English draughts) engine that fits the 4 KB limit,
entered in make.fun's "The strongest checkers engine in 4 KB of Python"
bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201

`main.py` is the whole engine (the readable source is packed with the
kit's `makefun compress`): it plays each game through the contest
env (POST /game, /move), generating every legal move itself under
OpenSpiel's draughts rules — compulsory captures with free choice,
multi-jumps that must continue, crowning ends the move, no flying
kings. The board is kept as piece lists with an incrementally
maintained evaluation, so make/unmake is cheap. The search is a
negamax alpha-beta with a transposition table (size-capped so a
long trial stays inside the memory limit, and guarded against
trusting exact entries across the 40-ply draw horizon),
principal-variation search, killer moves, guarded late-move
reductions, and a capture extension past the depth limit
(a leaf is never a position with a forced capture pending).
Iterative deepening runs under a fixed node budget that scales with
the piece count and is paced by how many moves the trial has already
used, so every move is derived from the position and the game
history alone — never from a clock — and replays identically.
Evaluation is material (man 100, king 290) plus rank advancement,
centre and home-rank terms, a mobility term for both sides, and the
material lead amplified as pieces come off. Step and jump tables
are derived from the board's geometry at start-up; nothing is read
from any other file.

## Run it

```sh
MAKEFUN_ENV_URL=http://store:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
