# Mod How It Works

The mod is a set of Panorama files (the game's own UI system) packed into one vpk. It adds scripts and a few panels to the Street
Brawl draft screen. The draft script reads the draft from the HUD, scores the three cards and draws the result. There is no program
outside the game and no network request. This page describes version 0.5.14.

## What 0.5.14 does

- Draws a plate above each card with a tier letter for the item on your hero and a sign for the card's score in this draft, and
  marks the card to take.
- Shows three rows that sum to the card's score when you hover a plate.
- Calls a re-roll with a gold `RE-ROLL THIS SET` plate. Its hover box is on the same scale as the cards (new in 0.5.14).
- Marks the ability points to buy this round, in the order high-elo players on your hero most often buy them.
- Names the ability for an imbue item and counts a card's bonus item in its score.

## What it reads

From the game's HUD the mod reads your hero, the enemy heroes, the three card names with their enhanced marks, the round, the
choice, the re-roll count, your owned items and your ability points. [Mod What A Script Can Read](Mod-What-A-Script-Can-Read) lists
each panel. It reads no memory and no game files while you play, and it never clicks or picks for you.

It makes no network call and sends nothing. The game's script engine has no web request for a mod to use, and all the data the mod
needs is packed inside the vpk.

## How it was built

[Claude Code](https://claude.com/claude-code) wrote the code. I designed the mod, tested it in my own matches and decided what it
does. Every change is in the [commit history](https://github.com/Gidntsquia/deadlock-street-brawl-helper/commits/main). The build
decompiles the finished vpk and stops unless the layouts, the stylesheet and the scripts come back equal to the sources in the repo.

## Fair play

The mod gives you no better cards than the game deals. It helps you choose among the three you were offered the way a skilled player
already does from experience, and anyone can learn the same choices by playing. Street Brawl is a for-fun mode, and the mod is most
useful when you try a hero you've never played and don't know its items or ability order yet.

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

1. While the draft panel is hidden the script reads one thing, whether the panel is shown, 4 times a second. When the panel shows
   and the first card has landed it reads the hero, the four enemy heroes, the three card names with their enhanced marks, the
   round, the choice, the re-roll count and the owned item grid.
2. `callFor` in `src/draft/core.ts` matches each card name to an item and scores the set twice. The rule score comes from match
   data: the item's tier, its win rate and pick rate on your hero, your items, the enemy team and the Build fit model (see
   [Street Brawl Advisor](Street-Brawl-Advisor)). The model score comes from a table fitted on the cards high-elo players kept
   (see How the picks are measured below). The model score orders the cards; the rule score decides the re-roll.
3. Each card's plate fades in as that card finishes its reveal. The card to take glows in its category's colour (orange weapon,
   green vitality, purple spirit) and the other two dim. When the second card is within 0.10 of the first and no re-roll is
   called, both are marked and each hover box says `Close call with` the other card.
4. If a re-roll is the better call and the game's label says one is left, a gold `RE-ROLL THIS SET` plate and a gold frame go on
   the re-roll button, and all three cards dim.
5. A line with `SBH draft` goes to the game's `console.log` with the full input and the call.

## The plate

The letter is the item's place among your hero's items, by the part of the model score that is the same for that item on that hero
in every draft. An enhanced card shows its plain item's letter.

| Letter | Place among your hero's items |
| --- | --- |
| `S` | top 10% |
| `A` | next 20% |
| `B` | next 40% |
| `C` | next 20% |
| `D` | last 10% |
| `-` | the high-elo data does not hold the item |
| `?` | the card was not matched, or no model |

The sign is the card's model score in this draft:

| Sign | Model score |
| --- | --- |
| `−` | under -1.5 |
| `~` | -1.5 to under 0 |
| `+` | 0 to under 1 |
| `++` | 1 to under 2.5 |
| `+++` | 2.5 or more |
| `?` | no model score |

## The card's hover box

Three rows, always all three, that sum to the model score to the cent:

| Row | What it adds up |
| --- | --- |
| `Base item value` | the item on your hero, the round and the card's cost |
| `Context` | the Build fit model, the items you own and the enemy team |
| `Extra` | the enhanced copy and the bonus item; `0.00` on a plain card |

When the card to take has a lower letter than the card beside it, `Context` and `Extra` show what made up the gap. That happens in
about 14% of sets.

## The re-roll

The re-roll is worked out on the game's own draw. `npm run extract` reads it from the game's `generic_data.vdata_c` and
`heroes.vdata_c` into `data/draw-rules.json` (numbers and ids only): the tier of each slot per round and set, the chance of a rare or
enhanced card, each item's draw weight, and the weight an enemy hero puts on the items that counter it. A re-roll deals three new
cards. Each slot keeps its rarity and its enhanced state, and the three cards it replaces and your items are never dealt.

The call comes from the rule score. The mod goes through the ways the re-roll can come out and calls a re-roll when over half of
them bring a better best card and the gain beats what keeping the re-roll is worth on the round's later sets.

The hover box on the `RE-ROLL THIS SET` plate has six lines:

| Line | What it is |
| --- | --- |
| `Model score, as on the cards` | the heading: the next three lines are on the scale of the cards' hover boxes |
| `Best card now` | the model score of the card to take, equal to the sum of that card's three rows |
| `Expected best after a re-roll` | the average, over 600 dealt re-rolls, of the best card's model score in each dealt set |
| `Gain` | the second less the first, with its sign |
| `Keeping it for later sets` | what the re-roll is worth if kept, in the rule's own points |
| `Better card: n%` | how often a re-roll brings a better card by the rule score |

Before 0.5.14 the first three numbers were the rule's points under the heading `Re-roll points`, so `Best card now` did not match
any card's hover box. Now each dealt set is scored the way the set on screen is. The picks are the same as in 0.5.13: the card to
take, the close calls and the re-roll calls did not change on any test set. Since the call comes from the rule score and the box
shows the model score, the gain in the box can be small or below zero on a set where a re-roll is called.

The deals are seeded by the round, the choice and the cards, so the same set always shows the same numbers. With no fitted table
the box has three lines: the rule's gain, the keeping value and the chance.

## Ability points

Every ability point the game has handed you by this round (6, 6, 5, 5 and 10 per round) is marked on the ability bar in your hero's
most common high-elo order, and the marks stay after the draft closes until you buy them. `npm run abilities` counts the orders
from high-elo player-matches that bought all 12 points. In a match the mod walks the order from what you already own, so points
bought out of order are skipped.

Checked on 31,611 later matches the orders were not counted from: the marks were the points bought in 37.1% of player-rounds. The
build model's marking, used before 0.5.13, reached 53.3%. The fixed order is shipped because it shows one known order from start
to end.

## What else it draws

- An enhanced card's plate ends with `Enhanced`.
- An imbue item's plate ends with `Imbue: <n> <ability>`: the ability the item won most on for this hero. In the ability picker
  that option is filled in the game's ability point colour.
- A card with a bonus item picture uses up an item you own and gives another item. A script cannot read the picture, so the mod
  asks the game to open that picture's own tooltip, unseen and without your mouse, and reads the item's name from it. Until the
  name is read the score uses the average of the items it can be.
- `Hero not read` under the cards, and no plates, when the top bar gives no hero.
- A card whose name matches no item gets a grey `?` plate, and no re-roll is called on that set.

## How owned items are named

The item grid shows icons with no names. Each filled slot is named by, in this order:

1. A card you picked this match that fits the icon.
2. Its icon class, slot type, tier and active mark, looked up in a table built at build time from the game's own `abilities.vdata`.
3. With two or more candidates, the icon's own localized name.
4. A name the tooltip, sell popup or quickbuy row showed this match.

20 items in 8 groups share an icon class. When none of the four routes names a slot, advice runs on the named items and an amber
line asks you to hover the item in the grid.

## How the picks are measured

A replay holds every set of three cards each player saw and which card he kept. `npm run drafts:fetch` reads the replays of
high-elo Street Brawl matches through the deadlock-api demo query. High elo means a badge of 70 or more, or a Street Brawl win rate
of 55% or more over 100 games or more, with 10 or more earlier matches on the hero.

The older matches are the Fit sets, which the model's table is fitted on. The newer ones are the Test sets, which nothing is fitted
on. `npm run yardstick` measures how often each scorer puts the kept card first:

| Scorer | Test sets (12,038) | Fresh sets (6,181) |
| --- | --- | --- |
| A random card | 34.7% | 34.8% |
| The rule score alone | 58.8% | 59.5% |
| The shipped model | 70.3% | 71.4% |

The fresh sets come from matches played after the Test sets were frozen.

## The data and the build

`npm run build` reads the match data in `vendor/app/public/data` (Street Brawl matches from
[deadlock-api.com](https://deadlock-api.com)) and slims it to what the scoring reads. Valve's resource compiler could not be run on
the build machine, so the repo writes the compiled files itself: the mod's nodes go into a copy of the game's own compiled layout,
taken from your install by `npm run extract`. Nothing of Valve's is stored in the repo.

## The log and the report

The scripts print `SBH <kind>` lines to `console.log`, among them `start`, `draft`, `pick`, `reroll`, `hover`, `pips`, `ability`,
`imbue`, `name` and `perf`. They stay in until the full release. From 0.5.14 a `draft` line carries the re-roll box's `best` and
`expected` on the cards' scale, the number of `deals`, and the rule's two numbers as `poolBest` and `poolExpected`.

- `npm run log:watch` follows `console.log` while the game runs.
- `npm run report` replays every logged draft under the rules of the version that logged it and writes `REPORT.md`.
- `npx tsx scripts/boxes-page.ts <saved log>` draws every logged draft's hover boxes and checks that `Best card now` equals the
  suggested card's total.
