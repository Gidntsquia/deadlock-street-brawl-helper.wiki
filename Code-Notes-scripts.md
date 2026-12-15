# Code Notes: scripts

> What the code directly under `scripts/` (build, report, replay, checks) cannot show: reasons, file formats, where numbers come from.
> The code carries no comments. Add or change an entry here in the same change as the code it is about.
> Entry form: file, symbol, fact. Other pages: Code-Notes-src, Code-Notes-scripts-train, Code-Notes-tests.

## Constraints

- `build.ts` `rawDir`: the CSDK resource compiler could not be run on this machine (wiki page Mod-How-It-Works), so this repo writes the compiled files itself: its nodes go into the layout tree of a copy of the game's own compiled layout.
- `patch.ts` `LayoutPatch`: nothing of Valve's is stored in the repo; layout edits and the class table are applied to the user's own extracted copy at build time.
- `build.ts` `scripts`: the build refuses a script that holds a purchase listener, a focus call, or a listener or panel on a card; none of these is ever part of the mod.
- `report.ts` `keepCopy`: the game writes console.log afresh at each start, so the report keeps a dated copy and the watcher's logs/sbh-live.log holds the lines from before a restart.
- `report-log.ts` `parseLog`: the mod's log lines are `SBH <kind> n/m: <json>` in the game's console.log; long values come in chunks and are joined back here.
- `kv3.ts` `T`: binary KeyValues3 version 5 encodes the RED2 and LaCo blocks of the game's compiled Panorama files; the format reference is ValveResourceFormat's BinaryKV3 (MIT).

## scripts/boxes-page.ts

- `boxes-page.ts` `centsOf`: reads a hover line such as `Label -1.65` as hundredths.
- `boxes-page.ts` `drawnOf`: every `SBH draft` line is one drawing of the plates, because a set is drawn again when an owned item or a bonus name is read.
- `boxes-page.ts` `drawOne`: the suggested card is the highest model score, the first slot on a tie, which is the card the plates would mark with no re-roll; the script exits 1 when a best-now line is not that card's box total.
- `boxes-page.ts` `drawings`: the caches both rules share are filled before any call is timed, so the printed added ms compare like for like.
- `boxes-page.ts` `abilityReplay`: replays the log's `SBH ability` lines a round at a time against the marks at the round's start; the script exits 1 when a round's marks are not its purchases.

## scripts/build.ts

- `build.ts` `menu`: the queue screen is the layout that defines the Play button; the draft is the layout whose top panel is the draft panel.
- `build.ts` `nameLayouts`: the layouts that print an item's name beside its icon; the names script is added to them.
- `build.ts` `picker`: the imbue picker is the popup with the four ability options.
- `build.ts` `stage`: only the mod's own files are packed, and the result is checked by decompiling it again.
- `build.ts` `VPK_040_BYTES`: the first release's vpk was 6,508,610 bytes; the build model may add at most 1 MB to it, which gives the cap.
- `build.ts` `gameCss`: every colour the stylesheet uses must be one the game's own stylesheets use, alpha aside; the old teal must appear nowhere.
- `build.ts` `draftBack`: the decompiled draft script must hold the engine, or the build stops.
- `build.ts` `gb`: the upload folder holds the zip and the pictures; its texts are the user's own and nothing is uploaded from here.

## scripts/comments.ts

- `comments.ts` `scriptComments`: uses the TypeScript parser's comment ranges on each leaf token, because a regex or the bare scanner misreads `//` inside strings and regex literals; JSDoc nodes are skipped as nodes and found as ranges.
- `comments.ts` `pythonComments`: a `#` counts only outside single, double and triple quoted strings.

## scripts/compile.ts

