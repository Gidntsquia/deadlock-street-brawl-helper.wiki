# Code Notes: scripts

> What the code directly under `scripts/` (build, report, replay, checks) cannot show: reasons, file formats, where numbers come from.
> At most one comment of two lines stands in a file; every other reason is here. Add or change an entry in the same change as the code it is about.
> Entry form: file, symbol, fact. Other pages: Code-Notes-src, Code-Notes-scripts-train, Code-Notes-tests.

## Constraints

- `main.ts` `rawDir`: the CSDK resource compiler could not be run on this machine (wiki page Mod-How-It-Works), so this repo writes the compiled files itself: its nodes go into the layout tree of a copy of the game's own compiled layout.
- `patch.ts` `LayoutPatch`: nothing of Valve's is stored in the repo; layout edits and the class table are applied to the user's own extracted copy at build time.
- `main.ts` `refuse`: the build stops when the stylesheet or a script, minified or plain, names one of the three things that crashed the game: the two purchase events and a focus call. It looks for the names only; a listener or panel on a card is not looked for.
- `main.ts` `packVpk`: two vpks from the same sources. The shipped one holds scripts with whitespace minified (names are kept, so a game error still names the function) and must stay under `MINIFIED_CAP`, 6,055,488 bytes, which is 20% under the 0.5.20 vpk (7,569,360). The plain one in build/plain/ is the fallback if Panorama ever refuses the minified script; its cap is the game's own 7,557,186. Both must decompile back to the sources that went in.
- `main.ts` `keepCopy`: the game writes console.log afresh at each start, so the report keeps a dated copy and the watcher's logs/sbh-live.log holds the lines from before a restart.
- `log.ts` `parseLog`: the mod's log lines are `SBH <kind> n/m: <json>` in the game's console.log; long values come in parts of 400 characters and are joined back here. Every reader of a log goes through it.
- `tree.ts` `T`: binary KeyValues3 version 5 encodes the RED2 and LaCo blocks of the game's compiled Panorama files; the format reference is ValveResourceFormat's BinaryKV3 (MIT).
- Gone from `main` and still on the branch `loop-tools`: `draftBack`, `VPK_040_BYTES`, `withNamedLog`, `Played`, `PLAN_DRAFTS`, `WITCHMAIL_DRAFT`, `PRISM_DRAFT`, `infernusTable`. Their notes are in this page as of commit 5b79cac.

## scripts/build/bundle-data.ts

- `bundle-data.ts` `topFields`: one reader of a named field of each top-level entry of the decompiled abilities.vdata: `m_strCSSClass` for the class rows ('' when an item has none) and `m_TargetAbilityEffectsToApply` for the imbue flags.
- `bundle-data.ts` `imbueFlags`: true when the item cannot go on ability 4, for every item whose `m_TargetAbilityEffectsToApply` is an imbue flag.
- `bundle-data.ts` `imbueData`: only imbue items and only the hero's own four abilities, by bar number.
- `bundle-data.ts` `abilityOrders`: read from data/ability-orders.json (npm run abilities). A missing file stops the build, or the mod would mark pills by the model without a word.
- `bundle-data.ts` `pillRoundsOf`: the app's `tiers` come as [tier 3, tier 2, tier 1]; null with no reliable order.
- `bundle-data.ts` `idIndex`: hands out each item id's place in the shared id list the packed rows point into.
- `bundle-data.ts` `heroStats`: the enhanced rows pooled over all heroes are stored once.
- `bundle-data.ts` `slimData`: the trained model file's own version number is read by nothing in the mod and stays out of it.
- `bundle-data.ts` `priced`: an item property is packed only when a script reads it: `WeaponPower`, or one the app's `statValue` prices (probed with a one-key item). The description is cut to the one gun word `GUN_WORDS` finds, which is all `kit.ts` asks of it, and an ability property stays only where its scale is spirit power or duration. A test holds packed and full data to the same `kitProfile`, `statValue` and `enhancedFactor`, and the golden replay runs on the packed data.
- `bundle-data.ts` `WIN_TABLE`: data/win-table.json, written by `npm run rounds:fit` as `{made, facts, table}`; the mod carries `table` as `win`. `FIT_TABLE` (data/fit-table.json, the older pick model) is read by train scripts and tests only.

