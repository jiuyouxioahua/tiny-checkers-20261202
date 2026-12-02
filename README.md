# tiny-checkers-20261202

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/jiuyouxioahua/tiny-checkers-20261202/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/jiuyouxioahua/tiny-checkers-20261202/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts, OpenSpiel dialect) in 4,096 bytes of Python. `main.py` is the whole engine: bitboard move generation (compulsory captures, multi-jumps, crowning ends the move), negamax with alpha-beta, transposition table, killers, history ordering and quiescence through captures, under a fixed node budget per move — never a clock, so every position always gets the same move. Evaluation is material plus piece-square terms with a trade term. It talks to the trial env over HTTP (`POST /game`, `POST /move`) and plays up to 24 games against the house ladder. Python 3.13, standard library only, no model calls, no other files read. License: MIT (see LICENSE).

Grade-local practice with the kit: mean Elo 1218 over 3 trials (1128 / 1275 / 1250); the repacked entry re-tested on a fresh seed: Elo 1206.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=3hgq97wf&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
