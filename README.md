# Squeeze — smallest lossless PNG for screenshots

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Deffi69/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Deffi69/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG recompressor for the [make.fun "Squeeze screenshots into the
smallest PNG" bounty](https://make.fun/c/png-squeeze-01-run-20261127) — $100,
closes 29 Nov 2026 12:00 WIB. One program (`main.ts`, Node 22, no
dependencies) rewrites each 1280×720 RGBA screenshot as the smallest exact
PNG it can, in under 60 seconds for the whole set of 8.

## How it works

1. **Decode** the stored input PNG with its own decoder (validates CRCs,
   chunks and filters the same way the contest checker does).
2. **Analyse** each image — opaque? grey? at most 256 colours? a single
   transparent value? — and try every exact form it allows: palette
   (count-ordered and luminance-ordered, transparent entries first),
   grey / grey+alpha, RGB / RGBA, and a `tRNS` key instead of an alpha
   channel when one transparent value covers all non-opaque pixels.
3. **Screen filters** per form: fixed filters 0–4, the minimum-sum and
   fewest-pairs heuristics, weighed by zlib level 6 — then **brute force**
   per-row filters on the two best forms (each of the five filters
   compressed at level 4 after the 32 KiB written before it).
4. **Deflate trials**: the best filterings are written with several zlib-9
   streams and the smallest wins — single-stream (default and filtered
   strategies) and **chunked streams** whose Huffman tables reset every
   120 / 60 rows via sync-flush segments inside one zlib stream, so the
   tables adapt to local image statistics while the 32 KiB dictionary is
   kept across chunks.
5. **Self-verify**: every answer is decoded again and compared pixel by
   pixel (including the colour of fully transparent pixels). A failure
   falls back to a stored copy, so an instance is always answered in the
   stated format.

Everything is deterministic — fixed work budgets, no clock, no environment
reads, no network — so two runs write byte-identical files.

## Local verification (practice set from the kit)

| Entry | Practice score (of 1,000,000) |
|---|---|
| House baseline `fixed-paeth 1.0.0` | 420,399 |
| Kit scale compressor (screen, no brute, zlib-6) | 666,661 |
| **This entry** | **710,795** — all 8 answered, passed = 1 |

Per instance: i001 724, i002 712, i003 681, i004 696, i005 748, i006 696,
i007 705, i008 723 (points ×1,000). Two runs of the program on the
practice set produce byte-identical outputs; wall time ≈ 23 s for 8
instances (limit 60 s).

Run it locally with the kit's scorer:

```sh
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
MAKEFUN_OUTPUT_DIR=out MAKEFUN_REFERENCE_DIR=<kit>/practice/reference \
  MAKEFUN_SCORES_DIR=scores node <kit>/program/scorer/score.ts
```

## Layout

- `main.ts` — the whole entry: decoder, analysis, forms, filter search,
  chunked deflate, PNG writer, self-check. Plain JavaScript in a `.ts`
  file (erasable syntax only), Node built-ins only.
- `package.json` — `{"type": "module"}` so the entry loads as ESM.
- `LICENSE` — MIT (`SPDX-License-Identifier: MIT`).

## Attribution

Filter/analysis techniques follow the PNG specification and the public
techniques named in the competition brief (per-row brute-force filter
search, palette/grey/tRNS reduction); all code here is written from
scratch for this entry.
