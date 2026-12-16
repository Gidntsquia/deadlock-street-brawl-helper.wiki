# Code Notes: scripts

> What the code directly under `scripts/` (build, report, replay, checks) cannot show: reasons, file formats, where numbers come from.
> The code carries no comments. Add or change an entry here in the same change as the code it is about.
> Entry form: file, symbol, fact. Other pages: Code-Notes-src, Code-Notes-scripts-train, Code-Notes-tests.

## Constraints

- `main.ts` `rawDir`: the CSDK resource compiler could not be run on this machine (wiki page Mod-How-It-Works), so this repo writes the compiled files itself: its nodes go into the layout tree of a copy of the game's own compiled layout.
- `patch.ts` `LayoutPatch`: nothing of Valve's is stored in the repo; layout edits and the class table are applied to the user's own extracted copy at build time.
- `main.ts` `scripts`: the build refuses a script that holds a purchase listener, a focus call, or a listener or panel on a card; none of these is ever part of the mod.
- `main.ts` `keepCopy`: the game writes console.log afresh at each start, so the report keeps a dated copy and the watcher's logs/sbh-live.log holds the lines from before a restart.
- `log.ts` `parseLog`: the mod's log lines are `SBH <kind> n/m: <json>` in the game's console.log; long values come in chunks and are joined back here.
- `tree.ts` `T`: binary KeyValues3 version 5 encodes the RED2 and LaCo blocks of the game's compiled Panorama files; the format reference is ValveResourceFormat's BinaryKV3 (MIT).

## scripts/build/bundle-data.ts

- `bundle-data.ts` `cssClasses`: item class name to its top-level `m_strCSSClass` in the user's decompiled abilities.vdata, '' when it has none.
- `bundle-data.ts` `imbueFlags`: true when the item cannot go on ability 4, for every item whose `m_TargetAbilityEffectsToApply` is an imbue flag.
- `bundle-data.ts` `imbueData`: only imbue items and only the hero's own four abilities, by bar number.
- `bundle-data.ts` `abilityOrders`: read from data/ability-orders.json (npm run abilities); {} before that file is made.
- `bundle-data.ts` `pillRoundsOf`: the app's `tiers` come as [tier 3, tier 2, tier 1]; null with no reliable order.
- `bundle-data.ts` `idIndex`: hands out each item id's place in the shared id list the packed rows point into.
- `bundle-data.ts` `heroStats`: the enhanced rows pooled over all heroes are stored once.
- `bundle-data.ts` `slimData`: the trained model file's own version number is read by nothing in the mod and stays out of it.
- `bundle-data.ts` `WIN_TABLE`: data/win-table.json, written by `npm run rounds:fit` as `{made, facts, table}`; the mod carries `table` as `win`. `FIT_TABLE` (data/fit-table.json, the older pick model) is read by train scripts and tests only.

## scripts/build/bundle-mod.ts

- `bundle-mod.ts` `draftScript`: the bundle carries one version, the mod's, so comment lines of the app's engine that date a change by an app version are cut; the tests use this build too.
- `bundle-mod.ts` `plainScript`: the names and imbue scripts are bundled as one plain script each (no module wrapper), with src/shared inlined.

## scripts/build/compile.ts

- `compile.ts` `AstPatch`: `style` is a resource name such as panorama/styles/sb_proof.vcss_c; `scripts` are included in order after `script`; `snippet` XML is appended as the last children of the layout's top panel.
- `compile.ts` `parseXml`: parses only the small XML subset the snippets use: elements and double-quoted attributes.
- `compile.ts` `NodeMaker`: builds nodes shaped like ones already in the tree (array and line/column shapes are cloned from it) and numbers new source lines after the highest in use.
- `compile.ts` `patchLayoutFile`: only the layout tree (LaCo block) changes; the other blocks stay as they were.
- `compile.ts` `minifyCss`: the game's compiled stylesheets carry no comments and the form `selector{name: value;}`.
- `compile.ts` `DepNames`: `source` is a source file name such as panorama/styles/sb_proof.css; `resource` is the resource name without _c; `rename` gives the compiler-version entry's old name and what it becomes.
- `compile.ts` `dependencies`: takes the RED2 dependency block of one of the game's files and renames it to describe one of the mod's.
- `compile.ts` `compileStyle`: writes PanoramaStyle version 3; the template can be any compiled game layout.
- `compile.ts` `compileScript`: writes PanoramaScript version 4, whose data block is the script text; the template is a compiled game script.

