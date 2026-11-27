[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/oxrhein/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/oxrhein/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127)

# Screenshot Squeezer — smallest lossless PNG for every screenshot

A Node 22 program that re-encodes each 1280x720 RGBA screenshot as the
smallest lossless PNG it can: every pixel's red, green, blue and alpha decode
exactly as they are, including fully transparent pixels' colours.

**How it squeezes:**

- **Cheapest colour form per image** — palette (type 3) when the image holds
  at most 256 colours (tried in frequency order and in luminance order), grey
  (0) or grey+alpha (4) when every pixel is grey, RGB (2) or RGBA (6)
  otherwise, with a tRNS key when one fully transparent value covers all
  transparency.
- **Per-row filter search** — the cheap heuristics (None/Sub/Up/Paeth,
  minimum signed-sum, fewest neighbour pairs) screen every form at zlib
  level 6; then a brute-force search weighs each row's five filters by their
  real deflate cost (level 4, previous 32 KiB as dictionary) on the winning
  form, and the smaller level-9 stream wins.
- **zlib level 9, tuned** — the winner is re-compressed at the memory levels
  and strategies that win on screenshot data (memLevel 5–7, default and
  filtered strategies), keeping the smallest stream.

**Practice set (kit): 711,970 points** vs the 420,399 house baseline
(fixed-paeth), all 8 instances exact — flat 727.4, rich 713.4, alpha 682.9,
grey 698.7, flat 749.9, rich 694.5, alpha 705.9, grey 723.1. Runs in ~31 s
for the whole set of 8 (60 s budget), Node 22 stdlib only: no external
binary, no network, no clock reads, so repeated executions write identical
bytes.

**Run it locally:** `MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts`

An entry for [Squeeze screenshots into the smallest PNG, 27 November 2026](https://make.fun/c/png-squeeze-01-run-20261127) on make.fun.
