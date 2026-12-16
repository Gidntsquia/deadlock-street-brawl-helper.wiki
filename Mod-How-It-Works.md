# Mod How It Works

The mod is made of files for Panorama, which is the game's UI system, packed into one vpk. It adds to the Street Brawl item pick screen. A script there reads the cards off the HUD, scores them and draws the ratings. Nothing runs outside the game. This page is for version 0.5.14.

## What 0.5.14 does

- Puts a letter and a sign above each card and highlights the one to take.
- Breaks down a card's score when you hover it.
- Shows a gold `RE-ROLL THIS SET` label when you should re-roll. Its hover box uses the same scores as the cards (new in 0.5.14).
- Marks the ability points to buy, in the order high-elo players on your hero usually buy them.
- Suggests what to imbue, and counts bonus items in the score.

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
2. `callFor` in `src/draft/core.ts` turns the card names into items and scores them two ways. The rule score uses match data like win rate and pick rate, your items, the enemy team and a model of your build ([Street Brawl Advisor](Street-Brawl-Advisor) explains it). The model score comes from a table fitted to what high-elo players picked. The model score ranks the cards, and the rule score decides on re-rolls.
3. Each card's rating fades in as the card flips. The one to take glows in its category's color (orange for weapon, green for vitality, purple for spirit) and the others dim. If second place is within 0.10 of first and there's no re-roll call, both are marked and their hover boxes say `Close call with` the other one.
4. If you should re-roll and have one left, you get the gold label and a gold frame on the re-roll button.
5. The script writes a `SBH draft` line to `console.log` with everything it read and decided.

## The plate

The letter says how good the item is for your hero compared to your hero's other items. It's the same every match, and an enhanced card gets the same letter as the normal item.

| Letter | Place among your hero's items |
| --- | --- |
| `S` | top 10% |
| `A` | next 20% |
| `B` | next 40% |
| `C` | next 20% |
| `D` | last 10% |
| `-` | the high-elo data does not hold the item |
| `?` | the card was not matched, or no model |

The sign is how good the card is in this particular draft, based on its model score.

| Sign | Model score |
| --- | --- |
| `−` | under -1.5 |
| `~` | -1.5 to under 0 |
| `+` | 0 to under 1 |
| `++` | 1 to under 2.5 |
| `+++` | 2.5 or more |
| `?` | no model score |

## The card's hover box

There are always three rows, and they add up to the model score.

| Row | What's in it |
| --- | --- |
| `Base item value` | the item on your hero, the round and the card's cost |
| `Context` | your build, the items you own and the enemy team |
| `Extra` | enhanced and bonus items (`0.00` on a normal card) |

About 14% of the time the card to take has a lower letter than one next to it. `Context` and `Extra` are where it made up the difference.

## The re-roll

The mod uses the game's own rules for what cards can show up. `npm run extract` pulls them from your game files into `data/draw-rules.json`, including how likely rare and enhanced cards are, how often each item shows up and how much enemy heroes pull in their counters. A re-roll gives you three new cards with the same rarity and enhanced slots, and it won't give you the ones you're replacing or items you own.

Whether to re-roll is decided by the model score, the same one that's on the cards. The mod calls it when the expected best card after a re-roll beats the best card now by more than a small margin. The margin is 0.25 when it's your last re-roll and 0.05 when you have two, because high-elo players hold on to their last one. Since 0.5.16 a small `Gain` above zero can still be a take.

The hover box on the `RE-ROLL THIS SET` label has six lines.

| Line | What it is |
| --- | --- |
| `Model score, as on the cards` | the heading, a reminder that the next three lines use the same scores as the cards |
| `Best card now` | the score of the card to take (its three rows added up) |
| `Expected best after a re-roll` | the mod deals 600 pretend re-rolls and averages the best score from each |
| `Gain` | expected best minus best now, so it can be negative |
| `Keeping it for later sets` | how much saving the re-roll is worth, in rule score points |
| `Better card: n%` | how often a re-roll brings a better card by the rule score |

Before 0.5.14 the first three numbers came from the rule score, so `Best card now` didn't match any of the cards. That's fixed now, and the picks are the same as in 0.5.13.

The same set of cards always gives the same numbers. If there's no model table, the box only shows the rule's gain, the value of keeping the re-roll and the chance.

## Ability points

The mod marks the ability points you have to spend this round (you get 6, 6, 5, 5 and 10) using the most common order high-elo players use on your hero. The marks stay until you buy them. If you buy something out of order, it skips that and keeps going. `npm run abilities` is what works out the orders.

I checked this against 31,611 later matches. Players bought exactly the marked points in 37.1% of rounds. The older way, from before 0.5.13, got 53.3%, but I kept the fixed order since it gives you one plan for the whole match.

## What else it draws

- Enhanced cards have `Enhanced` at the end of their rating.
- Imbue items show `Imbue: <n> <ability>`, which is the ability that item wins the most on for your hero. It's also highlighted in the ability picker.
- Some cards use up an item you own and give you another one, shown as a small picture. The mod opens that picture's tooltip behind the scenes to get the name. Until then it uses the average of what it could be.
- If it can't tell what hero you're on, it says `Hero not read` and shows no ratings.
- If it can't match a card to an item, that card gets a grey `?` and it won't call a re-roll.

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