## scripts/build/deal-rules.ts

- `deal-rules.ts` `TEAM_PLAYERS`: players a side is not in the game's files; every match in build/train/picks.jsonl.gz has 4 players per team.
- `deal-rules.ts` `CARDS_PER_SET`: one player sees 3 sets of 3 cards in a round.
- `deal-rules.ts` `drawRules`: an item is Good for a hero when its pick rate in any phase of m_PopularItems is above its tier's threshold; the highest phase fit the 858 logged cards best (335 Good against 338 expected). `heroIds` comes from each hero's m_HeroID.

## scripts/build/extract.ts

- `extract.ts` `EXTRACTED`: the gitignored folder gets the game's decompiled panorama tree, raw compiled copies the build rewrites, the item table (icon class, type, tier, active), and generic_data and heroes for data/draw-rules.json.

## scripts/build/imbue-fetch.ts

- `imbue-fetch.ts` `ImbueRow`: `ability` is an ability id as in the app's abilities.json.
- `imbue-fetch.ts` `rowsOf`: deadlock-api.com is asked once per hero and the window starts where the app's data starts (2026-11-26 UTC); a row with no ability (bucket 0) is not an imbue.

## scripts/build/install.ts

- `install.ts` `INSTALL_NAME`: a direct install, for when the Mod Manager's Add Local Mod is not used, adds this one file to game\citadel\addons and touches nothing else.
- `install.ts` `sha256Big`: hashes a big file without loading it whole.
- `install.ts` `addonState`: only files directly inside the addons folder; replays and other folders are left out.

## scripts/build/kv3/lz4.ts

- `lz4.ts` `lz4Store`: writes a valid LZ4 block that stores the input as one run of literals, with no matches.

## scripts/build/kv3/read.ts

- `read.ts` `Header`: `end` is where the two compressed buffers start.
- `read.ts` `readHeader`: the header fields read in order include the uncompressed total, the compressed total, the blob bytes and the block compressed sizes.
- `read.ts` `readStrings`: buffer 1 holds the strings in the 1-byte lane, then the string count and auxiliary values.
- `read.ts` `TreeReader`: buffer 2 holds the object lengths, the value lanes and the types.

## scripts/build/kv3/tree.ts

- `tree.ts` `Node`: the reader keeps every node's exact binary type so a tree read from a game file is written back the same way; `keys` has the same length as `items`, and `sub` is a typed array's element type.
- `tree.ts` `Doc`: `format` is the 16-byte format id from the header, kept as read.
- `tree.ts` `Stats`: header counts and sizes, kept for comparing a rewrite with the original.
- `tree.ts` `NO_PAYLOAD`: types that carry no payload; the type byte is the whole value.

## scripts/build/kv3/write.ts

- `write.ts` `pack`: lays the lanes out one after another, each padded to its element size; empty lanes take no room.
- `write.ts` `typedArray`: the header's node count leaves typed-array elements out.
- `write.ts` `writeKV3`: a version 5 block using the LZ4 method with stored, literal-only blocks: like the game's own files minus the matching.

## scripts/build/main.ts