## scripts/build/bundle-mod.ts

- `bundle-mod.ts` `draftScript`: the bundle carries one version, the mod's, so comment lines of the app's engine that date a change by an app version are cut; the tests use this build too. `minify` strips whitespace only.
- `bundle-mod.ts` `bundled`: the one esbuild call of all three scripts; the names and imbue scripts are wrapped like the draft script, with src/shared inlined.
- `bundle-mod.ts` `draftScript`: takes the packed data and its file name so a test can bundle the draft script with no game install (`slimData(fullData(), '')`) and not write over the build's slim.json.

## scripts/build/compile.ts

- `compile.ts` `AstPatch`: `style` is a resource name such as panorama/styles/sb_proof.vcss_c; `scripts` are included in order after `script`; `snippet` XML is appended as the last children of the layout's top panel.
- `compile.ts` `parseXml`: parses only the small XML subset the snippets use: elements and double-quoted attributes.
- `compile.ts` `NodeMaker`: builds nodes shaped like ones already in the tree (array and line/column shapes are cloned from it) and numbers new source lines after the highest in use.
- `compile.ts` `patchLayoutFile`: only the layout tree (LaCo block) changes; the other blocks stay as they were.
- `compile.ts` `minifyCss`: the game's compiled stylesheets carry no comments and the form `selector{name: value;}`. An `@keyframes` block holds blocks of its own and the game writes it as `@keyframes 'Name'{0%{...}...}`; the build compares the decompiled sheet with the source, because a plain `selector{...}` match once dropped every animation.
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
- `extract.ts`: empties the folder first, so a layout the game dropped cannot stay and be patched; stops with what to run or set when the tool or the game is missing.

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
- `main.ts` `gameCss`: every colour the stylesheet uses must be one the game's own stylesheets use, alpha aside.
- `main.ts` `gb`: the upload folder holds the zip and the pictures; its texts are the user's own and nothing is uploaded from here.

## scripts/build/patch.ts

- `patch.ts` `rootTag`: the tag of the layout's top panel, such as CitadelItemDraftPanel.
- `patch.ts` `script`: an s2r:// path; a <scripts> block is created when the layout has none.
- `patch.ts` `snippet`: placed as the last children of the top panel so it draws over the rest.
- `patch.ts` `stripBanner`: the compiler wants layout XML with no decompiler banner.
- `patch.ts` `badUiStrings`: UI strings must not carry an exclamation mark, emoji, em dash, arrow or middle dot. A script is read through the TypeScript parser, so template and double-quoted strings count and code such as `!x` does not.

## scripts/build/resource.ts

- `resource.ts` `Block`: a compiled Source 2 resource file (`*_c`) is a 16-byte header, a block table, then the blocks.
- `resource.ts` `writeResource`: blocks start on 16-byte boundaries, as in the game's files.
- `resource.ts` `panoramaData`: a Panorama DATA block is the CRC of the text, the image list (empty here), then the text.

## scripts/build/setup.ts

- `setup.ts` `Source2Viewer-CLI`: the Linux x64 build is downloaded into the gitignored tools/ folder.

## scripts/build/uninstall.ts

- `uninstall.ts`: removes exactly the file the direct install added, and only when it is this mod's own build. Importing `install.ts` does nothing; only running it installs.

## scripts/build/vdata-text.ts

- `vdata-text.ts` `Kv3`: the text form is Source2Viewer's `-d` output of a .vdata_c; `resource_name:"x"`, `subclass:` and other prefixed values become the bare value.

## scripts/build/zip.ts

