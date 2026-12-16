# Mod How It Works

The mod is made of files for Panorama, which is the game's UI system, packed into one vpk. It adds to the Street Brawl item pick screen. A script there reads the cards off the HUD, scores them and draws the ratings. Nothing runs outside the game. This page is for version 0.5.18.

## What 0.5.18 does

- Puts a letter and a sign above each card and highlights the one to take. The one to take is the card with the highest win value.
- Breaks down a card's win value when you hover it, including what a card costs you when it uses up an item you own.
- Shows a gold `RE-ROLL THIS SET` label when you should re-roll. That call comes from what strong players kept and re-rolled. Since 0.5.20 a set with no card marked `++` or `+++` is re-rolled whenever a fresh set is likely to bring a card those players keep more.
- Marks the ability points to buy, in the order that wins the most rounds on your hero.
- Suggests what to imbue.

## What it reads

While you play, the mod reads what's already on your screen through the game's HUD. That's your hero, the enemy heroes, the names on the three cards, the round, how many re-rolls you have, the items you own and your ability points. It doesn't read the game's memory or files, and it won't click or pick anything for you.

It doesn't send anything anywhere. Mods like this can't make web requests, so all the item data comes packed inside the mod.

[Mod What A Script Can Read](Mod-What-A-Script-Can-Read) has the full list of where each of these comes from.

## How it was built