- `main.ts` `menu`: the queue screen is the layout that defines the Play button; the draft is the layout whose top panel is the draft panel.
- `main.ts` `nameLayouts`: the layouts that print an item's name beside its icon; the names script is added to them.
- `main.ts` `picker`: the imbue picker is the popup with the four ability options.
- `main.ts` `stage`: only the mod's own files are packed, and the result is checked by decompiling it again.
- `main.ts` `VPK_040_BYTES`: the first release's vpk was 6,508,610 bytes; the build model may add at most 1 MB to it, which gives the cap.
- `main.ts` `gameCss`: every colour the stylesheet uses must be one the game's own stylesheets use, alpha aside; the old teal must appear nowhere.
- `main.ts` `draftBack`: the decompiled draft script must hold the engine, or the build stops.
- `main.ts` `gb`: the upload folder holds the zip and the pictures; its texts are the user's own and nothing is uploaded from here.

## scripts/build/patch.ts

- `patch.ts` `rootTag`: the tag of the layout's top panel, such as CitadelItemDraftPanel.
- `patch.ts` `script`: an s2r:// path; a <scripts> block is created when the layout has none.
- `patch.ts` `snippet`: placed as the last children of the top panel so it draws over the rest.
- `patch.ts` `stripBanner`: the compiler wants layout XML with no decompiler banner.
- `patch.ts` `badUiStrings`: UI strings must not carry an exclamation mark, emoji, em dash, arrow or middle dot.

## scripts/build/resource.ts

- `resource.ts` `Block`: a compiled Source 2 resource file (`*_c`) is a 16-byte header, a block table, then the blocks.
- `resource.ts` `writeResource`: blocks start on 16-byte boundaries, as in the game's files.
- `resource.ts` `panoramaData`: a Panorama DATA block is the CRC of the text, the image list (empty here), then the text.

## scripts/build/setup.ts

- `setup.ts` `Source2Viewer-CLI`: the Linux x64 build is downloaded into the gitignored tools/ folder.

## scripts/build/uninstall.ts

- `uninstall.ts` `INSTALL_NAME`: removes exactly the file the direct install added, and only when it is this mod's own build.

## scripts/build/vdata-text.ts

- `vdata-text.ts` `Kv3`: the text form is Source2Viewer's `-d` output of a .vdata_c; `resource_name:"x"`, `subclass:` and other prefixed values become the bare value.

## scripts/build/zip.ts

- `zip.ts` `zipOne`: a one-file deflate zip so the build needs no zip program; header fields in order are version needed, UTF-8 name flag, deflate, time, and date 1980-01-01.
- `zip.ts` `central`: the 14 zero bytes are comment length, disk, attributes and local header offset 0.

## scripts/check/comments.ts

- `comments.ts` `scriptComments`: uses the TypeScript parser's comment ranges on each leaf token, because a regex or the bare scanner misreads `//` inside strings and regex literals; JSDoc nodes are skipped as nodes and found as ranges.
- `comments.ts` `pythonComments`: a `#` counts only outside single, double and triple quoted strings.

## scripts/check/tells.ts

- `tells.ts` `hits`: counts comments only; unused exports and files are knip's (`npm run unused`, knip.json) and repeated blocks jscpd's (`npm run duplicates`, .jscpd.json, 70 tokens), all three inside `npm run check`.

## scripts/check/constants.ts

- `constants.ts`: `npm run constants`. Walks the TypeScript syntax tree of the call's files (call.ts, card-value.ts, win-table.ts, win-se.ts, card-deal.ts) and lists every numeric literal other than 0 and 1 under the name of the declaration that holds it. Each must have an entry in data/constant-sources.json with one of five sources: data count, derivation, game rule, display only, computing limit. A number with no entry, an entry with another source, or an entry for a number no longer in the code exits 1, so a hand-set threshold cannot enter the call unseen.

## scripts/paths.ts

- `paths.ts` `GAME`: Deadlock's install folder as WSL sees it; override with DEADLOCK_DIR.
- `paths.ts` `APP`: copies of the Electron app's engine and data files from branch electron-app, kept under vendor/app; override with APP_DIR.
- `paths.ts` `etStamp`: the US Eastern wall clock as `2026-12-07 01:42`, or `2026-12-07-0142` for a file name.
- `paths.ts` `STAMP`: when the build was made (ET), shown on the menu line and in the `script` log line to tell two builds of one version apart; SBH_STAMP fixes it for byte comparisons.