- `compile.ts` `AstPatch`: `style` is a resource name such as panorama/styles/sb_proof.vcss_c; `scripts` are included in order after `script`; `snippet` XML is appended as the last children of the layout's top panel.
- `compile.ts` `parseXml`: parses only the small XML subset the snippets use: elements and double-quoted attributes.
- `compile.ts` `NodeMaker`: builds nodes shaped like ones already in the tree (array and line/column shapes are cloned from it) and numbers new source lines after the highest in use.
- `compile.ts` `patchLayoutFile`: only the layout tree (LaCo block) changes; the other blocks stay as they were.
- `compile.ts` `minifyCss`: the game's compiled stylesheets carry no comments and the form `selector{name: value;}`.
- `compile.ts` `DepNames`: `source` is a source file name such as panorama/styles/sb_proof.css; `resource` is the resource name without _c; `rename` gives the compiler-version entry's old name and what it becomes.
- `compile.ts` `dependencies`: takes the RED2 dependency block of one of the game's files and renames it to describe one of the mod's.
- `compile.ts` `compileStyle`: writes PanoramaStyle version 3; the template can be any compiled game layout.
- `compile.ts` `compileScript`: writes PanoramaScript version 4, whose data block is the script text; the template is a compiled game script.

## scripts/draft-build.ts

- `draft-build.ts` `draftScript`: the bundle carries one version, the mod's, so comment lines of the app's engine that date a change by an app version are cut; the tests use this build too.

## scripts/draw-rules.ts

- `draw-rules.ts` `TEAM_PLAYERS`: players a side is not in the game's files; every match in build/train/picks.jsonl.gz has 4 players per team.
- `draw-rules.ts` `CARDS_PER_SET`: one player sees 3 sets of 3 cards in a round.
- `draw-rules.ts` `drawRules`: an item is Good for a hero when its pick rate in any phase of m_PopularItems is above its tier's threshold; the highest phase fit the 858 logged cards best (335 Good against 338 expected). `heroIds` comes from each hero's m_HeroID.

## scripts/extract.ts

- `extract.ts` `EXTRACTED`: the gitignored folder gets the game's decompiled panorama tree, raw compiled copies the build rewrites, the item table (icon class, type, tier, active), and generic_data and heroes for data/draw-rules.json.

## scripts/fetch-imbue.ts

- `fetch-imbue.ts` `ImbueRow`: `ability` is an ability id as in the app's abilities.json.
- `fetch-imbue.ts` `rowsOf`: deadlock-api.com is asked once per hero and the window starts where the app's data starts (2026-11-26 UTC); a row with no ability (bucket 0) is not an imbue.

## scripts/golden.ts

- `golden.ts` `--diff`: compares what the player would see (call, plate cells, hover lines, re-roll box, `SBH draft` line, pill marks for heroes with a high-elo order) with the recorded file and exits 1 on any difference.

## scripts/install.ts

- `install.ts` `INSTALL_NAME`: a direct install, for when the Mod Manager's Add Local Mod is not used, adds this one file to game\citadel\addons and touches nothing else.

## scripts/judge-capture.ts

- `judge-capture.ts` `LOOP_OUT`: one folder per module with numbered lines so a judge can cite `file:line`; the judge reads at most 60,000 characters of a file and drops the rest without a word, so a longer file stops the capture.

## scripts/kv3-lz4.ts

- `kv3-lz4.ts` `lz4Store`: writes a valid LZ4 block that stores the input as one run of literals, with no matches.

## scripts/kv3-read.ts

- `kv3-read.ts` `Header`: `end` is where the two compressed buffers start.
- `kv3-read.ts` `readHeader`: the header fields read in order include the uncompressed total, the compressed total, the blob bytes and the block compressed sizes.
- `kv3-read.ts` `readStrings`: buffer 1 holds the strings in the 1-byte lane, then the string count and auxiliary values.
- `kv3-read.ts` `TreeReader`: buffer 2 holds the object lengths, the value lanes and the types.

## scripts/kv3-write.ts

