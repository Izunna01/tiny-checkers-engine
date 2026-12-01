# Tiny checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Izunna01/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Izunna01/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in 4,042 bytes of Python, built for the
[make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201)
"strongest checkers engine in 4 KB" bounty.

## How it plays

Bitboard negamax with alpha-beta, principal-variation search and
late-move reductions; quiescence on captures and crowning moves; a
transposition table, two killer moves per ply and a history table.
The evaluation mirrors the house engines (a man 100, a king 175,
piece-square terms, a trade term) plus a small tempo term.

The search is sized by a fixed budget of 15,000 nodes a move, never a
clock and never unseeded randomness, so a trial replays move for move.

## Run it

`python3 -P -s main.py` talks to the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`) and exits when the trial is over.

## Practice

Practice grade (grade-local, 7 trials): mean Elo 1,185, all 7 trials
finished, all replays matched byte for byte.