- `zip.ts` `zipOne`: a one-file deflate zip so the build needs no zip program; header fields in order are version needed, UTF-8 name flag, deflate, time, and date 1980-01-01.
- `zip.ts` `central`: the 14 zero bytes are comment length, disk, attributes and local header offset 0.

## scripts/check/comments.ts

- `comments.ts` `scriptComments`: uses the TypeScript parser's comment ranges on each leaf token, because a regex or the bare scanner misreads `//` inside strings and regex literals; JSDoc nodes are skipped as nodes and found as ranges.
- `comments.ts` `pythonComments`: a `#` counts only outside single, double and triple quoted strings.
- `comments.ts` `overLimit`: a file may hold one comment of at most two lines, for a reason the code cannot show; adjacent `//` lines are one comment. Longer reasons stay on these pages.

## scripts/check/tells.ts

- `tells.ts`: counts the files and comments over the limit only; unused exports and files are knip's (`npm run unused`, knip.json) and repeated blocks jscpd's (`npm run duplicates`, .jscpd.json, 70 tokens), all three inside `npm run check`. knip is told the files npm and the game start, so an export nobody imports is found; the three only the branch `loop-tools` imports (`followed`, `callText`, `readDrafts`) are marked `@public` in `choices.ts` and `sets.ts`.

## scripts/check/constants.ts

- `constants.ts`: `npm run constants`. Walks the TypeScript syntax tree of the call's files (call.ts, card-value.ts, win-table.ts, win-se.ts, card-deal.ts) and lists every numeric literal other than 0 and 1 under the name of the declaration that holds it. Each must have an entry in data/constant-sources.json with one of five sources: data count, derivation, game rule, display only, computing limit. A number with no entry, an entry with another source, or an entry for a number no longer in the code exits 1, so a hand-set threshold cannot enter the call unseen.

## scripts/paths.ts

- `paths.ts` `GAME`: Deadlock's install folder as WSL sees it; override with DEADLOCK_DIR.
- `paths.ts` `APP`: copies of the Electron app's engine and data files from branch electron-app, kept under vendor/app; override with APP_DIR.
- `paths.ts` `etStamp`: the US Eastern wall clock as `2026-12-07 01:42`, or `2026-12-07-0142` for a file name.
- `paths.ts` `LOGS`: the gitignored logs folder; `SBH_LOGS` points a run at another one, as a worktree needs.
- `paths.ts` `STAMP`: when the build was made (ET), shown on the menu line and in the `script` log line to tell two builds of one version apart; SBH_STAMP fixes it for byte comparisons.

## scripts/report/analyse.ts

- `analyse.ts` `DraftRow`: `load` is the game start the draft belongs to (1 is the first `start` line); `modTie` is the card marked beside the take, '' when none; `now` is what the build running the report calls.
- `analyse.ts` `revealMs`: ms from the third card's reveal to the plates; null on old logs or when no reveal was seen.
- `analyse.ts` `Analysis`: `slots` holds each grid slot's last naming route; `version` is the last `start` line's; `extra` covers bonus pictures, buyable points and cost outside drafts.
- `analyse.ts` `DIAG_KINDS`: the line kinds REPORT.md prints whole under Diagnostics: what one match says about hover, pips, card timing and script cost.
- `analyse.ts` `imbueRow`: made on first sight of an item on a hero; later lines of the same item only mark the picker.
- `analyse.ts` `takeDraft`: a first draft past round 1 or choice 1 means the script started mid-match after a game restart, so the earlier lines are only in the watcher's copy. The column `same` compares the logged call with the replay of the rules the line's own version ran; `owned ids` are the owned items' ids.

## scripts/report/boxes-html.ts

- `boxes-html.ts`: the page style, plate and hover-box HTML of boxes-page.ts.

## scripts/report/boxes-page.ts