- `kv3-write.ts` `pack`: lays the lanes out one after another, each padded to its element size; empty lanes take no room.
- `kv3-write.ts` `typedArray`: the header's node count leaves typed-array elements out.
- `kv3-write.ts` `writeKV3`: a version 5 block using the LZ4 method with stored, literal-only blocks: like the game's own files minus the matching.

## scripts/kv3.ts

- `kv3.ts` `Node`: the reader keeps every node's exact binary type so a tree read from a game file is written back the same way; `keys` has the same length as `items`, and `sub` is a typed array's element type.
- `kv3.ts` `Doc`: `format` is the 16-byte format id from the header, kept as read.
- `kv3.ts` `Stats`: header counts and sizes, kept for comparing a rewrite with the original.
- `kv3.ts` `NO_PAYLOAD`: types that carry no payload; the type byte is the whole value.

## scripts/kv3text.ts

- `kv3text.ts` `Kv3`: the text form is Source2Viewer's `-d` output of a .vdata_c; `resource_name:"x"` and other prefixed strings become 'x'.

## scripts/lbfgs.ts

- `lbfgs.ts` `Minimized`: `gradMax` is the largest absolute gradient entry at the end.
- `lbfgs.ts` `direction`: the two-loop recursion; writes d = -H g from the stored steps.
- `lbfgs.ts` `remember`: keeps a step s and gradient change y only when they curve the right way, and only the newest `m`.
- `lbfgs.ts` `lineSearch`: backtracking (Armijo) along d.
- `lbfgs.ts` `minimize`: `fg(x, g)` returns f(x) and writes the gradient into g; when d is not a descent direction the history is dropped and the search restarts from the gradient.
- `lbfgs.ts` `softplus`: log(1 + e^z) without overflow.

## scripts/lib.ts

- `lib.ts` `GAME`: Deadlock's install folder as WSL sees it; override with DEADLOCK_DIR.
- `lib.ts` `APP`: copies of the Electron app's engine and data files from branch electron-app, kept under vendor/app; override with APP_DIR.
- `lib.ts` `etStamp`: the US Eastern wall clock as `2026-12-07 01:42`, or `2026-12-07-0142` for a file name.
- `lib.ts` `STAMP`: when the build was made (ET), shown on the menu line and in the `script` log line to tell two builds of one version apart; SBH_STAMP fixes it for byte comparisons.
- `lib.ts` `sha256Big`: hashes a big file without loading it whole.
- `lib.ts` `addonState`: only files directly inside the addons folder; replays and other folders are left out.

## scripts/old-rules.ts

- `old-rules.ts` `Rules`: 5 is the engine's own rows, 6 adds the enhanced win-rate rule, 7 shrunk win rates and the second-card mark, 8 weighs rows by `Scoring`, 9 orders by the fitted table, 10 adds pair terms. 11 to 14 change only the display.
- `old-rules.ts` `ENHANCED_WINS_MIN`: enhanced picks a hero's row needed before the raw enhanced win rate was read; it is the engine's own minimum.
- `old-rules.ts` `belowAverageRow`: under rules 7 an item under the hero's average loses the whole gap, not the gap times its pick share.
- `old-rules.ts` `unbackedRow`: under rules 5 to 7 the popularity that neither wins nor the kit back was a row of its own.
- `old-rules.ts` `rawRate`: under rules 6 the enhanced win rate was the raw rate of a row with ENHANCED_WINS_MIN matches or more.
- `old-rules.ts` `engineReroll`: rules 5 and 6 took the engine's own re-roll call, its gain worked out again when a rule moved a score.
- `old-rules.ts` `drawReroll`: rules 7 used the game's draw as today, each card moved by its win row less its unbacked popularity.
- `old-rules.ts` `ruleCallAs`: every rule set from the weighed rows on shares today's rule call; the mod itself runs only the current set (`callFor` in src/draft/call.ts).
- `old-rules.ts` `callFitted`: takes the highest fitted utility, names a second card within CLOSE_PROB, and shows utilities at 2 decimals; the rule's rows and re-roll call stand. Null when a card is unread or unscored, and the rule call then stands whole.
- `old-rules.ts` `modelRows`: each row sums its inputs' terms w x (x - mean) / sd in hundredths. `Enhanced` counts from 0 so a plain card has none and its centring constant sits in `Other`; the rounding gap goes onto the largest row and rows at 0 are dropped.
- `old-rules.ts` `heroRows`: first `<Hero> tier <letter>` at the plain item's H, the same in every draft and kept at 0.00 too, then only what this draft adds. The rounding gap goes onto the largest draft row so the tier row stays the item's own number.

