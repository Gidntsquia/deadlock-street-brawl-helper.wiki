# Advice latency

How long after a draft set shows on screen the new app draws its plates, against the old app's plates in the user's OBS recording (1280x720, 4 fps analysis).

- Old app: teal plates in the footage, found by colour. `oldMs` is the plate time minus the time the first card showed (`appear`). Source: `scripts/video-truth/footage-latency.json`.
- New app: the real worker replayed on a virtual clock over the same crops, with recorded name-read times charged. A guard test (`footage-latency.test.ts`) fails if any set is not faster than its old plate.
- Live: with test mode playing the recording, every plate shows `Score: <n> <ms> ms` and each set adds a row to `userData/video-latency.json` with capture, read, ocr, settle and draw times. **The live run needs a person to play the recording, so no live rows are published here yet.** The replay column below is the stand-in. Replay frames are 250 ms apart; the live app sees a picture about every 67 ms.

| Stretch | Draft | Appears (s) | Old plate (s) | Old ms | New ms (replay) |
|---|---|---|---|---|---|
| s0 | d001 | 3.5 | - | - | 1106 |
| s0 | d002 | 7 | - | - | 1108 |
| s0 | d002 | 10 | 12.75 | 2750 | 1091 |
| s1 | d003 | 192.5 | 195 | 2500 | 1138 |
| s1 | d004 | 197.75 | 201.5 | 3750 | 1025 |
| s1 | d005 | 205 | - | - | 1340 |
| s1 | d005 | 212 | 214.5 | 2500 | 2297 |
| s2 | d006 | 392.25 | 399.25 | 7000 | 1337 |
| s2 | d007 | 401.75 | 405.75 | 4000 | 1314 |
| s2 | d007 | 428 | 430.75 | 2750 | 1568 |
| s2 | d008 | 432.25 | 437 | 4750 | 1042 |
| s3 | d009 | 1145.5 | 1147.75 | 2250 | 1115 |
| s3 | d010 | 1150 | - | - | 1382 |
| s3 | d010 | 1155.75 | 1158 | 2250 | 1336 |
| s3 | d011 | 1159.75 | 1162.5 | 2750 | 1371 |
| s4 | d012 | 1337.75 | - | - | 1873 |
| s4 | d013 | 1348 | 1350.25 | 2250 | 1117 |
| s4 | d014 | 1351.5 | 1353.75 | 2250 | 1106 |
| s5 | d015 | 1550.5 | 1553.25 | 2750 | 1100 |
| s5 | d016 | 1556.5 | 1561 | 4500 | 32 |
| s5 | d017 | 1563.5 | 1565.25 | 1750 | 1064 |
| s6 | d018 | 2243.5 | - | - | 1399 |
| s6 | d019 | 2247.25 | 2249 | 1750 | 1051 |
| s6 | d020 | 2251.75 | 2253.75 | 2000 | 1059 |
| s7 | d021 | 2491.5 | 2494.25 | 2750 | 522 |
| s7 | d022 | 2497.75 | 2500 | 2250 | 1049 |
| s7 | d023 | 2502.25 | 2504.25 | 2000 | 1048 |
| s8 | d024 | 2639.25 | 2641.5 | 2250 | 1026 |
| s8 | d025 | 2644.75 | 2648.75 | 4000 | 1111 |
| s8 | d026 | 2653 | - | - | 1119 |
| s8 | d026 | 2658.75 | 2661 | 2250 | 1027 |
| s9 | d026x | 2809.5 | - | - | 789 |
| s9 | d027 | 2811.5 | 2814.25 | 2750 | 1597 |
| s9 | d028 | 2816.75 | 2818.5 | 1750 | 1079 |
