# Mod Confirmed In Game

What has been seen working in a real match, what a match's log shows, and what has only been built. The mod is at 0.5.14. Times are
US Eastern.

## What 0.5.14 does

- Grades each of the three cards with a tier letter for your hero and a sign for its score, and marks the card to take.
- Shows three rows that sum to the card's score when you hover a plate.
- Calls a re-roll with a gold plate, and its hover box gives the best card now, the expected best after a re-roll and the gain on
  the cards' own scale (new in 0.5.14).
- Marks the ability points to buy each round and names the ability for an imbue item.

## Seen working

| What | Match | What was seen |
| --- | --- | --- |
| Every read in [Mod What A Script Can Read](Mod-What-A-Script-Can-Read) | 2026-12-07 11:06 AM, probe 0.2.0, Shiv | 23 drafts, 12 picks, no crash |
| Plates on every draft | 2026-12-07 4:06 PM, mod 0.4.0 | 39 of 39 logged drafts gave the same call and scores as the app's engine on the whole data |
| Plates land with the third card | 2026-12-07 4:06 PM | 24 to 78 ms from the third card's reveal to the plates |
| Owned items named | 2026-12-07 4:06 PM | 21 of 21 grid slots |
| Re-roll plate | 2026-12-07 4:06 PM | Shown on 2 drafts, above the re-roll button |
| Hover box | 2026-12-07 4:06 PM | The rows show and add up to the score |
| `Imbue:` cell | 2026-12-07 4:06 PM | Shown on the plate; the 9 match counts and win rates in the report equal `data/imbue.json` |
| Unnamed owned item line | 2026-12-07 3:08 PM | Battle Vest in the grid, three candidates. Advice went on with the other items |

## What the log of the 2026-12-12 8:33 PM match shows (mod 0.5.13, Solomon)

The log is the mod's own `SBH` lines in the game's `console.log`. It records what the script did, which is less than a person
watching the screen.

| What | What the log holds |
| --- | --- |
| Drafts | 18 sets of cards, 15 picks, no script error |
| Re-roll calls | 9 `SBH reroll` lines |
| Re-roll plate's hover box | Opened 6 times, 6 lines each time |
| Ability marks | The marked points were the points bought in 5 of 5 rounds (12 points) |
| Imbue picker | The suggested ability's option was filled when the picker opened for Ballistic Enchantment |
| Bonus item | Named from the game's tooltip with no mouse (Headshot Booster, read in 139 ms) |

## Built, not yet played

- 0.5.14's re-roll box on the cards' scale. Replaying the 8:33 PM log gives 38 boxes, and `Best card now` equals the suggested
  card's hover total on all 38. Working it out added at most 84 ms to a draft in the replay; the time in the game is not measured yet.
- A restart in the middle of a match: the plates on the next draft, and owned items named after the reload.
- Naming look-alike owned items from the cards picked this match.

## Not checked

- Any client language other than English.
- Any HUD size other than 2560x1440 at uiscale 1.33.

## What it reads

From the game's HUD the mod reads your hero, the enemy heroes, the three card names, the round, the re-roll count, your owned items and
your ability points. It reads no memory and no game files while you play, and it never clicks or picks for you.

It makes no network call and sends nothing. The game's script engine has no web request for a mod to use, and all the data the mod
needs is packed inside the vpk.

## How it was built

[Claude Code](https://claude.com/claude-code) wrote the code. I designed the mod, tested it in my own matches and decided what it
does. Every change is in the [commit history](https://github.com/Gidntsquia/deadlock-street-brawl-helper/commits/main).

## Fair play

The mod gives you no better cards than the game deals. It helps you choose among the three you were offered the way a skilled player
already does from experience, and anyone can learn the same choices by playing. Street Brawl is a for-fun mode, and the mod is most
useful when you try a hero you've never played and don't know its items or ability order yet.
