# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/kkvlove/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/kkvlove/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An 8x8 English draughts engine in one Python file of at most 4,096 bytes,
built for the make.fun "strongest checkers engine in 4 KB of Python" bounty.

## How it plays

`main.py` talks to the trial env at `MAKEFUN_ENV_URL` (`POST /game` serves
the game in play, `POST /move` plays a move) and plays every game of the
trial. The search is a bitboard negamax with alpha-beta pruning, a
transposition table, history ordering, and capture extension, run by
iterative deepening to a fixed budget of 9,000 nodes a move. The evaluation
is material (man 100, king 200) with piece-square tables for advancement,
central play and back-rank guards, plus a trade bonus when ahead.

The search is deterministic: a fixed node budget, never a clock, no
unseeded randomness, so a replay plays the same moves.

## Size

`main.py` is the readable engine packed by the kit's `compress` command
(an LZMA stream with a small stub); the packed file is at most 4,096
bytes. The readable source it unpacks is kept in the build notes, not in
this repo.

## Run it

```sh
python3 main.py
```

with `MAKEFUN_ENV_URL` set to the trial env's address in the environment.
Python 3.13, standard library only. `main.py` reads, imports and runs no
other file of the repository.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
