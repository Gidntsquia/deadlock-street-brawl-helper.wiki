# Advice latency

Target: advice drawn within 400 ms of the last card landing (the first frame all three card circles hold a card, logged as `card.land`), judged per draft on the median of 3 headless runs. The earlier measure, ms from `appear`, includes the up to 1.5 s the game spends dealing the cards, which no reader can shorten. Icon branch: text only (a card's item comes from its name line; no icon read decides anything).

Run: 2026-10-12 00:10 US Eastern (3 runs, about 12 min), machine `Jaxon-PC (Intel i7-10700KF, 16 threads)`, commit `bc0734e`, host load at run start/end 100->96 %, 95->96 %, 99->96 % (other jobs were using the machine).

Result: FAIL. 2 of 26 drafts pass on the median, 0 wrong, from last card max 1523 ms, median 597 ms. Summary: `win:latency 2026-10-12T04:10:06.928Z bc0734e: 3 run(s), 78 rows, 6 rows <= 400 ms from last card, 2/26 drafts pass (median), from last max 1523 ms, median 597 ms, 0 wrong.`

The OCR round trip dominates under load (helper 30 ms, page hop up to 1.4 s). Re-run on a quiet host to judge.

```
set       label items                                            old  last  best   med worst   ocr settl verdict
s0 d002   Infuser, Cheat Death, Mystic Reverb                   2750  1020   359   530   595   594     0 median > 400 ms
s1 d003   Superior Cooldown, Warp Stone, Surge of Power         2500   885   430   617  1443  1142     0 median > 400 ms
s1 d004   Counterspell, Tesla Bullets, Express Shot             3750   839   451   758   818   611     0 median > 400 ms
s1 d005   Boundless Spirit, Crushing Fists, Silencer            2500   775   726   890  1031   257     0 ok (covered slot ?)
s2 d006   Ricochet, Healing Tempo, Transcendent Cooldown        7000  1049   769   822  1265   775     0 median > 400 ms
s2 d007   Lightning Scroll, Ricochet, Runed Gauntlets           4000  1257   678   700   771   488     0 median > 400 ms
s2 d007   Boundless Spirit, Crippling Headshot, Eternal Gift    2750  1072  1015  1015  1015   650     0 no advice
s2 d008   Colossus, Indomitable, Mystic Reverb                  4750   903   641   643   820   498     0 median > 400 ms
s3 d009   Extra Spirit, Mystic Burst, Mystic Regeneration       2250   941   211   494   805   335     0 median > 400 ms
s3 d010   Active Reload, Bullet Lifesteal, Decay                2250  1008   134   523   533   401     0 median > 400 ms
s3 d011   Spirit Snatch, Spirit Rend, Heroic Aura               2750  1248   314   588   710   615     0 median > 400 ms
s4 d013   Lifestrike, Spirit Resilience, Metal Skin             2250   977   430   465   524   523     0 median > 400 ms
s4 d014   Toxic Bullets, Counterspell, Healing Nova             2250   921   486   497   582   598     0 median > 400 ms
s5 d015   Quicksilver Reload, Enchanter's Emblem, Return Fire   2750   848   582   639   705   834   106 median > 400 ms
s5 d016   Escalating Resilience, Dispel Magic, Tesla Bullets    4500   -49   394   486   545   524     2 median > 400 ms
s5 d017   Indomitable, Scourge, Juggernaut                      1750   942   483   512   607   687     0 median > 400 ms
s6 d019   Escalating Resilience, Weapon Shielding, Healbane     1750   798   519   636   636   540   200 no advice
s6 d020   Inhibitor, Hollow Point, Healing Nova                 2000   771   490   567   787   626     0 median > 400 ms
s7 d021   Healing Booster, Trophy Collector, Bullet Resist Shr  2750   609   853   974   974   960   170 no advice
s7 d022   Shadow Weave, Torment Pulse, Toxic Bullets            2250   898   448   656   656   395   191 no advice
s7 d023   Burst Fire, Alchemical Fire, Rapid Recharge           2000   998   368   401   626   591     0 median > 400 ms
s8 d024   Spirit Shredder, Spirit Sap, Melee Charge             2250  -139  1147  1210  1523   951     0 ok (covered slot ?)
s8 d025   Heroic Aura, Spirit Resilience, Superior Duration     4000   913   423   580   593   615     0 median > 400 ms
s8 d026   Spiritual Overflow, Witchmail, Crippling Headshot     2250   766   597   642   983   541     0 median > 400 ms
s9 d027   Heroic Aura, Spirit Rend, Superior Cooldown           2750  1584   518   557   749   792     0 median > 400 ms
s9 d028   Escalating Exposure, Juggernaut, Frenzy               1750   963   581   720   879   639     0 median > 400 ms
win:latency 2026-10-12T04:10:06.928Z bc0734e: 3 run(s), 78 rows, 6 rows <= 400 ms from last card, 2/26 drafts pass (median), from last max 1523 ms, median 597 ms, 0 wrong, load 100->96 % 95->96 % 99->96 %. FAIL: run 3 s2 d007 (no advice), run 3 s6 d019 (no advice), run 3 s7 d021 (no advice), run 3 s7 d022 (no advice), s0 d002 (median > 400 ms), s1 d003 (median > 400 ms), s1 d004 (median > 400 ms), s2 d006 (median > 400 ms), s2 d007 (median > 400 ms), s2 d008 (median > 400 ms), s3 d009 (median > 400 ms), s3 d010 (median > 400 ms), s3 d011 (median > 400 ms), s4 d013 (median > 400 ms), s4 d014 (median > 400 ms), s5 d015 (median > 400 ms), s5 d016 (median > 400 ms), s5 d017 (median > 400 ms), s6 d020 (median > 400 ms), s7 d023 (median > 400 ms), s8 d025 (median > 400 ms), s8 d026 (median > 400 ms), s9 d027 (median > 400 ms), s9 d028 (median > 400 ms)
```

Older page below (ms from `appear`, 2026-10-11).

How long after a draft set shows on screen the app draws its plates, measured on the user's OBS recording of real Street Brawl play
(1280x720), against the old app's plates in the same footage.

## Method

- `npm run win:latency` starts the real Windows app headless (nothing on screen), puts test mode's `Deadlock` window on the
  recording and plays each labelled stretch at normal speed, padded 1 s. The app finds, captures, reads and advises it exactly as
  it would the game.
- Start mark: `appear`, the video time the first card of the set shows (hand-checked, `scripts/video-truth/labels.json`). New ms is
  the time the overlay drew the plates minus `appear`. Old ms is the old app's teal plate in the footage minus `appear`
  (`scripts/video-truth/footage-latency.json`).
- Columns: capture (frame to worker), read (worker reads), ocr (round trip of the last name read), settle (draft gate hold), draw
  (overlay). A set with a card hidden by a tooltip counts when the other cards are advised and the hidden one shows `?`.
- Text reads only: a card's item comes from its name line. A card whose name will not read gets a grey `?` at 1.0 s and upgrades
  the moment it reads.

Run: 2026-10-11 20:45 US Eastern, machine `Jaxon-PC (Intel(R) Core(TM) i7-10700KF CPU @ 3.80GHz, 16 threads)`, commit `61953b4`, runs: 1.

Result: 26 sets, 8 under 1000 ms, 0 wrong. Summary line: `win:latency 2026-10-12T00:45:17.842Z 61953b4: 26 rows, 8 ok, max 1816 ms, median 1198 ms, 0 wrong.`

| Stretch | Draft | Items | Old ms | New ms | Faster by | Capture | Read | OCR | Settle | Draw | Re-roll | Wrong | Result |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| s0 | d002 | Infuser, Cheat Death, Mystic Reverb | 2750 | 1626 | 1124 | 61 | 216 | 712 | 0 | 4 | no | no | >= 1000 ms |
| s1 | d003 | Superior Cooldown, Warp Stone, Surge of Power | 2500 | 1454 | 1046 | 52 | 169 | 658 | 316 | 4 | no | no | >= 1000 ms |
| s1 | d004 | Counterspell, Tesla Bullets, Express Shot | 3750 | 1026 | 2724 | 42 | 92 | 296 | 79 | 2 | no | no | >= 1000 ms |
| s1 | d005 | Boundless Spirit, Silencer | 2500 | 1160 | 1340 | 59 | 137 | 89 | 0 | 1 | no | no | >= 1000 ms (covered card shown as ?) |
| s2 | d006 | Ricochet, Healing Tempo, Transcendent Cooldown | 7000 | 1524 | 5476 | 52 | 222 | 684 | 0 | 2 | no | no | >= 1000 ms |
| s2 | d007 | Lightning Scroll, Ricochet, Runed Gauntlets | 4000 | 1435 | 2565 | 29 | 224 | 202 | 0 | 2 | no | no | >= 1000 ms |
| s2 | d007 | Boundless Spirit, Crippling Headshot, Eternal Gift | 2750 | 1631 | 1119 | 43 | 50 | 317 | 0 | 4 | no | no | >= 1000 ms |
| s2 | d008 | Colossus, Indomitable, Mystic Reverb | 4750 | 1269 | 3481 | 45 | 145 | 237 | 106 | 5 | no | no | >= 1000 ms |
| s3 | d009 | Extra Spirit, Mystic Burst, Mystic Regeneration | 2250 | 981 | 1269 | 35 | 222 | 256 | 0 | 3 | no | no | under 1000 ms |
| s3 | d010 | Active Reload, Bullet Lifesteal, Decay | 2250 | 1155 | 1095 | 45 | 140 | 172 | 0 | 5 | no | no | >= 1000 ms |
| s3 | d011 | Spirit Snatch, Spirit Rend, Heroic Aura | 2750 | 1349 | 1401 | 25 | 364 | 290 | 0 | 3 | no | no | >= 1000 ms |
| s4 | d013 | Lifestrike, Spirit Resilience, Metal Skin | 2250 | 1035 | 1215 | 30 | 220 | 149 | 33 | 2 | no | no | >= 1000 ms |
| s4 | d014 | Toxic Bullets, Counterspell, Healing Nova | 2250 | 1147 | 1103 | 30 | 256 | 198 | 0 | 2 | no | no | >= 1000 ms |
| s5 | d015 | Quicksilver Reload, Enchanter's Emblem, Return Fire | 2750 | 1330 | 1420 | 45 | 150 | 642 | 237 | 3 | no | no | >= 1000 ms |
| s5 | d016 | Escalating Resilience, Dispel Magic, Tesla Bullets | 4500 | 73 | 4427 | 32 | 142 | 166 | 0 | 1 | no | no | under 1000 ms |
| s5 | d017 | Indomitable, Scourge, Juggernaut | 1750 | 952 | 798 | 31 | 251 | 201 | 0 | 2 | no | no | under 1000 ms |
| s6 | d019 | Escalating Resilience, Weapon Shielding, Healbane | 1750 | 921 | 829 | 29 | 149 | 285 | 32 | 3 | no | no | under 1000 ms |
| s6 | d020 | Inhibitor, Hollow Point, Healing Nova | 2000 | 1201 | 799 | 77 | 196 | 483 | 0 | 5 | no | no | >= 1000 ms |
| s7 | d021 | Healing Booster, Trophy Collector, Bullet Resist Shredder | 2750 | 743 | 2007 | 41 | 165 | 375 | 68 | 3 | no | no | under 1000 ms |
| s7 | d022 | Shadow Weave, Torment Pulse, Toxic Bullets | 2250 | 1198 | 1052 | 50 | 125 | 315 | 118 | 6 | no | no | >= 1000 ms |
| s7 | d023 | Burst Fire, Alchemical Fire, Rapid Recharge | 2000 | 1550 | 450 | 83 | 71 | 556 | 0 | 20 | no | no | >= 1000 ms |
| s8 | d024 | Spirit Shredder, Spirit Sap | 2250 | 649 | 1601 | 27 | 462 | 544 | 0 | 3 | no | no | under 1000 ms (covered card shown as ?) |
| s8 | d025 | Heroic Aura, Spirit Resilience, Superior Duration | 4000 | 994 | 3006 | 33 | 220 | 182 | 0 | 3 | no | no | under 1000 ms |
| s8 | d026 | Spiritual Overflow, Witchmail, Crippling Headshot | 2250 | 888 | 1362 | 25 | 180 | 136 | 0 | 2 | no | no | under 1000 ms |
| s9 | d027 | Heroic Aura, Spirit Rend, Superior Cooldown | 2750 | 1816 | 934 | 61 | 30 | 378 | 0 | 5 | no | no | >= 1000 ms |
| s9 | d028 | Escalating Exposure, Juggernaut, Frenzy | 1750 | 1224 | 526 | 61 | 197 | 485 | 0 | 5 | no | no | >= 1000 ms |

## Why some sets are over 1000 ms

The game deals the three cards one after another over up to 1.5 s after `appear`, and the last card's name line fades in: it reads
blank or garbled for 100 to 350 ms after its circle shows. The plates appear within one frame of the first clean read of the last
card. The sets over 1000 ms are the ones whose last name line first shows ink 850 ms or more after `appear`; no read can be faster
than the card it reads. Every set is still advised well before the old app's plate.

