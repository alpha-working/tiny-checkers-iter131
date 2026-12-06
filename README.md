# Tiny Checkers — iter131

[![make.fun competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![make.fun rank](https://make.fun/badge/tiny-checkers-01-run-20261201/alpha-working/tiny-checkers-iter131/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/alpha-working/tiny-checkers-iter131/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A standard-library Python checkers bot for the make.fun `tiny-checkers-01-run-20261201` bounty. The entry is a packed 13M-node model soup: a uniform 50/50 average of the iter126 and iter127 evaluation tables, with LMR-only search and a 13.0M node budget. Verified mean Elo ~1385 across 8 official-harness trials (builder 1394.25, finisher 1375.5), worst trial 1354, clock-safe (max think ~221 s, no time losses). Python 3.13, standard library only, `main.py` is 4087 bytes.

Run it the way the grader does:

```sh
python3 -P -s main.py
```

Repacked with the kit's own compressor, so the source behind this entry travels with the submission bundle.
