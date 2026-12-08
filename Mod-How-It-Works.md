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
   popularity term weighs 0.5 (the app: 1.0), so a popular item no longer beats a better one on pick rate alone. From 0.5.1 the
   popularity that neither wins nor the hero's kit back is taken off as its own row (see [Tier List](Tier-List)).
3. Build fit: a small model per hero, trained on the ordered picks of winning players since 2026-11-26, rates how likely each card is to
   be the next pick given what you picked this match, in order. The three ratings are made shares of 1 and times 0.5, and added to the
   scores as a `Build fit +n` row.
4. Each card's plate fades in over 0.3 s as that card finishes its reveal (at about 0.6, 1.0 and 1.4 s, later for a rare or legendary
   card): a tier letter and `Score: <n>` in the game's oracle and block fonts. The card to take glows in its category's colour (orange
   weapon, green vitality, purple spirit) and its plate tilts like the game's rare tag. The other two are dimmed.
5. If a re-roll is the better call and the game's label says one is left, a gold `RE-ROLL` plate and glow go on the re-roll button with
   the third card, and all three cards dim.
6. Hovering a plate shows the rows that add up to its score.
7. A line with `SBH draft` goes to the game's `console.log` with the full input and the call.

## What else it draws

- An enhanced card's plate ends with `Enhanced +n`.
- An imbue item's plate ends with `Imbue: <n> <ability>`: the ability the item won most on for this hero, among abilities with 200 or
  more matches (`data/imbue.json`, made by `npm run fetch-imbue`). With none at 200 it is the most played one. In the ability picker
  that option is filled in the game's ability point colour.
- On the ability bar, the points to buy now are filled in the game's ability point colour. Only points the game shows as buyable are
  marked: as many as the hero's order owes by this round, less the points you already bought in any order, taken in the hero's order
  with bought points skipped. When the build model was trained with ability points, the buyable point it rates highest goes first. The
  mark goes once the point is bought, and each point bought is logged as `SBH ability`.
- A card with a bonus item picture uses up an item you own and gives another item of that item's tier. The script reads the picture's
  file (`GetImage`, `src`, `defaultsrc` or the background image) and matches it to the item that uses that picture in the game's
  `abilities.vdata`. The hover box then shows `Bonus <item> +n` and `Uses up <item> -n`, and the plate score counts both. When no file
  reads, the bonus counts as the average of the items it can be, and the log carries everything the script could read of the picture.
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
`resume`, `reroll`, `hover`, `perf`, `name`, `error`. These stay in until the full release.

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