- `boxes-page.ts` `centsOf`: reads a hover line such as `Label -1.65` as hundredths.
- `boxes-page.ts` `drawnOf`: every `SBH draft` line is one drawing of the plates, because a set is drawn again when an owned item or a bonus name is read. Draft numbers start again at each load of the mod, so a set is its load and number.
- `boxes-page.ts` `BOX_ROWS`: the label rows draft.xml gives the hover box; a box with more lines would be cut in the game. A card that uses up a part has 5 rows, and the pick value and a note can follow.
- `boxes-page.ts` `drawOne`: the suggested card is the highest win value, the first slot on a tie, which is the card the plates would mark with no re-roll; the script exits 1 when a best-now line is not that card's box total.
- `boxes-page.ts` `drawings`: the caches are filled by one call before any is timed.
- `boxes-page.ts` `abilityReplay`: replays the log's `SBH ability` lines a round at a time against the marks at the round's start, each match with its own hero; the script exits 1 when a round's marks are not its purchases.

## scripts/report/call-time.ts

- `call-time.ts` `main`: `npm run call:time` calls every logged draft of logs/ in order on the game's path (packed data, one estimate cache) and prints the drafts, the sets with a re-roll left, the estimates made and, last, the mean ms a draft. The estimates made must equal the sets with a re-roll left: one more means the cache missed. The time moves with the machine's load (8.0 to 9.4 on the same code).
- `call-time.ts` `gameCalls`: takes the runner of the call's steps so the slice test runs the same path in slices.

## scripts/report/choices.ts

- `choices.ts` `Choice`: `did` is `take <card>` or `re-roll`.
- `choices.ts` `choicesOf`: a set's last `draft` line is its reads, since a redraw carries items and bonus names read since. The outcome is that draft's `pick` line, or a re-roll when the next draft has the same round and choice with other cards; the set keeps the re-roll count it opened with.
- `choices.ts` `followed`: true for the card to take, the card marked beside it as a close call, or the re-roll.
- `choices.ts` `choiceKey`: time, hero, cards and what was done identify one choice in any log that holds it.
- `choices.ts` `savedChoices`: logs are read oldest first (`savedLogs`); a choice two logs both hold counts once. `loop-tools` passes its own `parse`.
- `choices.ts` `OldCalls`: data/old-log-calls.json holds what each build before the current rules called on every logged draft (call, scores, tie), keyed by time, hero, cards and outcome and frozen when the old rules were deleted; the report reads a draft of an old build from it and replays only drafts of the current rules. Draft lines that share a key share one entry.

## scripts/report/golden.ts

- `golden.ts` `--diff`: compares what the player would see (call, plate cells, hover lines, re-roll box, `SBH draft` line, pill marks for heroes with a high-elo order) with build/golden.json and exits 1 on any difference. The `plan` and `rounds` of a pips entry stay in the file though nothing shows them.

## scripts/report/high-elo.ts

- `high-elo.ts` `Screen`: follows the screens format of docs/report-style.md in claude-config: a title, a one-sentence Answer, and lines that are each a full sentence.
- `high-elo.ts` `tiedNames`: cards tied for the first card at 2 decimals, the first card first.
- `high-elo.ts` `AbilityOrdersFile`: what the Ability order screen reads of data/ability-orders.json (npm run abilities); `model` lists heroes with no order of `min` matches, which keep the model's marking.
- `high-elo.ts` `highEloScreens`: reads data/yardstick.json as npm run yardstick:full wrote it and the drafts of every saved log; the first screen is the title screen and the Ability order screen comes last when the orders file is there. No account id is read or printed.
- `high-elo.ts` `screensMd`: the title line is `# High-elo drafts`, the date and the title; each other screen is a heading one level lower, and REPORT.md's section sits one level lower again.

## scripts/report/lag.ts