## scripts/report/analyse.ts

- `analyse.ts` `DraftRow`: `load` is the game start the draft belongs to (1 is the first `start` line); `modTie` is the card marked beside the take, '' when none; `now` is what the build running the report calls.
- `analyse.ts` `revealMs`: ms from the third card's reveal to the plates; null on old logs or when no reveal was seen.
- `analyse.ts` `Analysis`: `slots` holds each grid slot's last naming route; `version` is the last `start` line's; `extra` covers bonus pictures, buyable points and cost outside drafts.
- `analyse.ts` `DIAG_KINDS`: the line kinds REPORT.md prints whole under Diagnostics: what one match says about hover, pips, card timing and script cost.
- `analyse.ts` `imbueRow`: made on first sight of an item on a hero; later lines of the same item only mark the picker.
- `analyse.ts` `takeDraft`: a first draft past round 1 or choice 1 means the script started mid-match after a game restart, so the earlier lines are only in the watcher's copy.

## scripts/report/boxes-html.ts

- `boxes-html.ts`: the page style, plate and hover-box HTML that boxes-page.ts and loop-end.ts share.

## scripts/report/boxes-page.ts

- `boxes-page.ts` `centsOf`: reads a hover line such as `Label -1.65` as hundredths.
- `boxes-page.ts` `drawnOf`: every `SBH draft` line is one drawing of the plates, because a set is drawn again when an owned item or a bonus name is read.
- `boxes-page.ts` `drawOne`: the suggested card is the highest win value, the first slot on a tie, which is the card the plates would mark with no re-roll; the script exits 1 when a best-now line is not that card's box total.
- `boxes-page.ts` `drawings`: the caches both rules share are filled before any call is timed, so the printed added ms compare like for like.
- `boxes-page.ts` `abilityReplay`: replays the log's `SBH ability` lines a round at a time against the marks at the round's start; the script exits 1 when a round's marks are not its purchases.

## scripts/report/choices.ts

- `choices.ts` `Choice`: `did` is `take <card>` or `re-roll`.
- `choices.ts` `choicesOf`: a set's last `draft` line is its reads, since a redraw carries items and bonus names read since. The outcome is that draft's `pick` line, or a re-roll when the next draft has the same round and choice with other cards; the set keeps the re-roll count it opened with.
- `choices.ts` `followed`: true for the card to take, the card marked beside it as a close call, or the re-roll.
- `choices.ts` `choiceKey`: time, hero, cards and what was done identify one choice in any log that holds it.
- `choices.ts` `withNamedLog`: a choice both hold takes the named log's name and draft number, so a log kept under plans/ is found by name even when a saved log is a longer copy of it.
- `choices.ts` `savedChoices`: logs are read oldest first; a choice two logs both hold counts once.
- `choices.ts` `Played`: `rules` holds the two builds' rules, earlier first; a call counts as followed for either card of a close call, and separately by the first card only.
- `choices.ts` `OldCalls`: data/old-log-calls.json holds what each build before the current rules called on every logged draft (call, scores, tie), keyed by time, hero, cards and outcome and frozen when the old rules were deleted; the report reads a draft of an old build from it and replays only drafts of the current rules. Draft lines that share a key share one entry.

## scripts/report/golden.ts

- `golden.ts` `--diff`: compares what the player would see (call, plate cells, hover lines, re-roll box, `SBH draft` line, pill marks for heroes with a high-elo order) with the recorded file and exits 1 on any difference.

## scripts/report/high-elo.ts

