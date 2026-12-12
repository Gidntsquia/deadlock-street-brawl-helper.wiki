# Mod How It Works

The mod is a set of Panorama files (the game's own UI system) packed into one vpk. It adds a script and a few panels to the Street Brawl
draft screen. The script reads the draft from the HUD, runs the same scoring engine as the Electron app, and draws the result. There is no
program outside the game and no network request.

## What is in the vpk

| File | What it is |
| --- | --- |
| `panorama/layout/dashboard.vxml_c` | The menu layout plus one line top left: `SB helper <version> loaded` |
| `panorama/layout/citadel_item_draft_panel.vxml_c` | The draft layout plus the mod's panels (plates, veils, glows, the re-roll plate, one text line, the hover box) and the draft script |
| `panorama/scripts/sb_helper_draft.vjs_c` | The draft script (6.4 MB): the app's `adviseDraft`, `breakdownRows` and ability order, bundled by esbuild with slimmed data for all 44 heroes, the item pictures and the build model |
| `panorama/layout/tooltips/citadel_tooltip_mod_details.vxml_c`, `popups/popup_sell_max_items.vxml_c`, `hud_quickbuy_entry.vxml_c` | The game's layouts plus the names script |
| `panorama/scripts/sb_helper_names.vjs_c` | Stores each item name the tooltip, sell popup or quickbuy row shows, for owned items the grid icon cannot name |
| `panorama/layout/popups/popup_activated_ability_selection.vxml_c`, `panorama/scripts/sb_helper_imbue.vjs_c` | The imbue picker's layout plus a script that fills the suggested ability's option in the game's ability point colour |
| `panorama/styles/sb_helper.vcss_c` | The stylesheet |

The vpk is 6.4 MB (1.9 MB zipped). Nothing is added to a card and no listener sits on a card.

## One draft, step by step

1. While the draft panel is hidden the script reads one thing, whether the panel is shown, 4 times a second, and nothing else. When
   the panel shows it polls it, and when the first card has landed it reads the hero, the four enemy heroes, the three card names with
   their enhanced marks, the round, the choice, the re-roll count and the owned item grid. See [Mod What A Script Can Read](Mod-What-A-Script-Can-Read).
2. `callFor` in `src/draft/core.ts` matches each card name to an item and calls the engine (`adviseDraft`, the same code as the app; see
   [Street Brawl Advisor](Street-Brawl-Advisor) for the scoring). The engine runs in 14 to 70 ms in the game. In the mod the
   popularity term weighs 0.2 (0.5 in 0.5.0 and 0.5.1; the app: 1.0), so a popular item no longer beats a better one on pick rate alone. From 0.5.1 the
   popularity that neither wins nor the hero's kit back is taken off as its own row (see [Tier List](Tier-List)).
3. Build fit: a small model per hero, trained on the ordered picks of winning players since 2026-11-26, rates how likely each card is to
   be the next pick given what you picked this match, in order. The three ratings are made shares of 1 and times 0.5, and added to the
   scores as a `Build fit +n` row.
4. Each card's plate fades in over 0.3 s as that card finishes its reveal (at about 0.6, 1.0 and 1.4 s, later for a rare or legendary
   card): a tier letter (from 0.5.12 the item's letter on your hero, see Hero letter below; before that the all-hero grade) and, from 0.5.11, a sign for the model score (before 0.5.11, `Score: <n>`) in the game's oracle and block fonts. The card to take glows in its category's colour (orange
   weapon, green vitality, purple spirit) and its plate tilts like the game's rare tag. The other two are dimmed.
5. If a re-roll is the better call and the game's label says one is left, a gold `RE-ROLL` plate and glow go on the re-roll button with
   the third card, and all three cards dim.
6. Hovering a plate shows the rows that add up to its score. Under the win-rate row it says `<n> matches on <hero>`: how many matches
   that rate rests on. From 0.5.8 that row reads `Wins above <hero> average` or `Wins below <hero> average`. From 0.5.11 the box
   shows the model score and its rows instead (see Signs and model rows below).
7. A line with `SBH draft` goes to the game's `console.log` with the full input and the call.

## Wins below the hero's average (0.5.7)

An item that wins less than the hero's average item loses points for it: 10 score points per point of win rate under that average,
with no pick-share multiplier. The hover row reads `Wins below <hero> average -n`. An item at or above the average keeps the win-rate
row it had before.

The rate is not the raw one. It is `(wins + 500 x prior) / (matches + 500)`, where the prior is the hero's average item rate plus how
far the item sits from the average item over all heroes. An item with 150 matches on a hero is mostly its prior; one with 6,000 is
mostly its own rate. The tier term is unchanged, and there is no floor under a score.