## scripts/patch.ts

- `patch.ts` `rootTag`: the tag of the layout's top panel, such as CitadelItemDraftPanel.
- `patch.ts` `script`: an s2r:// path; a <scripts> block is created when the layout has none.
- `patch.ts` `snippet`: placed as the last children of the top panel so it draws over the rest.
- `patch.ts` `stripBanner`: the compiler wants layout XML with no decompiler banner.
- `patch.ts` `badUiStrings`: UI strings must not carry an exclamation mark, emoji, em dash, arrow or middle dot.

## scripts/pictures.ts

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

## scripts/report-analyse.ts

- `report-analyse.ts` `DraftRow`: `load` is the game start the draft belongs to (1 is the first `start` line); `modTie` is the card marked beside the take, '' when none; `now` is what the build running the report calls.
- `report-analyse.ts` `revealMs`: ms from the third card's reveal to the plates; null on old logs or when no reveal was seen.
- `report-analyse.ts` `Analysis`: `slots` holds each grid slot's last naming route; `version` is the last `start` line's; `extra` covers bonus pictures, buyable points and cost outside drafts.
- `report-analyse.ts` `DIAG_KINDS`: the line kinds REPORT.md prints whole under Diagnostics: what one match says about hover, pips, card timing and script cost.
- `report-analyse.ts` `imbueRow`: made on first sight of an item on a hero; later lines of the same item only mark the picker.
- `report-analyse.ts` `takeDraft`: a first draft past round 1 or choice 1 means the script started mid-match after a game restart, so the earlier lines are only in the watcher's copy.

## scripts/report-choices.ts

- `report-choices.ts` `Choice`: `did` is `take <card>` or `re-roll`.
- `report-choices.ts` `choicesOf`: a set's last `draft` line is its reads, since a redraw carries items and bonus names read since. The outcome is that draft's `pick` line, or a re-roll when the next draft has the same round and choice with other cards; the set keeps the re-roll count it opened with.
- `report-choices.ts` `followed`: true for the card to take, the card marked beside it as a close call, or the re-roll.
- `report-choices.ts` `choiceKey`: time, hero, cards and what was done identify one choice in any log that holds it.
- `report-choices.ts` `withNamedLog`: a choice both hold takes the named log's name and draft number, so a log kept under plans/ is found by name even when a saved log is a longer copy of it.
- `report-choices.ts` `savedChoices`: logs are read oldest first; a choice two logs both hold counts once.
- `report-choices.ts` `Played`: `rules` holds the two builds' rules, earlier first; a call counts as followed for either card of a close call, and separately by the first card only.

## scripts/report-drafts.ts

- `report-drafts.ts` `PLAN_DRAFTS`: the log and drafts the report always reads.
- `report-drafts.ts` `Screen`: follows the screens format of docs/report-style.md in claude-config: a title, a one-sentence Answer, and lines that are each a full sentence.
- `report-drafts.ts` `tiedNames`: cards tied for the first card at 2 decimals, the first card first.
- `report-drafts.ts` `AbilityOrdersFile`: what the Ability order screen reads of data/ability-orders.json (npm run abilities); `model` lists heroes with no order of `min` matches, which keep the model's marking.
- `report-drafts.ts` `highEloScreens`: reads data/yardstick.json as npm run yardstick:full wrote it; the first screen is the title screen and the Ability order screen comes last when the orders file is there. No account id is read or printed.
- `report-drafts.ts` `screensMd`: the title line is `# High-elo drafts`, the date and the title; each other screen is a heading one level lower, and REPORT.md's section sits one level lower again.