- `lag.ts` `lagMatches`: a match starts at an `SBH start` line or at a first draft of round 1 (round 1, choice 1, not a redraw), because one load of the script can span several matches. A perf line counts for the match before it.
- `log.ts` `matchOpener`: a match opens at round 1 choice 1 after a set that was not; a re-roll logs round 1 choice 1 a second time in the same match.
- `lag.ts` `BEFORE`: the 0.5.20 figures of logs/console-2026-12-16-1827.log, for the calls with a re-roll left: the call's work median 784.5 and max 1,179 ms on new sets, 725 on redraws, the longest tick 226, 794 and 873 ms and the ticks of 8 ms or more 1, 8 and 8 in its three perf lines, the pill walk 724 ms in one step.
- `lag-rounds.ts` `detailMd`: per round of a match, the ticks, the ticks of 4 ms and of 8 ms or more, the longest tick, the jobs with their pieces over 4 ms and the longest piece, from the `SBH perf` and `SBH job` lines. The user reported lag spikes in round 1 only, and a per-match figure hid them.
- `lag-rounds.ts` `detailMd`, `What the slow moments were doing`: one row per phase and part from the `SBH slow` lines and the `slow` lists of the `SBH job` lines, with the count and the longest; `none` when a match has no slow moment.
- `lag-rounds.ts` `BEFORE_SHOWN`: the 0.5.22 figures of the user's match for the time from cards known to call shown, 0.60 to 0.66 s on most sets and 1.26 and 1.22 s on round 1's sets 2 and 3; the column beside it is the same time in the match reported.
- `lag-rounds.ts` `bonusLine`: counts the `SBH bonusask` lines by `stage` and result and the `SBH platewait` lines by `end`, so a match shows at which stage the game answers and how often a plate ran out its 400 ms; `no bonus cards` when the match had none.
- `lag.ts` `takePips`: the pill walk of a match is its `SBH pips` line with the longest walk that walked any panel; later lines of the match report a walk of 0.

## scripts/report/log-watch.ts

- `log-watch.ts` `keeps`: a kept line is a mod line or any Panorama script line.
- `log-watch.ts` `LogFollower`: `offset` is always the end of a whole line; `head` is the source's first bytes in hex, and a different start means the game wrote a new file.
- `log-watch.ts` `raw`: every line of the source, kept or not, so after a crash the game's last lines are here even once the game has started again.
- `log-watch.ts` `poll`: a missing source means the game is not running or the drive is absent, so it tries again next time; half a line waits for the rest, and a line longer than a chunk is not a probe line.

## scripts/report/log.ts

- `log.ts` `LogValue`: which fields are present depends on the line's kind, and only those the scripts read are named; `ability` is a bar number on an ability line and an ability name on an imbue line.
- `log.ts` `Line`: `at` is the clock text (`12/07 11:27:01`), '' when the line has none; `value` is null when the JSON did not parse or a chunk is missing.
- `log.ts` `savedLogs`: the console logs kept by `keepCopy`, in the order of their dates.

## scripts/report/main.ts

- `main.ts` `screenHtml`: a page exactly one phone screen tall: 390x844 css px, 780x1688 at 2x.
- `log.ts` `chooseLog`: uses the watcher's file when it holds more mod lines of the same sitting; a watcher file whose last line is older than console.log's first is an earlier match and is never used. Log clocks carry no year, so December against January is compared by month (`earlier`).

## scripts/report/markdown.ts

- `markdown.ts` `plateDelay`: `<min>-<max> ms` over the drafts' first draws, redraws left out.
- `markdown.ts` `fit`: the phone screens hold at most 10 screens of at most 60 words; the longest value is cut until the label lines fit.
- `markdown.ts` `screens`: every line is `Label: value`; one screen per imbue suggestion (at most 4 when drafts differ too), the differing drafts in what is left.
- `markdown.ts` `differed`: a pick of either card of a close call follows the call.

## scripts/report/marks.ts

