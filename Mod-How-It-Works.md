# Mod How It Works

The mod is a set of Panorama files (the game's own UI system) packed into one vpk. It adds a script and a few panels to the Street Brawl
draft screen. The script reads the draft from the HUD, runs the same scoring engine as the Electron app, and draws the result. There is no
program outside the game and no network request.

## What is in the vpk

| File | What it is |
| --- | --- |
| `panorama/layout/dashboard.vxml_c` | The menu layout plus one line top left: `SB helper <version> loaded` |
| `panorama/layout/citadel_item_draft_panel.vxml_c` | The draft layout plus the mod's panels (plates, veils, rings, the re-roll plate, one text line, the hover box) and the draft script |
| `panorama/scripts/sb_helper_draft.vjs_c` | The draft script (6.4 MB): the app's `adviseDraft`, `breakdownRows` and ability order, bundled by esbuild with slimmed data for all 44 heroes |
| `panorama/layout/tooltips/citadel_tooltip_mod_details.vxml_c`, `popups/popup_sell_max_items.vxml_c`, `hud_quickbuy_entry.vxml_c` | The game's layouts plus the names script |
| `panorama/scripts/sb_helper_names.vjs_c` | Stores each item name the tooltip, sell popup or quickbuy row shows, for owned items the grid icon cannot name |
| `panorama/layout/popups/popup_activated_ability_selection.vxml_c`, `panorama/scripts/sb_helper_imbue.vjs_c` | The imbue picker's layout plus a script that fills the suggested ability's option teal |
| `panorama/styles/sb_helper.vcss_c` | The stylesheet |

The vpk is 6.4 MB (1.9 MB zipped). Nothing is added to a card and no listener sits on a card.

## One draft, step by step

1. The script polls the draft panel. When all three cards have landed it reads the hero, the four enemy heroes, the three card names with
   their enhanced marks, the round, the choice, the re-roll count and the owned item grid. See [Mod What A Script Can Read](Mod-What-A-Script-Can-Read).
2. `callFor` in `src/draft/core.ts` matches each card name to an item and calls the engine (`adviseDraft`, the same code as the app; see
   [Street Brawl Advisor](Street-Brawl-Advisor) for the scoring). The engine runs in 14 to 70 ms in the game.
3. The plates are drawn above the cards together with the third card: a tier letter and `Score: <n>`. The card to take gets a teal plate
   and a teal circle. The others are grey, dimmed and veiled.
4. If a re-roll is the better call and the game's label says one is left, a teal `RE-ROLL` plate goes above the re-roll button and all
   three cards go grey.
5. Hovering a plate shows the rows that add up to its score.
6. A line with `SBH draft` goes to the game's `console.log` with the full input and the call.

## What else it draws

- An enhanced card's plate ends with `Enhanced +n`.
- An imbue item's plate ends with `Imbue: <n> <ability>`: the ability the item won most on for this hero, among abilities with 200 or
  more matches (`data/imbue.json`, made by `npm run fetch-imbue`). With none at 200 it is the most played one. In the ability picker
  that option is filled teal.
- On the ability bar, each point the standard order buys this round is filled teal. The mark goes once the point is bought.
- A card with a bonus item picture uses up an item you own and gives another item of that item's tier. The plate score then counts the
  bonus item and subtracts the used-up item, with a `Bonus +n` or `Bonus -n` cell and `Bonus` and `Replaces` rows in the hover box. The
  bonus picture has no name a script can read, so it counts as the average of the items it can be.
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

The script prints `SBH <kind>` lines to `console.log`: `start`, `draft`, `pick`, `slot`, `pips`, `imbue`, `resume`, `reroll`, `hover`,
`name`, `error`. These stay in until the full release.

- `npm run log:watch` follows `console.log` while the game runs and keeps the mod's lines across game restarts.
- `npm run report` runs the engine on the whole data for every logged draft and writes `REPORT.md` and up to 10 phone-sized screens in
  `report/`, starting with `Drafts: N of M same as app`.
- `npm run pictures` cuts two pictures per draft from an OBS recording of the match: the frame with the mod's plates, and the same frame
  with the app's plates drawn over it.
