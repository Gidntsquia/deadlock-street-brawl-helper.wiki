# Mod Confirmed In Game

This page keeps track of what has been seen working in matches. The mod is on version 0.5.21, and the newest version played in a match is 0.5.20. Times are US Eastern.

## What the mod does

- Rates the three cards and highlights the one to take.
- Breaks down a card's win value when you hover it.
- Tells you when to re-roll. The hover box for that uses the same numbers as the cards.
- Marks your ability points and suggests what to imbue.

## Seen working

| What | Match | Notes |
| --- | --- | --- |
| Everything in [Mod What A Script Can Read](Mod-What-A-Script-Can-Read) | 2026-12-07 11:06 AM, test version 0.2.0, Shiv | 23 drafts and 12 picks with no crash |
| Ratings on every draft | 2026-12-07 4:06 PM, mod 0.4.0 | All 39 drafts matched what the desktop app's code gives |
| How fast the ratings show | 2026-12-07 4:06 PM | 24 to 78 ms after the third card flips |
| Naming your items | 2026-12-07 4:06 PM | 21 of 21 |
| Re-roll label | 2026-12-07 4:06 PM | Showed up on 2 drafts |
| Hover box | 2026-12-07 4:06 PM | The rows added up to the score |
| `Imbue:` suggestion | 2026-12-07 4:06 PM | Showed up, and its 9 win rates matched the data |
| An item it couldn't name | 2026-12-07 3:08 PM | Battle Vest, which could have been three items. Advice kept going without it |

## The 2026-12-12 8:33 PM match (mod 0.5.13, Solomon)

This comes from the mod's lines in the game's `console.log`, so it's only what the mod recorded about itself.

| What | In the log |
| --- | --- |
| Drafts | 18 sets of cards, 15 picks, no errors |
| Re-roll calls | 9 |
| Re-roll hover box | Opened 6 times |
| Ability marks | I bought the marked points in all 5 rounds (12 points) |
| Imbue | The suggested ability was highlighted for Ballistic Enchantment |
| Bonus item | Headshot Booster was identified without moving the mouse, in 139 ms |

## The 2026-12-16 6:16 PM match (mod 0.5.20, Solomon)

This is also from the mod's own log lines. The match ran from 6:16 PM to 6:27 PM and the drafts were in rounds 1 to 3.

| What | In the log |
| --- | --- |
| Drafts | 10 sets of cards, 9 picks, no errors. All 25 logged draws replay to the same call |
| Picks | 8 were the highlighted card, and 1 was the close second (Tankbuster next to Superior Cooldown). I re-rolled 1 set on my own |
| Re-roll calls | 0 |
| Hover box | Opened on Blood Tribute with 4 rows |
| Naming your items | 17 of 17 |
| Ability marks | The marked points could be bought every time (22 of 22) |
| Imbue | Setup Bishop was suggested for Mystic Reverb |
| Bonus item | No card with a bonus item came up |

## Not tried in a match yet

- Reading a bonus item's name with the cursor resting on another card (new in 0.5.21).
- The minified scripts of 0.5.21. If they don't load, the plain zip has the readable ones.
- The re-roll label on a set with no `++` or `+++` card.
- Restarting in the middle of a match.
- Telling apart items with the same icon based on what you picked earlier.

## Not checked

- Languages other than English.
- HUD sizes other than 2560x1440 at uiscale 1.33.
