# Image log

When the header and exhibit photos were last generated, and which take was kept. Add a row to **Runs** each time the process runs, and update the image tables.

## Runs

| Date | What | Seeds | Result |
| --- | --- | --- | --- |
| 2026-12-19 | Header retry: `bay-hotel`, prompt reworded (layout first, deserted street, blank unlit signboards) | 1013–1016 | 1014 kept |
| 2026-12-17 | Headers: `spring-bonspiel`, `lock-thirty-two`, `seventy-three`. Exhibits: `lock-thirty-two/boathouse`, `lock-thirty-two/dock`, `seventy-three/shack` | 1001–1004 (shack also 1005–1012) | All six kept |
| 2026-12-17 | Header retry: `bay-hotel` | 1009–1012 | None kept: every take has hotel or shop sign lettering |
| 2026-12-16 | Headers for cases 01–14 and `bay-hotel` | 1001–1004 (`bay-hotel`, `night-train` 1001–1008) | 14 kept, none for `bay-hotel` |

**How it runs:** FLUX.1 [schnell] through mflux 0.24.0, 4 steps, 8-bit (`-q 8`), `--low-ram`, on the work Mac in `~/cold-case-headers`. Headers are 1536 × 528 and exhibits 1200 × 800. Each prompt is the subject line from `image-prompts.md` plus the shared style line. Exhibit prompts drop "night", "shot from a distance", "halation" and the dark-left framing. schnell takes no negative prompt.

```
python3 generate.py --only <slug>[,<slug>/<exhibit>] [--first-seed 1005 --seeds 8] [--headers-only | --exhibits-only]
uv run --with pillow python3 finalize.py --only <slug>,...     # writes images/headers/ and images/cases/
```

Picks follow the checklist in `image-prompts.md`. Small patches of garbled lettering are flattened to their mean colour (the `PLATES` boxes in `finalize.py`).

## Headers

| Case | Generated | Kept | Edits |
| --- | --- | --- | --- |
| `teviot` | 2026-12-16 | 1002 | |
| `closing-night` | 2026-12-16 | 1002 | |
| `westbury-hoard` | 2026-12-16 | 1001 | mirrored |
| `kittiwake-light` | 2026-12-16 | 1002 | |
| `night-owl` | 2026-12-16 | 1002 | |
| `birch-lane` | 2026-12-16 | 1004 | licence plate blanked |
| `escarpment-road` | 2026-12-16 | 1001 | |
| `night-train` | 2026-12-16 | 1008 | mirrored |
| `the-setter` | 2026-12-16 | 1002 | |
| `fiddlers-rapids` | 2026-12-16 | 1002 | |
| `hymn-board` | 2026-12-16 | 1002 | |
| `stats-lady` | 2026-12-16 | 1002 | mangled flag and pole painted out |
| `last-reel` | 2026-12-16 | 1004 | |
| `jackpot-night` | 2026-12-16 | 1002 | mirrored, licence plate blanked |
| `spring-bonspiel` | 2026-12-17 | 1001 | notices by the door and truck badges blanked |
| `lock-thirty-two` | 2026-12-17 | 1003 | mirrored, two wall signs and the boat's lettering blanked |
| `seventy-three` | 2026-12-17 | 1002 | |
| `bay-hotel` | 2026-12-19 | 1014 | lettering on a vertical sign, a door plaque and four street signs blanked |

## Exhibit photos

| Image | Envelope | Generated | Kept | Edits |
| --- | --- | --- | --- | --- |
| `lock-thirty-two/boathouse` | 1 | 2026-12-17 | 1001 | name on the boat's bow blanked |
| `lock-thirty-two/dock` | 2 | 2026-12-17 | 1003 | |
| `seventy-three/shack` | 1 | 2026-12-17 | 1006 | certificate text, two radio displays and map label/legend blanked. Other takes failed on a wall clock, posters, documents or readable text |