## scripts/report-engine.ts

- `report-engine.ts` `AppCall`: scores are at 2 decimals, null for an unread card.
- `report-engine.ts` `loadCommittedOnly`: loads from committed files with no extracted game files; the class table stays empty, which no call reads.
- `report-engine.ts` `shipped`: the older rules use data/fit-059.json; otherwise the table this checkout's mod carries (data/fit-0510.json when it exists); null when there is none.
- `report-engine.ts` `callAtVersion`: later builds only changed the display, so a log replays under the rules of the build that wrote it; the first builds differ in popularity and build-fit weight, and the unbacked rule came one build later.
- `report-engine.ts` `appEngine`: old builds ran at popularity weight 1.0 with no build fit or bonus picture, later ones at half that with the model and pictures, so old logs still compare like for like.
- `report-engine.ts` `callOnAs`: starts from a rule call already worked out, so one set under several rules pays for the rule call once.
- `report-engine.ts` `ImbueLookup`: matches and wins come from data/imbue.json; [] when there are none.
- `report-engine.ts` `fullDataOnce`: loaded once because the report's Infernus table and gap list both read it.

## scripts/report-log.ts

- `report-log.ts` `LogValue`: which fields are present depends on the line's kind, and only those the scripts read are named; `ability` is a bar number on an ability line and an ability name on an imbue line.
- `report-log.ts` `Line`: `at` is the clock text (`12/07 11:27:01`), '' when the line has none; `value` is null when the JSON did not parse or a chunk is missing.

## scripts/report-marks.ts

- `report-marks.ts` `ModelEval`: data/model-eval.json, the build model's held-out agreement.
- `report-marks.ts` `beforeMarks`: true for logs written before the ability marks existed.
- `report-marks.ts` `MarkExtras`: `marked` counts pills on each draft's first pips line; `buyableBy` says whether buyable came from the game's pill classes or the unlock order, since older logs carry no class; `idle` is null when the log does not tell.
- `report-marks.ts` `readBonus`: a redraw of the same draft counts too, as the tooltip names a bonus item only once the cursor is on it.
- `report-marks.ts` `readPips`: at a draft the game shows no pill as buyable yet and the marks are the whole round's plan, so a pill above a marked one counts. With no class logged, a pill is buyable only when the one below it is bought.
- `report-marks.ts` `readPerf`: old logs have no hidden count, so the span before the first round label counts as outside drafts.
- `report-marks.ts` `advisedRanks`: ranks by the engine's base score at popularity weight `w`, less `share` of the popularity that neither wins nor the kit back; 0 means no such rule.
- `report-marks.ts` `infernusTable`: Infernus's tier-4 items at full popularity weight, at half, and as the current build ranks them (a fifth, less unbacked popularity).
- `report-marks.ts` `WinnerPicks`: data/winner-picks.json, how often each hero's winners picked each item.
- `report-marks.ts` `gapList`: lists items whose advised rank and winners' pick rank differ by 5 places or more; winners in the top quarter by badge when the data has a badge, else every winner.

## scripts/report-md.ts

- `report-md.ts` `WITCHMAIL_DRAFT`: the match whose draft called enhanced Vampiric Burst over Witchmail (Solomon).
- `report-md.ts` `PRISM_DRAFT`: the same match's draft where a re-roll was called on Prism Blast.
- `report-md.ts` `plateDelay`: `<min>-<max> ms` over the drafts' first draws, redraws left out.
- `report-md.ts` `fit`: the phone screens hold at most 10 screens of at most 60 words; the longest value is cut until the label lines fit.
- `report-md.ts` `screens`: every line is `Label: value`; one screen per imbue suggestion (at most 4 when drafts differ too), the differing drafts in what is left.
- `report-md.ts` `differed`: a pick of either card of a close call follows the call.
- `report-md.ts` `highElo`: the log the screens name may be kept only under plans/ (gitignored) or in logs/ inside a longer copy of the same session; its choices count once.