- `marks.ts` `beforeMarks`: true for logs written before the ability marks existed.
- `marks.ts` `MarkExtras`: `marked` counts pills on each draft's first pips line; `idle` is null when the log does not tell. Buyable comes from the game's pill classes, or from the unlock order on older logs, which carry no class; the report names which it read.
- `marks.ts` `readBonus`: a redraw of the same draft counts too, as the tooltip names a bonus item only once the cursor is on it.
- `marks.ts` `readPips`: at a draft the game shows no pill as buyable yet and the marks are the whole round's plan, so a pill above a marked one counts. With no class logged, a pill is buyable only when the one below it is bought.
- `marks.ts` `readPerf`: old logs have no hidden count, so the span before the first round label counts as outside drafts.

## scripts/report/pictures.ts

- `pictures.ts` `APP_LABEL`: labels the app half of the comparison picture: the app's plate places (`cardSquares`, `plateGeometry`) with the mod's own call on the logged reads.
- `pictures.ts` `OFF_BLACK`: the game's colours come from citadel_base_styles.css and the oracle font from the install.
- `pictures.ts` `clock`: seconds since the year began, for a log clock (`12/07 11:27:01`) or an OBS file name (`2026-12-07 11-06-31.mkv`).
- `pictures.ts` `shots`: one shot per draft line, redraws too, because the report counts each as a row; a line with no clock or from before the recording gets the recording's first frame.
- `pictures.ts` `barCrop`: the ability bar's part of the frame is the lower middle, where the pips show while Tab is held.
- `pictures.ts` `tealPerSecond`: counts teal (#2ec4b6, within 45 per channel) pixels in each second's bar crop; of the 40 seconds after a round's last draft the frame with the most teal is used. A video ffmpeg cannot read stops the run with its error.
- `pictures.ts` `appFilter`: ffmpeg draws boxes for the plates and the veil, though the app draws the veil and the take mark as circles.
- `pictures.ts` `newFilter`: `at` gives the seconds into the clip each card's drawing starts, for the README GIF, fading in over 0.3 s like the mod; the glow is rings fading outwards with a solid ring inside.
- `pictures.ts` `findVideo`: the newest recording that started before the first draft.
- `pictures.ts` `writePictures`: a time past the end of the recording gives its last frame; with no teal anywhere the bar picture is taken three seconds after the round's last draft line.

## scripts/report/replay.ts

- `replay.ts` `replayCall`: `over` replaces any of the packed tables or sets the deal seed. `replayGap` is the pick gap alone, for the keep-value fit.
- `replay.ts` `OldCall` (choices.ts): scores are at 2 decimals, null for an unread card.
- `replay.ts` `loadCommittedOnly`: loads from committed files with no extracted game files; the class table stays empty, which no call reads.
- `replay.ts` `imbueLookup`: matches and wins come from data/imbue.json; [] when there are none.
- `replay.ts` `fullDataOnce`, `sides`: the full data and each hero's input are made once a process, since every reader of a log replays hundreds of drafts.

## scripts/train/lbfgs.ts

- `lbfgs.ts` `Minimized`: `gradMax` is the largest absolute gradient entry at the end.
- `lbfgs.ts` `direction`: the two-loop recursion; writes d = -H g from the stored steps.
- `lbfgs.ts` `remember`: keeps a step s and gradient change y only when they curve the right way, and only the newest `m`.
- `lbfgs.ts` `lineSearch`: backtracking (Armijo) along d.
- `lbfgs.ts` `minimize`: `fg(x, g)` returns f(x) and writes the gradient into g; when d is not a descent direction the history is dropped and the search restarts from the gradient.
- `lbfgs.ts` `log`: called every tenth iteration with the loss and the largest gradient entry.
- `lbfgs.ts` `softplus`: log(1 + e^z) without overflow.
- `report/lag.ts` `lagMd`: headers are plain words and every time column ends in its unit, because the user reads the table without the log's field names. `Cards known to call shown` is `ms` of a new set's draft line, in seconds.