The re-roll rule is the same as before (re-roll when a fresh draw's expected best card beats this set's best by more than holding the
re-roll is worth), but both sides now use these scores.

The case it was built for: Solomon, round 5, Siphon Bullets, Witchmail and an enhanced Vampiric Burst. 0.5.6 called Vampiric Burst
(3.35 to Witchmail's 3.31). Vampiric Burst wins 47.8% of 689 Solomon matches against a hero average of 54.0%, and 0.5.7 scores it 2.97
to Witchmail's 3.08.

## Close calls (0.5.7)

When no re-roll is called and the second card is within 0.10 of the first, both get the ring and the filled plate and only the third
dims. Each of the two hover boxes ends with `Close call with <other card>`. The report counts a pick of either card as following the
call.

## The re-roll on the game's own draw (0.5.8)

Up to 0.5.7 the re-roll ran on guessed odds: a fixed weight for a legendary card and a guessed share of rare slots (4 in 27 and 3 in
27). From 0.5.8 it runs on the game's own draw. `npm run extract` reads it from the game's `generic_data.vdata_c` and `heroes.vdata_c`
into `data/draw-rules.json` (numbers and ids only), and nothing is guessed:

- per round and set, the tier of a normal card and of a rare card, and the chance that a card is rare or enhanced;
- each item's draw weight, and the weight an enemy hero puts on the items that counter it;
- for tiers 1 to 4, the shares of the Good bucket (items the hero picks often) and the Normal bucket.

A re-roll deals three new cards. Each slot keeps its rarity and its enhanced state, the three cards it replaces, your items and items of
weight 0 are never dealt, and the three cards differ. The mod goes through every way the re-roll can come out and scores each card as it
scores the set, then works out:

- the chance that the re-roll's best card beats this set's best;
- the gain: the re-roll's expected best card minus this set's best;
- the hold value: what keeping the re-roll is worth on the round's later sets (0 on the last set).

It calls a re-roll when the chance is over half and the gain is above the hold value. Every hover box shows
`Better card on a re-roll: n%`, and the `SBH draft` line carries the chance, the gain and the hold value.

Two things the game's files do not settle: they give tier 5 no Good threshold, so tier 5 is drawn by item weight with no Good and
Normal split; and the logs do not show whether a re-roll keeps a slot's bucket, so a redrawn slot of tiers 1 to 4 draws its bucket
again by the tier's shares.

The case it was built for: draft 15 of the Solomon match, Prism Blast 3.82, Mercurial Magnum 2.87 and Vortex Web 2.64 with one re-roll
left. 0.5.7 called a re-roll there. With 0.5.7's scores on the game's draw, half of re-rolls bring a better best card, the gain is 0.12
against a hold value of 0.21, and the call is take Prism Blast.

With 0.5.8's scores (next section) the same set reads re-roll: Prism Blast wins 46.87% of 975 Solomon matches, under Solomon's average
item, so its win row is -1.47 and it scores 2.84 (Mercurial Magnum 1.98, Vortex Web 1.89); 73% of re-rolls bring a better best card,
and the gain is 0.94 against a hold value of 0.44. That is the match data speaking, not a rule about this card: no rule names a hero
or an item.

## Wins above and below the hero's average (0.5.8)

From 0.5.8 the win row counts on both sides of the hero's average item: 0.3 score points per point of win rate over or under that
average, with no pick-share multiplier. The hover row reads `Wins above <hero> average +n` or `Wins below <hero> average -n`. The rate
is shrunk as in 0.5.7, with 500 matches of prior. Tier stays 1.0 per tier and popularity 0.2.

How it was picked. Three approaches were built on their own branches and scored on matches they were not built from:

- A (`approach-a`): the win row above, with a grid of weight per point, K and popularity.
- B (`approach-b`): a ridge logistic regression of a player's win on his hero and, per item held, an item effect and a hero-item
  effect; the card's win row is that effect.
- C (`approach-c`): the weights of the 0.5.7 rows fitted from match results, plus a row for holding two items together.

The merge started from 0.5.7 and kept A's win row; C's row weights and C's pair row were left out. 0.5.8 is 0.5.7 with A's win row.
The numbers that picked it rested on the win rates of all players, beginners on a hero included, and a single match then showed two
calls a good player would not make (drafts 1 and 8 of the 12-09 log). Those numbers are retired; builds are now measured against the
drafts of high-elo players (next section).

The saved logs agree less with 0.5.8 than with 0.5.7 (169 against 211 of 258 choices, 165 against 200 counting the first card of a
close call only). Those matches were played with the earlier builds' advice, so this measures agreement with that advice, not wins.

## How builds are measured: high-elo drafts

A replay holds every set of three cards each player saw, when it opened and closed, and the re-rolls. `npm run drafts:fetch` reads
the replays of 500 Street Brawl matches of 2026-11-29 to 12-06 ET with the most qualifying players, through the deadlock-api demo
query, and writes `build/train/drafts.jsonl.gz`.

- High elo: a badge of 70 or more, or a Street Brawl win rate of 55% or more over 100 games or more.
- Qualifying: high elo, with 10 or more earlier matches on the hero of that match.
- Kept card: the one card of the set found among the player's items in the match data. None or two found leaves it unknown.
- Rerolled: a set followed by a new set at the same choice, with none of its cards among the player's items. A round with more than
  two of those has all its sets unknown.
- Time to pick: from the set's first tick on screen to its last, at 64 ticks a second (the replay carries no tick rate).

`npm run yardstick` takes the sets of qualifying players with a known kept card. The older 70% of matches by id are Fit, the newer
30% Test. On Test it measures each scorer:

- Y1: the share of sets where the scorer puts the kept card first, scored with the player's hero, enemies and items owned at that
  set;
- Y2: the match win rate of the sets where the kept card is the scorer's first card, minus that of the other sets, in points.

The scorers are random, the current build, and the high-elo pick share (how often a card was kept when offered on that hero on Fit,
all heroes pooled under 30 offers). Each number has a match-cluster bootstrap SE. `npm run report` prints the table under
`High-elo drafts`, with Y1 per hero, the re-roll calls against the re-rolls players made, the median time to pick per round, what was
kept when Spirit Burn met Greater Expansion and when Mystic Expansion met Extra Spirit, and drafts 1 and 8 of the 12-09 log.

## Signs and model rows (0.5.11)

From 0.5.9 the cards are ordered by a model fitted on the cards high-elo players kept, and the plate showed its score, which runs
below zero for most cards and did not match the hover rows. 0.5.11 changes what is shown and nothing about the picks: the card to
take, close calls and re-roll calls are 0.5.10's on all 18,219 Test sets.

The plate shows the tier letter (the all-hero grade in 0.5.11, the hero's own letter from 0.5.12) and a sign for the model score:

| Sign | Model score |
| --- | --- |
| `−` | under -1.5 |
| `~` | -1.5 to under 0 |
| `+` | 0 to under 1 |
| `++` | 1 to under 2.5 |
| `+++` | 2.5 or more |
| `?` | no model score |

No number is on the plate. An enhanced card's plate reads `Enhanced`.

The hover box reads, top to bottom:

1. The card's name and sign.
2. `Close call with <card>` and `Better card on a re-roll: n%` when they apply.
3. `Win rate on <Hero>: +2.1% against the average item, 1,240 matches`: the card's win rate on your hero, pulled toward the average
   when matches are few, minus your hero's average item. Under 0.05 it reads `average`.
4. `Kept by high-elo players: n%`: the share the model expects to keep this card from this set.
5. `Model score: n, from the rows below`.
6. The rows, which sum to the model score to the cent. A row at 0.00 is left out.

| Row | What it adds up |
| --- | --- |
| `Item tier` | the card's tier, by round and re-rolls left, and against the best other card |
| `Enhanced` | the enhanced copy; a plain card has no such row |
| `Popularity` | pick rate on your hero |
| `Win rate` | wins above or below your hero's average item |
| `Vs enemy team` | the enemy heroes |
| `With your items` | the items you own |
| `Hero and build fit` | your hero's kit and the Build fit model |
| `High-elo picks on <Hero>` | how often high-elo players kept this card, on your hero and on all heroes |
| `Other` | every other input and the model's constants |

Each row is the model's own term for those inputs, so the rows show what the model weighs: tier and the enhanced copy count as much
as the fitted pick terms. The `SBH draft` log line keeps `scores` and gains `signs` and `model` (the rows as numbers).

## Hero letter (0.5.12)

In 0.5.11 the letter was the all-hero grade of the [Tier List](Tier-List), and the card to take often carried a lower letter than
a card beside it: in 34.9% of the frozen Test sets and 33.9% of the fresh ones. 0.5.12 changes the letter and the hover rows and
nothing about the picks: the card to take, close calls, re-roll calls and model scores are 0.5.11's on all 18,219 Test sets.

The letter is now cut from the hero part of the model score: the part that is the same for one item on one hero in every draft
(the model's term for the item, its term for the item on your hero, and the win rate, pick rate, kit and tier inputs of a plain
card with nothing owned). Your hero's items are ranked by that number, highest first:

| Letter | Place among your hero's items |
| --- | --- |
| `S` | top 10% |
| `A` | next 20% |
| `B` | next 40% |
| `C` | next 20% |
| `D` | last 10% |
| `-` | the high-elo data does not hold the item |
| `?` | the card was not matched, or no model |

An enhanced card shows its plain item's letter. With the new letter the card to take sits below another card's letter in about
14% of sets (14.2% frozen, 13.8% fresh), and the hover box shows why in those.

After `Model score: n, from the rows below` the rows now read:

| Row | What it adds up |
| --- | --- |
| `<Hero> tier <letter>: n` | the number behind the letter, the same in every draft; always shown |
| `Enhanced` | the enhanced copy; a plain card has no such row |
| `Vs enemy team` | the enemy heroes |
| `With your items` | the items you own |
| `Build fit` | the Build fit model |
| `Round and cost` | the card's tier by round and re-rolls left, and against the best other card |
| `Other` | every other input and the model's constants |

The rows still sum to the model score to the cent. The `SBH draft` log line keeps `grades` (the all-hero letters) and gains
`heroGrades` and `heroTier` (the tier row's number for each card).

## Three rows, the re-roll box and the ability order (0.5.13)

0.5.13 picks the same cards as 0.5.10 to 0.5.12. Letters and signs are those of 0.5.12. Three things change.

**The card's hover box has exactly three rows**, and they sum to the model score to the cent:

| Row | What it adds up |
| --- | --- |
| `Base item value` | the 0.5.12 tier row (the item on your hero), `Round and cost` and `Other` |
| `Context` | `Build fit`, `With your items` and `Vs enemy team` |
| `Extra` | the enhanced copy and the bonus item; `0.00` on a plain card |

A card that was not matched, or a draft with no model, keeps the 0.5.12 box. The `SBH draft` line's `model` carries the three
labels. A 0.5.12 log is still replayed with the 0.5.12 rows.

**The RE-ROLL THIS SET plate has a hover box** when a re-roll is called:

| Line | What it is |
| --- | --- |
| `Re-roll points` | the heading: these are the re-roll rule's own points, not the model score |
| `Best card now` | the best card of this set |
| `Expected best after a re-roll` | the average best card over the game's own draw |
| `Gain` | the second less the first |
| `Keeping it for later sets` | what the re-roll is worth if kept for the round's later sets |
| `Better card: n%` | how often a re-roll brings a better card |

The `SBH draft` line gains `best` and `expected`, and `SBH hover` logs the plate as `slot: "reroll"`.

**Ability points are marked in the hero's most common high-elo order.** `npm run abilities` reads every high-elo player-match
of the drafts window (386,888), keeps the ones that bought all 12 points, and groups the purchases by what the points handed
out by each round can buy (6, 12, 17, 22 and 32 in total). The order used most is shipped; ties go to the order with more wins,
then to the lowest slots first. A hero whose leading order has under 30 matches keeps the build model's marking; no hero does
today. In a match the mod walks the order from what you already own, so points bought out of order are skipped. `SBH pips`
logs `order: "high-elo"` or `"model"`.

Checked on the 31,611 later matches the orders were not counted from (110,776 player-rounds): the old model marking named
exactly the points bought in 53.3% of rounds, the fixed order in 37.1%. So the fixed order
matches what players go on to buy less often than the model did. It is shipped because it shows one known order from start to end.

## What else it draws

- An enhanced card's plate ends with `Enhanced` (before 0.5.11, `Enhanced +n`).
- An enhanced card is also compared with the cards beside it by the hero's own match rows: matches with the enhanced copy against
  matches with the other card as offered. Where the enhanced copy wins more, it scores above that card by the gap
  (10 per win-rate point in ten), and the tooltip row reads `Enhanced beats <card> +n (a% to b% wins)`. Without it the tier term had a
  plain card one tier up beat every enhanced card. From 0.5.7 both rates are shrunk: the enhanced copy's rate is pulled toward the
  item's own rate on the hero with a weight of 200 matches, so a copy with few matches moves little, and the 200-match minimum is gone.
- An imbue item's plate ends with `Imbue: <n> <ability>`: the ability the item won most on for this hero, among abilities with 200 or
  more matches (`data/imbue.json`, made by `npm run fetch-imbue`). With none at 200 it is the most played one. In the ability picker
  that option is filled in the game's ability point colour.
- On the ability bar, every point this round's ability points buy is filled in the game's ability point colour, not only the next
  purchase: the budget is what the game has handed out by this round (6, 6, 5, 5 and 10 points), less what you already spent in any order. A tier is marked only
  above one that is bought or marked. From 0.5.13 the order is the hero's most common high-elo order (see below); before that it
  was the build model's. A mark goes once its point is bought, the rest are planned again, and each point bought is logged
  as `SBH ability`.
- A card with a bonus item picture uses up an item you own and gives another item of that item's tier. A script cannot read the
  picture, so the bonus first counts as the average of the items it can be. The mod then asks the game to open that picture's own tooltip, unseen and without your mouse: the
  tooltip names the item, the script reads that name, and the hover box then shows `Bonus <item> +n` and `Uses up <item> -n` with the
  plate score counting both. The log lines are `SBH bonusask` and `SBH bonustip`.
- `Hero not read` under the cards, and no plates, when the top bar gives no hero.
- A card whose name matches no item gets a grey `?` plate, and no re-roll is called on that set.

## How owned items are named

The item grid shows icons with no names. Each filled slot is named by, in this order:

1. A card you picked this match that fits the icon.
2. Its icon class, slot type, tier and active mark, looked up in a table built at build time from the game's own `abilities.vdata`.
3. With two or more candidates, the icon's own localized name.
4. A name the tooltip, sell popup or quickbuy row showed this match.

20 items in 8 groups share an icon class (Weapon Shielding, Spirit Shielding and Battle Vest are one group). When none of the four routes
names a slot, advice runs on the named items and an amber line asks you to hover the item in the grid.

## The data

`npm run build` reads the copies of the app's data in `vendor/app/public/data` (Street Brawl matches from
[deadlock-api.com](https://deadlock-api.com), fetched on the `electron-app` branch with `npm run fetch-data`) and slims them to what the
engine reads: item rows, pair rows, enemy rows and enhanced rows per hero. A test checks that the slim data gives the same call, scores
and tooltip rows as the whole data for 12 random drafts on each of the 44 heroes.

## How it is compiled

Valve's resource compiler could not be run on the build machine, so the repo writes the compiled files itself (`scripts/compile.ts`,
`scripts/kv3.ts`, `scripts/resource.ts`): the mod's nodes go into the layout tree of a copy of the game's own compiled layout, taken from
your install by `npm run extract`. The build then decompiles the finished vpk with Source2Viewer-CLI and stops unless the layouts, the
stylesheet and the scripts come back equal to the sources. Nothing of Valve's is stored in the repo.

## The log, the report and the pictures

The script prints `SBH <kind>` lines to `console.log`: `start`, `draft`, `pick`, `slot`, `pips`, `ability`, `bonusprobe`, `imbue`,
`resume`, `reroll`, `hover`, `perf`, `name`, `panels`, `error`. These stay in until the full release. From 0.5.7 a `draft` line
carries every hover row of every card (`rows`), the other card of a close call (`tie`), and the re-roll's `gain` and `hold` value; a
`pips` line carries the points handed out (`owed`), the points `spent`, the `budget` and each mark's cost (`costs`). If the game's
draft layout no longer gives the mod its panels, nothing is drawn and one `SBH panels` line names what is missing.

- `npm run log:watch` follows `console.log` while the game runs and keeps the mod's lines across game restarts.
- `npm run report` runs the engine on the whole data for every logged draft and writes `REPORT.md` and up to 10 phone-sized screens in
  `report/`, starting with `Drafts: N of M same as app` and `Advised points buyable: n of m`. A log from before 0.5.0 is compared at
  popularity weight 1.0, as that build ran. The report also gives each bonus picture's item (or `not read`), the script's ticks and ms per
  second outside drafts, the build model's top-1 and top-3 agreement on the last 3 days it was not trained on, Infernus's tier-4 items
  ranked at weight 1.0 and 0.5, and a gap list: per hero and tier, items whose advised rank and winners' pick rank are 5 or more places
  apart.
- `npm run pictures` cuts two pictures per draft from an OBS recording of the match: the frame with the mod's plates, and the same frame
  with the app's plates drawn over it, and the frame twice side by side with the 0.4.0 look and the 0.5.0 look drawn over it.

## The build model

`npm run train:fetch` downloads every Street Brawl match since 2026-11-26 with its players' items in order from deadlock-api.com (8
requests at once at most). `npm run train` trains one GRU per hero (16-wide embedding, 32-wide state) on the newest 20,000 winning
player-matches before the last 3 days, scores it on those 3 days, and writes `data/model.json` with int8 weights. The mod runs the model
forward in plain script, in under 5 ms per draft.
