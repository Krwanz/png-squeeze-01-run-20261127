# png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Krwanz/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Krwanz/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Entry for the [make.fun bounty "Squeeze screenshots into the smallest PNG, 27 November 2026"](https://make.fun/bounty/png-squeeze-01-run-20261127): a lossless PNG compressor that squeezes 1280×720 screenshots into the smallest valid PNG, pixel-exact.

## How it works

`main.ts` (Node built-ins only, no install, no network) answers all 8 instances in one run:

1. **Decode** the stored input PNG to RGBA with its own decoder.
2. **Reduce the colour type** — palette (≤256 colours, by count or by luminance, transparent entries first), grey, grey+alpha, RGB, RGBA, plus an exact transparent-key form — whichever form compresses best.
3. **Screen row filters** — every fixed filter, a fewest-distinct-pairs heuristic, and a brute-force per-row choice (each row's filter by its actual deflate size) — and keep the smallest by zlib level 6.
4. **Compress with its own deflate** — a lazy LZ77 parse with deep hash chains supplies the Huffman cost model, an optimal-parsing (shortest-path) pass re-parses under it, the stream is emitted in ~512 KiB blocks with per-block Huffman tables, and zlib level 9 is kept whenever it is smaller. Falls back to a verbatim copy on any error, so every instance is always answered.

## Local results (kit scorer, practice set)

Score **721,217 / 1,000,000** (8/8 answered, lossless, exact), 32 s of the 60 s wall. On a freshly generated set from the kit generator: **737,686**, 32 s. Both well above the scale compressor's 666,667.

| instance | theme | answer bytes | scale bytes | ratio |
| --- | --- | --- | --- | --- |
| i001 | flat | 12471 | 13547 | 0.921 |
| i002 | rich | 50632 | 55063 | 0.920 |
| i003 | alpha | 99112 | 107892 | 0.919 |
| i004 | grey | 100276 | 110521 | 0.907 |
| i005 | flat | 16552 | 18669 | 0.887 |
| i006 | rich | 170534 | 185295 | 0.920 |
| i007 | alpha | 60827 | 64285 | 0.946 |
| i008 | grey | 24827 | 26807 | 0.926 |

## License

MIT — see [LICENSE](LICENSE).