- `high-elo.ts` `PLAN_DRAFTS`: the log and drafts the report always reads.
- `high-elo.ts` `Screen`: follows the screens format of docs/report-style.md in claude-config: a title, a one-sentence Answer, and lines that are each a full sentence.
- `high-elo.ts` `tiedNames`: cards tied for the first card at 2 decimals, the first card first.
- `high-elo.ts` `AbilityOrdersFile`: what the Ability order screen reads of data/ability-orders.json (npm run abilities); `model` lists heroes with no order of `min` matches, which keep the model's marking.
- `high-elo.ts` `highEloScreens`: reads data/yardstick.json as npm run yardstick:full wrote it; the first screen is the title screen and the Ability order screen comes last when the orders file is there. No account id is read or printed.
- `high-elo.ts` `screensMd`: the title line is `# High-elo drafts`, the date and the title; each other screen is a heading one level lower, and REPORT.md's section sits one level lower again.

## scripts/report/judged-drafts.ts

- `judged-drafts.ts`: the capture of the judged loop. Writes one text file per draft for judges that see no game: every card's name, Enhanced, tier, cost, slot, hover-box lines and the share of Fit sets in which strong players kept it (on the hero and on any hero, with counts), then the call, the highest win value against the next, the re-roll numbers and what the player did.
- `judged-drafts.ts` `PAGE_LOGGED`, `PAGE_SETS`: the ten drafts of the page the user rejected (report/examples-0517), in its order, so `Example 7` and `Example 9` in his words are files example-07 and example-09. The tenth is a replay set the repair now drops (tiers 4, 2, 5): the replay holds a bonus item's id in one slot and the main item cannot be told. It is read with the mark lifted, the slot more than one tier (`TIER_SPREAD_MAX`) under the set's top is shown as a card not read, and the call is the one the mod makes with an unread card.
- `judged-drafts.ts` `draftLists`: `fresh(from)` is 10 Infernus logged choices and 10 Kelvin sets of drafts-new.jsonl.gz from `from` on, in log order and in a seed-1 shuffle, the page's ten left out. The capture writes `fresh(0)` into `fresh/`. `rest` is both lists whole, the page's ten left out; fresh-page.ts draws its page from them. `loggedOf` leaves out a logged choice with a bonus whose name was not read (the log has an empty name when the tooltip did not read), so neither a capture nor a page shows a bonus without a name. `Shown.row` is the proof key of a replay set (`proofKey`, scripts/train/sets.ts), by which fresh-page.ts finds the last release's call.

## scripts/report/log-watch.ts

- `log-watch.ts` `keeps`: a kept line is a mod line or any Panorama script line.
- `log-watch.ts` `State`: `offset` is always the end of a whole line; `head` is the source's first bytes in hex, and a different start means the game wrote a new file.
- `log-watch.ts` `raw`: every line of the source, kept or not, so after a crash the game's last lines are here even once the game has started again.
- `log-watch.ts` `poll`: a missing source means the game is not running or the drive is absent, so it tries again next time; half a line waits for the rest, and a line longer than a chunk is not a probe line.

## scripts/report/log.ts

- `log.ts` `LogValue`: which fields are present depends on the line's kind, and only those the scripts read are named; `ability` is a bar number on an ability line and an ability name on an imbue line.
- `log.ts` `Line`: `at` is the clock text (`12/07 11:27:01`), '' when the line has none; `value` is null when the JSON did not parse or a chunk is missing.

## scripts/report/loop-end.ts