I had [Claude Code](https://claude.com/claude-code) write the code. I came up with how the mod should work, decided what went in and tested it in my own matches. You can see all the changes in the [commit history](https://github.com/Gidntsquia/deadlock-street-brawl-helper/commits/main).

The build also unpacks the finished vpk and fails if it doesn't match the code in the repo.

## Is it fair?

You get the same three cards you'd get without it. The mod helps you pick the way good players already pick, and you could learn all of it yourself by playing enough. Street Brawl is mostly a for-fun mode anyway. I like the mod for trying a hero I've never played, since I don't have to know the right items or ability order yet.

## What is in the vpk

| File | What it is |
| --- | --- |
| `panorama/layout/dashboard.vxml_c` | The menu layout plus one line top left: `SB helper <version> loaded` |
| `panorama/layout/citadel_item_draft_panel.vxml_c` | The draft layout plus the mod's panels (plates, veils, glows, the re-roll plate, one text line, the hover box) and the draft script |
| `panorama/scripts/sb_helper_draft.vjs_c` | The draft script (7.5 MB): the scoring code bundled by esbuild with slimmed data for all 44 heroes, the fitted table, the ability orders, the item pictures and the build model |
| `panorama/layout/tooltips/citadel_tooltip_mod_details.vxml_c`, `popups/popup_sell_max_items.vxml_c`, `hud_quickbuy_entry.vxml_c` | The game's layouts plus the names script |
| `panorama/scripts/sb_helper_names.vjs_c` | Stores each item name the tooltip, sell popup or quickbuy row shows, for owned items the grid icon cannot name |
| `panorama/layout/popups/popup_activated_ability_selection.vxml_c`, `panorama/scripts/sb_helper_imbue.vjs_c` | The imbue picker's layout plus a script that fills the suggested ability's option in the game's ability point colour |
| `panorama/styles/sb_helper.vcss_c` | The stylesheet |

The vpk is 7.5 MB (2.6 MB zipped). Nothing is added to a card and no listener sits on a card.

## One draft, step by step

1. The script checks 4 times a second whether the item pick screen is open. Once it is and the cards start showing, it reads your hero, the enemies, the cards, the round and your items.
2. `callFor` in `src/draft/core/call.ts` turns the card names into items and gives each card a win value. That's how much the card raises your chance to win a round, added up over this round and the ones still to come. It comes from a table fitted to round results of public Street Brawl matches, and it counts your hero, the item, the round, whether the card is enhanced and the enemy heroes.
3. Each card's rating fades in as the card flips. A card whose win value is more than 0.074 for each round left under the best one is out, and its hover box says `Behind on win value`. Among the cards still in, the one to take is the one high-elo players keep most often in that spot (the `Pick value` row of the hover box, 0.00 on the most kept card of the set). It glows in its category's color (orange for weapon, green for vitality, purple for spirit) and the others dim. If the next card still in is kept nearly as often, both are marked and their hover boxes say `Close call with` the other one.
4. If you should re-roll and have one left, you get the gold label and a gold frame on the re-roll button. A second table decides that. It's fitted to what high-elo players kept, and [the re-roll section](#the-re-roll) explains it.
5. The script writes a `SBH draft` line to `console.log` with everything it read and decided.

## The plate

The letter says how good the item is for your hero compared to your hero's other items at this round. An enhanced card gets the same letter as the normal item.

| Letter | Place among your hero's items |
| --- | --- |
| `S` | top 10% |
| `A` | next 20% |
| `B` | next 40% |
| `C` | next 20% |
| `D` | last 10% |
| `?` | the card was not matched, or the table does not hold the item |

The sign is how good the card is in this draft. It's the card's win value for each round left, set against where every hero's cards fall in the table.

| Sign | Win value a round |
| --- | --- |
| `−` | the lowest 10% |
| `~` | the next 20% |
| `+` | the middle 40% |
| `++` | the next 20% |
| `+++` | the top 10% |
| `?` | no win value |

## The card's hover box

The numbers are in logits of round-win chance, at 2 decimals. Near an even round, 0.10 is about 2.5 points of win chance.

| Row | What's in it |
| --- | --- |
| `Win value` | the card's total, the number the pick goes by |
| `On this hero` | how the item does on your hero in particular |
| `Rounds left` | how the item does on any hero in this round and the later ones, plus the enhanced part and the enemy heroes |
| `Uses up` | only on a card built from an item you own: the value of the item you lose |
| `Bonus` | only on such a card: the value of the free item you get back, the named one when the game shows it and the average free item of that tier when it doesn't |

Later rounds count less the fewer matches get that far, so the `Rounds left` row is weighted by how many matches at your round reach each later round.

## The re-roll

The mod uses the game's own rules for what cards can show up. `npm run extract` pulls them from your game files into `data/draw-rules.json`, including how likely rare and enhanced cards are, how often each item shows up and how much enemy heroes pull in their counters. A re-roll gives you three new cards with the same rarity and enhanced slots, and it won't give you the ones you're replacing or items you own.

Whether to re-roll is decided by a second table, fitted to what high-elo players kept from the sets they were dealt. The mod deals 600 pretend re-rolls and works out how much better the best card of a fresh set would be than your best card now, on that table's scale. That's the pick gain. It calls a re-roll when the pick gain is above the keep value, which is how much those players' own choices say a re-roll is worth holding on to at that round and set. On the third set there's nothing left to save it for, so the keep value is 0. With two re-rolls it's 0 on the second set too. One exception: if your best card is already marked `++` or `+++`, the mod never tells you to re-roll it away, even when the pick gain is above the keep value. And the other way round, new in 0.5.20: if none of the three cards is marked `++` or `+++`, the mod doesn't save the re-roll for later. It calls a re-roll as soon as the pick gain is above 0, and the box shows 0 as the keep value.

The hover box on the `RE-ROLL THIS SET` label has seven lines.

| Line | What it is |
| --- | --- |
| `Win value, as on the cards` | the heading, a reminder that the next three lines use the same numbers as the cards |
| `Best card now` | the win value of the card to take |
| `Expected best after a re-roll` | the average best win value over the 600 pretend re-rolls |
| `Gain` | expected best minus best now, so it can be negative |
| `Better card: n%` | how often a re-roll brings a card with a higher win value |
| `Strong players' pick gain` | the pick gain described above |
| `Re-roll when that is above` | the keep value for this round and set, or 0 when no card of the set is marked `++` or `+++` |

The same set of cards always gives the same numbers. If the mod has no pick table it never calls a re-roll, and the box stops after `Better card`. If it can't read one card, it picks the better of the two it did read. If it has no win table, or it can read only one card, it falls back to the older rule score for the pick.

## Ability points

The mod marks the ability points you have to spend this round (you get 6, 6, 5, 5 and 10) using the most common order high-elo players use on your hero. The marks stay until you buy them. If you buy something out of order, it skips that and keeps going. `npm run abilities` is what works out the orders.

I checked this against 31,611 later matches. Players bought exactly the marked points in 37.1% of rounds. The older way, from before 0.5.13, got 53.3%, but I kept the fixed order since it gives you one plan for the whole match.

## What else it draws

- Enhanced cards have `Enhanced` at the end of their rating.
- Imbue items show `Imbue: <n> <ability>`, which is the ability that item wins the most on for your hero. It's also highlighted in the ability picker.
- Some cards use up an item you own and give you another one, shown as a small picture. The mod opens that picture's tooltip behind the scenes to get the name. Until then it uses the average of what it could be.
- If it can't tell what hero you're on, it says `Hero not read` and shows no ratings.
- If it can't match a card to an item, that card gets a grey `?`, the pick is made between the other two, and it won't call a re-roll.

## How owned items are named

Your inventory only shows icons, so the mod tries a few things to name each one.

1. A card you picked earlier that fits the icon.
2. The icon's type, tier and whether it's active, compared against a table made from the game's `abilities.vdata`.
3. If more than one item fits, the icon's own localized name.
4. A name that showed up in a tooltip, the sell popup or quickbuy during this match.

There are 20 items that share icons. If none of these work for one, the advice uses the rest of your items and asks you to hover it.

## How the picks are measured

Replays record the three cards each player saw and which one they took. `npm run drafts:fetch` collects those from high-elo Street Brawl matches using deadlock-api. High elo here means a badge of 70 or higher, or a 55% or better Street Brawl win rate over at least 100 games, plus at least 10 games on the hero.

The model is fitted on the older matches and tested on newer ones it never saw. `npm run yardstick` checks how often each way of scoring ranks the card the player took first.

| Scorer | Test sets (12,038) | Fresh sets (6,181) |
| --- | --- | --- |
| A random card | 34.7% | 34.8% |
| The rule score alone | 58.8% | 59.5% |
| The shipped model | 70.3% | 71.4% |

The fresh sets are from matches played after the test sets were picked.

## The data and the build

`npm run build` takes the Street Brawl match data in `vendor/app/public/data` (from [deadlock-api.com](https://deadlock-api.com)) and cuts it down to what the mod needs. Valve's resource compiler wouldn't run on the build machine, so the repo writes the compiled files itself by adding to a copy of the layouts from your game. None of Valve's files are in the repo.

## The log and the report

The mod writes lines starting with `SBH` to `console.log` for things like drafts, picks, re-rolls and hovers. I'm keeping them until the full release. Since 0.5.14, a `draft` line has the re-roll box's `best` and `expected` on the same scale as the cards, the number of `deals`, and the rule's versions as `poolBest` and `poolExpected`.

- `npm run log:watch` follows the log while you play.
- `npm run report` replays each draft using the version that logged it and writes `REPORT.md`.
- `npx tsx scripts/boxes-page.ts <saved log>` draws all the hover boxes and checks that `Best card now` matches the suggested card.
