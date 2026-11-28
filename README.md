# PNG Squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Rizaltri13/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Rizaltri13/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Squeeze screenshots into the smallest PNG, losslessly, for the [make.fun](https://make.fun) bounty [png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127): one program (`main.ts`, Node 22, no dependencies) that re-encodes every 1280x720 RGBA screenshot of a set as a PNG in as few bytes as it can, pixel-perfect including fully transparent pixels' colours.

## How it works

- **Own PNG decoder** — reads the stored RGBA input (and any accepted colour type), un-filters it, and expands it to RGBA.
- **Colour-type reduction** — palette (type 3, transparent entries first, ordered by count or by luminance) when the image holds at most 256 colours, grey (type 0) or grey+alpha (type 4) when every pixel is grey, RGB (type 2) with a `tRNS` key when a single fully transparent value can stand in for an alpha channel, RGBA (type 6) otherwise.
- **Adaptive filters, per row** — every row is filtered by the best of fixed filters, a minimum-signed-sum choice, a fewest-distinct-byte-pairs choice, or a brute-force choice that weighs each filter by its real deflate size against the 32 KiB written just before it. Each form's best version is shortlisted at zlib level 6.
- **Final pack** — each shortlisted version is re-compressed at zlib level 9 under several strategies (default, filtered, memLevel 8, run-length) and the smallest whole file wins, PLTE/tRNS overhead included.
- **Deterministic** — every decision depends only on the input pixels, never on the clock, so two runs write the same bytes. One set of 8 answers in about 19 seconds of CPU, well inside the 60-second wall budget.

## Run

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Practice set: 8/8 instances pixel-exact, score 705,501 — beating the house baseline fixed-paeth 1.0.0 (420,399) by 285,102. Verified by the kit's own grader (`makefun grade-local --driver process`): `passed: 1`, `answered: 8/8`, L1 regrade reproduced byte for byte, `result_sha256: e58789e38ae5974319a2fc574ae87886c97efc9433b000728422ae280a42ad64`.
