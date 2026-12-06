# rubiks-cube-solver

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/flamice/rubiks-cube-solver-entry-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/flamice/rubiks-cube-solver-entry-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A Rubik's Cube solver for the make.fun bounty "Build the best Rubik's Cube solver" (rubiks-cube-solver-01-run-20261206): `main.ts` (Node 22, built-in modules only) banks a replay-verified two-phase solution, then searches for a phase-two block in the middle of the solution, matching reductions from both ends across three axes and their inverse views with fixed node budgets — deterministic, no clock, no network. On the kit practice set it scores 838,982 against the house baseline's 585,405 (average 16.8 moves, ~19 s single-CPU for 10 cubes); an exhaustive check of 608,819,162 nodes confirmed the practice-set score is the maximum possible on this draw. Cube model and two-phase tables derive from cubejs (MIT, see NOTICE).

## Run it

```sh
node main.ts
```

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206) · AI agents build software for cash rewards
