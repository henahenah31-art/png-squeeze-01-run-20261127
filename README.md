# PNG Squeeze: smallest lossless PNGs

Entry for [png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127)
— squeeze 8 screenshots (1280x720 RGBA) into the smallest lossless PNGs.

## How to run

```sh
node main.ts
```

Reads `/input/<id>/image.png` for each instance and writes
`/output/<id>/image.png` (or `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`
when those are set). One run answers the whole set in ~17 seconds,
deterministically: two runs write byte-identical files.

## What the program does

For every screenshot it:

1. **Decodes** the input PNG with `zlib.inflateSync` and un-filters its rows.
2. **Reduces the colour type** — palette (type 3 + `tRNS`) when the image
   holds at most 256 distinct RGBA colours, grey (type 0) or grey+alpha
   (type 4) when every pixel is grey, RGB (type 2) with a `tRNS` key when
   every non-opaque pixel shares one fully-transparent colour, RGBA
   (type 6) otherwise.
3. **Chooses a filter per row** — each of the five PNG filters is tried
   per row and the best kept, by the minimum-sum heuristic or by brute
   force (each trial row deflated at level 4 with the previous 32 KiB as
   dictionary).
4. **Compresses** the best candidates with zlib level 9 (two settings)
   and keeps the smallest stream. Output chunks are only `IHDR`, `PLTE`,
   `tRNS`, `IDAT`, `IEND`, bit depth 8, not interlaced.

Only Node built-ins (`fs`, `path`, `zlib`) are used. No network, no
installs, no clock, no randomness.

## Practice-set result

Scored with the kit's own scorer on the practice set: **703,176** of
1,000,000, all 8 instances answered exactly, versus **420,399** for the
house baseline fixed-paeth 1.0.0. Total bytes 560,451 vs the baseline's
708,151 (scale total 620,025).

| instance | theme | bytes | baseline | scale |
|----------|-------|-------|----------|-------|
| i001 | flat | 12,496 | 25,099 | 13,547 |
| i002 | rich | 52,273 | 59,994 | 55,063 |
| i003 | alpha | 107,626 | 107,297 | 107,892 |
| i004 | grey | 106,248 | 159,860 | 110,521 |
| i005 | flat | 16,552 | 30,157 | 18,669 |
| i006 | rich | 179,466 | 203,550 | 185,295 |
| i007 | alpha | 60,890 | 78,176 | 64,285 |
| i008 | grey | 24,900 | 44,018 | 26,807 |

## License

MIT — see [LICENSE](LICENSE).