- `loop-end.ts`: `npm run loop:end`. Writes report/loop-end-<version without dots>.md. It opens with the held-out score and each held call by name, read from plans/loop/held.txt: the output of `npm run named -- --held`, run once when the loop passed and stored, because the held calls may be read only once. With no such file it opens `No pass` and writes no page. Then the visible named calls, every row of plans/loop/results.tsv (the first attempt and each try, kept or reverted) with the named calls it missed, read from plans/loop/tries/<commit>.txt (the output of `named.ts --score` saved at that commit; the loop's own file keeps only the number), and three reported numbers: the share of logged drafts with a re-roll left that the call re-rolls, with how often that agrees with what the user did; the re-roll calls on sets holding a `++` or `+++` card; and the re-roll agreement section of report/calls-proof.md, so run `npm run calls:proof` first.
- `loop-end.ts` `INTRO`: the page's opening sentence; it describes the shipped call, so change it with the call.
- `fresh-page.ts` `freshPage`: report/fresh-<version>/index.html. Drafts 1 to 10 are the first 5 Infernus logged choices and the first 5 Kelvin sets of drafts-new.jsonl.gz (seed-1 shuffle) that are in neither data/named-calls.json nor data/shown-sets.json. Drafts 11 to 20 are the next 5 and 5 that are re-roll cases: the call is a re-roll (headed `Re-roll call`) or differs from the last release's (headed `Call differs from <version>, which called <call>`). With fewer than 5 of a kind it fills with ordinary drafts and prints how many were found among how many unseen. A draft whose box has a `Bonus, average` row is left out too: that row means the bonus item's name is not known (an unread tooltip, or a replay that does not name it), and the user asked that no card be shown with a bonus without a name. A set counts as shown when its source, round and set match an entry, or its hero, round, set and card names do (the named calls carry no source).
- `fresh-page.ts` `kindsOf`, the CLI: `npx tsx scripts/report/fresh-page.ts <hero> [<hero> ...]` writes report/fresh-<version>-<heroes>/index.html in the same form for the named heroes, each from that hero's sets of drafts-new.jsonl.gz (`replayedOf`, seed-1 shuffle): 5 of each in order, then 5 re-roll cases of each. Its sets go into data/shown-sets.json under their own `on` (`the <version> <heroes> page`), so a rerun draws the same sets and the version's fresh page is left alone. With no hero it is the Infernus and Kelvin page `npm run loop:end` writes. `INTRO` is the page's sentence on how the call is made; it changes with the call.
- `fresh-page.ts` `callBefore`: the last release's call from data/calls-before.json: a logged draft by log, draft, round, set, re-rolls and card names in `drafts`; a replay set by its proof key's place in `calls`.
- `loop-end.ts` `SHOWN_SETS`: data/shown-sets.json, every set a judge or the user has been shown: the 0.5.18 loop's captures, the 0.5.17 page, the 0.5.18 fresh page, and each page this script writes (`on` says where). By source (log and draft, or match), hero, round, set and card names; no account id. A rerun drops the entries of its own page before choosing, so it draws the same 20.

## scripts/report/main.ts

- `main.ts` `screenHtml`: a page exactly one phone screen tall: 390x844 css px, 780x1688 at 2x.
- `main.ts` `chooseLog`: uses the watcher's file when it holds more mod lines of the same sitting; a watcher file whose last line is older than console.log's first is an earlier match and is never used.

## scripts/report/markdown.ts

- `markdown.ts` `WITCHMAIL_DRAFT`: the match whose draft called enhanced Vampiric Burst over Witchmail (Solomon).
- `markdown.ts` `PRISM_DRAFT`: the same match's draft where a re-roll was called on Prism Blast.
- `markdown.ts` `plateDelay`: `<min>-<max> ms` over the drafts' first draws, redraws left out.
- `markdown.ts` `fit`: the phone screens hold at most 10 screens of at most 60 words; the longest value is cut until the label lines fit.
- `markdown.ts` `screens`: every line is `Label: value`; one screen per imbue suggestion (at most 4 when drafts differ too), the differing drafts in what is left.
- `markdown.ts` `differed`: a pick of either card of a close call follows the call.
- `markdown.ts` `highElo`: the log the screens name may be kept only under plans/ (gitignored) or in logs/ inside a longer copy of the same session; its choices count once.

## scripts/report/marks.ts

- `marks.ts` `ModelEval`: data/model-eval.json, the build model's held-out agreement.
- `marks.ts` `beforeMarks`: true for logs written before the ability marks existed.
- `marks.ts` `MarkExtras`: `marked` counts pills on each draft's first pips line; `buyableBy` says whether buyable came from the game's pill classes or the unlock order, since older logs carry no class; `idle` is null when the log does not tell.
- `marks.ts` `readBonus`: a redraw of the same draft counts too, as the tooltip names a bonus item only once the cursor is on it.
- `marks.ts` `readPips`: at a draft the game shows no pill as buyable yet and the marks are the whole round's plan, so a pill above a marked one counts. With no class logged, a pill is buyable only when the one below it is bought.
- `marks.ts` `readPerf`: old logs have no hidden count, so the span before the first round label counts as outside drafts.
- `marks.ts` `infernusTable`: Infernus's tier-4 items at full popularity weight, at half, and as the current build ranks them (a fifth, less unbacked popularity).
- `marks.ts` `WinnerPicks`: data/winner-picks.json, how often each hero's winners picked each item.
- `marks.ts` `gapList`: lists items whose advised rank and winners' pick rank differ by 5 places or more; winners in the top quarter by badge when the data has a badge, else every winner.

## scripts/report/pictures.ts

- `pictures.ts` `APP_LABEL`: labels the app's half of the comparison picture; the app's plates come from the app's engine on the logged reads, placed by the app's own `cardSquares` and `plateGeometry`.
- `pictures.ts` `OFF_BLACK`: the game's colours come from citadel_base_styles.css and the oracle font from the install.
- `pictures.ts` `clock`: seconds since the year began, for a log clock (`12/07 11:27:01`) or an OBS file name (`2026-12-07 11-06-31.mkv`).
- `pictures.ts` `shots`: one shot per draft line, redraws too, because the report counts each as a row; a line with no clock or from before the recording gets the recording's first frame.
- `pictures.ts` `barCrop`: the ability bar's part of the frame is the lower middle, where the pips show while Tab is held.
- `pictures.ts` `tealPerSecond`: counts teal (#2ec4b6, within 45 per channel) pixels in each second's bar crop; of the 40 seconds after a round's last draft the frame with the most teal is used.
- `pictures.ts` `appFilter`: ffmpeg draws boxes for the plates and the veil, though the app draws the veil and the take mark as circles.
- `pictures.ts` `newFilter`: `at` gives the seconds into the clip each card's drawing starts, for the README GIF, fading in over 0.3 s like the mod; the glow is rings fading outwards with a solid ring inside.
- `pictures.ts` `findVideo`: the newest recording that started before the first draft.
- `pictures.ts` `appCall`: runs as the game runs it, with the build-fit model and the item pictures.
- `pictures.ts` `writePictures`: a time past the end of the recording gives its last frame; with no teal anywhere the bar picture is taken three seconds after the round's last draft line.

## scripts/report/replay.ts

- `replay.ts` `replayCall`: `over` replaces any of the packed tables or sets the deal seed. `replayGap` is the pick gap alone, for the keep-value fit.
- `replay.ts` `AppCall`: scores are at 2 decimals, null for an unread card.
- `replay.ts` `loadCommittedOnly`: loads from committed files with no extracted game files; the class table stays empty, which no call reads.
- `replay.ts` `ImbueLookup`: matches and wins come from data/imbue.json; [] when there are none.
- `replay.ts` `fullDataOnce`: loaded once because the report's Infernus table and gap list both read it.

## scripts/train/lbfgs.ts

- `lbfgs.ts` `Minimized`: `gradMax` is the largest absolute gradient entry at the end.
- `lbfgs.ts` `direction`: the two-loop recursion; writes d = -H g from the stored steps.
- `lbfgs.ts` `remember`: keeps a step s and gradient change y only when they curve the right way, and only the newest `m`.
- `lbfgs.ts` `lineSearch`: backtracking (Armijo) along d.
- `lbfgs.ts` `minimize`: `fg(x, g)` returns f(x) and writes the gradient into g; when d is not a descent direction the history is dropped and the search restarts from the gradient.
- `lbfgs.ts` `log`: called every tenth iteration with the loss and the largest gradient entry.
- `lbfgs.ts` `softplus`: log(1 + e^z) without overflow.