## scripts/report.ts

- `report.ts` `screenHtml`: a page exactly one phone screen tall: 390x844 css px, 780x1688 at 2x.
- `report.ts` `chooseLog`: uses the watcher's file when it holds more mod lines of the same sitting; a watcher file whose last line is older than console.log's first is an earlier match and is never used.

## scripts/resource.ts

- `resource.ts` `Block`: a compiled Source 2 resource file (`*_c`) is a 16-byte header, a block table, then the blocks.
- `resource.ts` `writeResource`: blocks start on 16-byte boundaries, as in the game's files.
- `resource.ts` `panoramaData`: a Panorama DATA block is the CRC of the text, the image list (empty here), then the text.

## scripts/setup.ts

- `setup.ts` `Source2Viewer-CLI`: the Linux x64 build is downloaded into the gitignored tools/ folder.

## scripts/slim.ts

- `slim.ts` `cssClasses`: item class name to its top-level `m_strCSSClass` in the user's decompiled abilities.vdata, '' when it has none.
- `slim.ts` `imbueFlags`: true when the item cannot go on ability 4, for every item whose `m_TargetAbilityEffectsToApply` is an imbue flag.
- `slim.ts` `imbueData`: only imbue items and only the hero's own four abilities, by bar number.
- `slim.ts` `PLAIN_FIT_FILE`: the older table; the mod carries the new logit's table that npm run qualifying writes when it exists.
- `slim.ts` `abilityOrders`: read from data/ability-orders.json (npm run abilities); {} before that file is made.
- `slim.ts` `pillRoundsOf`: the app's `tiers` come as [tier 3, tier 2, tier 1]; null with no reliable order.
- `slim.ts` `idIndex`: hands out each item id's place in the shared id list the packed rows point into.
- `slim.ts` `heroStats`: the enhanced rows pooled over all heroes are stored once.
- `slim.ts` `slimData`: the trained model file's own version number is read by nothing in the mod and stays out of it.

## scripts/tells.ts

- `tells.ts` `TEST_SHARE`: test lines per line of code under test above which the tests outweigh what they cover.
- `tells.ts` `DUP_LINES`: shorter repeated runs are mostly imports and closing braces.
- `tells.ts` `NUMBERED`: matches names that carry a version or rule-set number, such as `call058`, `cardsOf10`, `SCORING_057`, `rules8`.
- `tells.ts` `unusedExports`: a file that names its own export elsewhere in its body still counts it as unused unless another file names it.
- `tells.ts` `unreachableFiles`: a script is reachable when something imports it, package.json runs it or AGENTS.md names it.
- `tells.ts` `duplicateBlocks`: compared with whitespace collapsed.

## scripts/uninstall.ts

- `uninstall.ts` `INSTALL_NAME`: removes exactly the file the direct install added, and only when it is this mod's own build.

## scripts/watch.ts

- `watch.ts` `keeps`: a kept line is a mod line or any Panorama script line.
- `watch.ts` `State`: `offset` is always the end of a whole line; `head` is the source's first bytes in hex, and a different start means the game wrote a new file.
- `watch.ts` `raw`: every line of the source, kept or not, so after a crash the game's last lines are here even once the game has started again.
- `watch.ts` `poll`: a missing source means the game is not running or the drive is absent, so it tries again next time; half a line waits for the rest, and a line longer than a chunk is not a probe line.

## scripts/zip.ts

- `zip.ts` `zipOne`: a one-file deflate zip so the build needs no zip program; header fields in order are version needed, UTF-8 name flag, deflate, time, and date 1980-01-01.
- `zip.ts` `central`: the 14 zero bytes are comment length, disk, attributes and local header offset 0.
