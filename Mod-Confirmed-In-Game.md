# Mod Confirmed In Game

This page keeps track of what has been seen working in matches. The mod is on version 0.5.14. Times are US Eastern.

## What 0.5.14 does

- Rates the three cards and highlights the one to take.
- Breaks down a card's score when you hover it.
- Tells you when to re-roll. The hover box for that now uses the same scores as the cards (new in 0.5.14).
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

## Not tried in a match yet

- The new 0.5.14 re-roll box. I replayed the 8:33 PM log with it, and on all 38 boxes `Best card now` matched the suggested card. It added up to 84 ms per draft there, but I don't know the number in game.
- Restarting in the middle of a match.
- Telling apart items with the same icon based on what you picked earlier.

## Not checked

- Languages other than English.
- HUD sizes other than 2560x1440 at uiscale 1.33.

## What it reads

While you play, the mod reads what's already on your screen through the game's HUD. That's your hero, the enemy heroes, the names on the three cards, the round, how many re-rolls you have, the items you own and your ability points. It doesn't read the game's memory or files, and it won't click or pick anything for you.

It doesn't send anything anywhere. Mods like this can't make web requests, so all the item data comes packed inside the mod.

## How it was built

I had [Claude Code](https://claude.com/claude-code) write the code. I came up with how the mod should work, decided what went in and tested it in my own matches. You can see all the changes in the [commit history](https://github.com/Gidntsquia/deadlock-street-brawl-helper/commits/main).

## Is it fair?

You get the same three cards you'd get without it. The mod helps you pick the way good players already pick, and you could learn all of it yourself by playing enough. Street Brawl is mostly a for-fun mode anyway. I like the mod for trying a hero I've never played, since I don't have to know the right items or ability order yet.
