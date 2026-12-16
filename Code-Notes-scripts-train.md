# Code Notes: scripts/train

> What the code under `scripts/train/` (replay reading, fits, yardstick, the Python trainers) cannot show: reasons, API limits, where numbers come from.
> The code carries no comments. Add or change an entry here in the same change as the code it is about.
> Entry form: file, symbol, fact. Other pages: Code-Notes-src, Code-Notes-scripts, Code-Notes-tests.

## Constraints

- `sets.ts` `FIRST_TEST`: the first Test match of the old window; matches below it are Fit, the rest Test, and no fit, table or ability order may read a match from it on.
- `read-match.ts` `BADGE_MIN`: a player qualifies with badge 70 or more from /v1/players/rank, or a Street Brawl win rate of 55% or more over 100 or more games, and 10 or more earlier games on the hero.
- `fetch.ts` `DIR`: account ids stay in build/; nothing written to data/ or the drafts files' consumers holds one. `SBH_DRAFTS_DIR` points the caches elsewhere, which the restart test uses.
- `fetch.ts` `get`: hero-stats and metadata share a budget of 65,000 MB read per IP per hour, and a hero-stats call of 200 accounts reads about 22 MB. It waits out 429 and 503 for up to three hours and retries network errors 10 times.
- `read-match.ts` `waitBeforePost`: no hour may hold more than 200 demo queries per IP, counted over both windows, and queries are `gap` ms apart.

## scripts/report/high-elo.ts

- `high-elo.ts` `Model`: `context` is empty for the per-card fit.

## scripts/train/ability-orders.ts

- `ability-orders.ts` `ORDER_MIN`: a hero's leading high-elo order ships when this many matches used it; under it the hero keeps the build-fit model's marking.
- `ability-orders.ts` `leadingOrders`: a hero's order is the one `winOrders` (rounds/orders.ts) names when any order of the hero was played in 2,500 or more Fit matches of the public rounds; else the leading high-elo order of qual-meta, which is what shipped before, stays.
- `ability-orders.ts` `OrderCount`: the round per pill, where a pill is ability * 3 + tier - 1, with how many matches used the order and how many won; `rate` is the player-adjusted round-win rate when the order came from round wins.
- `ability-orders.ts` `ranked`: most matches first, then more wins, then the order whose lower slots come in earlier rounds.
- `ability-orders.ts` `lowerSlotsFirst`: decided by the first pill, in bar order, that the two orders put in different rounds.
- `ability-orders.ts` `setsOf`: a point belongs to the first round whose summed points (6, 12, 17, 22, 32) cover the summed cost so far; inside a round the walk is by cost, then slot, as `orderPlan` walks.
- `ability-orders.ts` `roundsPlayed`: a round is closed when a later round's points were spent, or every point of the match was.
- `ability-orders.ts` `Row`: `seq` holds tokens in the order picked: item ids and ability points.
- `ability-orders.ts` `HeroRow`: `abilities` are ability class names; the first four are the bar.
- `ability-orders.ts` `scoreRow`: each round is scored on the picks before its first point, which is what the mod has seen when that point is about to be bought.
- `ability-orders.ts` `agreementOf`: scored on high-elo matches from FIRST_TEST on. A round is a hit when the pills marked at its first purchase equal the pills bought with its points; `pipPlan` and `orderPlan` are scored on the same rounds. An order picked by round wins is not picked to agree, so this number is reported and does not choose.

## scripts/train/calls-proof.ts

- `calls-proof.ts` `BEFORE`: data/calls-before.json: the calls of the release before this one on every proof set (packed, null where it made none), on the logged drafts (`logged`, and `drafts`: every logged draft line with that release's call, tie and scores, read by rounds/report.ts), and a hash of the proof sets' keys. It was made by running that release's code from a git worktree on the reads `--reads <file>` writes; the proof stops when the hash does not match today's sets. When a release's first attempt leaves the call unchanged, the file is written from that tree instead, before the call changes. `proofKey` (sets.ts) is the key the hash is made of; report/fresh-page.ts uses it to find a set's place in `calls`.
- `calls-proof.ts` `proofRows`: every set of the frozen, fresh and New Test matches in a fixed order, re-rolled sets included, because the re-roll agreement needs them.
- `calls-proof.ts` `logReplay`: replays every draft line of every saved log: no call may be take with the pick gain above the keep value, and it counts the sets whose runner-up carries the close mark.
- `calls-proof.ts` `main`: the call is now made from round wins, not from what high-elo players kept, so agreement with those players is a description of the call, not a target. Each check that is not met is printed as reported and not enforced, and the script exits 0.

## scripts/train/fit-pairs.ts

- `fit-pairs.ts` `MIN_PAIR_SETS`: Fit sets a pair term must be offered in to get a weight.
- `fit-pairs.ts` `fitX`: the penalty is l2 / 2 x the sum of squared weights, the same as `fit` in fit.ts, with the pair terms added.

## scripts/train/fit-sets.ts

- `fit-sets.ts`: everything that turns a replay row into the fit's inputs. It is its own file because `loop-score.ts` caches the feature sets under a hash of this file, src/draft/core, vendor/app and the drafts file: a change to the fit itself (fit-pairs.ts, fit.ts, fit-tables.ts) leaves the cache good, a change here or in the mod's reading rebuilds it (about 2 min on 3 processes).
- `fit-sets.ts` `MOD_INPUTS`: a card's x is the shipped fit's inputs, then the two new inputs the mod could read, then game time and the rare flag, which the mod does not read.
- `fit-sets.ts` `XCard`: `pairs` are named `e<enemy hero>|<card>` and `o<owned item>|<card>`.
- `fit-sets.ts` `XSet`: `kept` is the kept card's place, -1 when it is not known.
- `fit-sets.ts` `xCards`: starts from the mod's own reading (`pairedCardsOf` in src/draft/core/fit-table.ts) so the candidates score what ships; `min` and `rare` come from the replay only.
- `fit-sets.ts` `fitSetOf`: the rule call is made with rerolls 0 because the rule rows do not depend on the re-roll deal; the inputs still carry the set's real re-roll count.

## scripts/train/fit-tables.ts

- `fit-tables.ts` `main`: `npm run qualifying`: fits the pick model on old-window Fit sets as `npm run drafts:read` repaired them and writes data/fit-table.json with its facts (counts, L2, pair scale, tie margin, iterations, keep-set counts). The refit always ships. Matches after Dec 10 are never part of Fit.
- `fit-tables.ts` `fitRecipe`: the one fit both `npm run qualifying` and `npm run loop:score` make.
- `fit-tables.ts` `converged`: fits with the iteration cap doubled until L-BFGS stops before the cap, and logs `converged after I iterations, cap C`.
- `fit-tables.ts` `keepValues`: the keep values of `keepValue` (src/draft/core/call.ts), per round, from the pick gap (`replayGap`) of every Fit set with a re-roll left: set 3's is 0; set 2's is the mean of max(0, gap) over set-3 sets; set 1's is the mean of max(gap, set 2's value) over set-2 sets. The gaps come from the model fitted on the same sets.
- `fit-tables.ts` `workPart`: the table is written once without keep values so the workers that compute the gaps read the new fit, then again with them.
- `fit-tables.ts` `tieMarginOf`: read per bin: of TIE_GRID, the largest margin whose own tenth-wide bin has the top card kept within TIE_SES SE of half the holdout sets; the first when none is.
- `fit-tables.ts` `sharesIn`: one row per margin bin; `sharesUnder` is the same over all sets under the margin. The proof prints both.

## scripts/train/fit.ts

- `fit.ts` `HOLD_SHARE`: the newest share of Fit matches the penalty is chosen on; the final fit uses every Fit match.
- `fit.ts` `MAX_ITER`: the fits on the 30,998 Fit sets converge in under 500 iterations.
- `fit.ts` `LossSets`: `ow` is where the input weights start in x.
- `fit.ts` `fit`: a conditional logit where a card's utility is its strength on the hero plus its strength across heroes plus weighted context inputs; weights are rounded at the steps the mod carries, so the table scored is the table shipped.
- `fit.ts` `tiedTop`: cards equal to the highest utility at 2 decimals are tied for first.

## scripts/train/loop-score.ts

- `loop-score.ts` `main`: `npm run loop:score`. It scores HEAD and prints the score as the last line; exit 0 always.
- Y1: the shipped call on the old-window Fit replay sets, in 5 folds by rank of the match id mod 5. The win table is fitted on public rounds with these matches left out, so no fold refit is needed and every fold is called by the one shipped table. No re-roll deal runs for Y1; the first card does not depend on it.
- Re-roll agreement: `callFor` on 1,000 fold-0 sets with a re-roll left (seed 14), a set counting when the player re-rolled or kept a card. Deals are seeded per set, so two commits see the same deals.
- `resultOf`: the per-set results go to build/loop-score/<commit>.json and a stored commit is never scored twice. A tree with uncommitted changes is scored into `uncommitted.json` and pairs with HEAD.
- `reference`: the nearest ancestor with a stored result. score = reference score + dY when |dY| is at least 2 paired SE + dR when |dR| is at least 2 paired SE.
- `guardFaults`: `--guard` prints each check that fails (SCORE_FILES or the drafts file changed since the start commit, re-roll called on under half or over twice the players' share, the win table file over 40,000 bytes) as reported and not enforced. Agreement with high-elo players no longer decides what ships; the win table is judged by `npm run win:report`.
- Frozen and fresh Test are never read here.

## scripts/train/loop-stats.ts

- `loop-stats.ts` `clusterRate`: a share over sets with a bootstrap SE of 200 resamples of whole matches (sets of one match are not independent).
- `loop-stats.ts` `pairedGain`: the difference per set on the rows both commits scored; pairing is what brings the SE of a Y1 gain from about 0.3 to under 0.1.
- `loop-stats.ts` `slicesText`: the Capture file `slices.md`, read before each round to pick hypotheses: Y1 by round, tier of the kept card, margin, Enhanced and hero, re-roll agreement by round and by what the player did, each with its set count and its gain over the reference.

## scripts/train/named.ts

- `named.ts`: `npm run named`. data/named-calls.json holds the sets the user named a call on, each with the calls he accepts, and no account id. Each is replayed under every seed of `seeds`; a call passes only when all seeds give an accepted call. An entry with `firm` also misses when any card is marked close (he said firmly or only). An entry with `held` is left out of the run and scored only by `npm run named -- --held`, which is run once, when the loop has ended; no change to the call is chosen on those. The last line is `misses: <n>`, the loop's metric, and a miss exits 1; with `--score` it exits 0 whatever the count, because the judged loop reads the number and treats a failing metric command as broken. `source` says where the set came from: `Fresh <n>` entries are the drafts of the 0.5.18 fresh page, by its numbers, and `0519 draft <n>` those of the 0.5.19 page; a draft he did not fault accepts what that release called.

## scripts/train/proof-stats.ts

- `proof-stats.ts` `Packed`: [item ids tied for first, the tie's second card or -1, 1 for a re-roll call, the scores in cents].
- `proof-stats.ts` `SLICES`: the two kinds of set the research found the call weakest on; a set is put in a slice by the new call's scores for both columns.
- `proof-stats.ts` `calibration`: per group the mean predicted keep share (softmax of the fitted scores) against the share kept, with the SE of the kept share.
- `proof-stats.ts` `rerollAgreement`: on sets with a re-roll left: how often the call (re-roll or not) is what the player did; `never` is the same for a caller that never re-rolls.

## scripts/train/proof-text.ts

- `proof-text.ts` `proofText`: `failed` lists each check the numbers miss; calls-proof.ts prints them and exits 0.
- `proof-text.ts` `table`: a markdown table; rounds/report.ts writes its tables with it.

## scripts/train/qualifying-players.ts

- `qualifying-players.ts` `MetaPick`: one output line is { m, h, w, e: enemy heroes, p: [game_time_s, item_id, 0, upgrade bits] } with no account id; the window holds 484k Street Brawl matches.
- `qualifying-players.ts` `markWindow`: a hero that appears twice in one match cannot be joined to a picks line.
- `qualifying-players.ts` `metaPickOf`: picks lines join on match and hero; 'mismatch' means the two win flags disagree.
- `qualifying-players.ts` `need`: badges are fetched only where they decide, for an experienced player not already marked by win rate; that is the only network step, 500 accounts a call.
- `qualifying-players.ts` `picks.jsonl.gz`: per hero the newest 20,000 winning player-matches before the last 3 days train a one-layer GRU; the last 3 days are held out and scored top-1 and top-3.

## scripts/train/replays/fetch.ts

- `fetch.ts` `FROM`: the old window starts 2026-11-29 00:00 ET (EST, UTC-5) and runs to 12-06 ET.
- `fetch.ts` `FRESH_FROM`: the fresh window starts where the old one ends, 2026-12-07 00:00 ET.
- `fetch.ts` `SPARE`: the number of matches ranked exactly.
- `fetch.ts` `QUERY`: the research file's demo query ("Drafts inside replays").
- `fetch.ts` `WindowMatch`: `p` rows are [account, hero, team, slot].
- `fetch.ts` `AccountStats`: `heroes` maps a hero id to the count of games below the window's first match id, then the hero's match ids from there up to the window's last.
- `fetch.ts` `heroStats`: asked 200 accounts per call, 4 calls at once.
- `fetch.ts` `badges`: asked 500 per call; the rank endpoints allow 10,000 accounts a minute and 100,000 an hour.
- `fetch.ts` `itemsOf`: per-match metadata is served from S3 at 100 calls per 10 s per IP. The bulk endpoint gives the same items (checked on match 149525546, all 8 players) but draws on the hero-stats budget. A match the API cannot serve answers 503, not 404, and counts as missing after 2 minutes.
- `fetch.ts` `posted`: times of demo queries from both windows, because the hour's limit is per IP.
- `fetch.ts` `demo`: a demo query is never sent twice: a job in flight (pending.json) is polled, and a query is sent only when the hour's count allows it.
- `fetch.ts` `rank`: badges are fetched only where they can change the order (see `boundedOrder`). With SBH_FRESH_PARTIAL=1 the fresh window ranks on cached hero stats; an account without stats does not qualify, so the ranking only misses some matches.
- `fetch.ts` `demos`: read.json holds how far the order was worked through so drafts:read knows which caches must exist; a match without metadata items cannot give kept cards, so the next in rank takes its place without a demo query.
- `fetch.ts` `SBH_FRESH_FIRST`: the fresh window is ranked while the pool is fetched; once ranked, its first n matches with a demo come before the rest of the pool.
- `fetch.ts` `get`: an id range with no Street Brawl match answers 404; 8 requests run at once (the API allows 16), each worker walking its own match id range newest first from 2026-11-26.
- `fetch.ts` `newWindow`: `SBH_WINDOW=new` fetches up to NEW_DEMOS demos of matches after the fresh window into build/train/drafts-new.jsonl.gz, leaving out matches the other two files hold.

## scripts/train/replays/pair-pawns.ts

- `pair-pawns.ts` `TICKS_ASSUMED`: ticks per second when the result has no tick-rate column.
- `pair-pawns.ts` `NO_DRAFT`: the id a pawn shows while no draft is open.
- `pair-pawns.ts` `hexU32`: the demo gives little-endian hex strings such as `4f91272900000000`; numbers pass through.
- `pair-pawns.ts` `DraftSet`: `r` is the replay round shared by all pawns; `o` the three item ids (0 is an empty slot); `s` seconds on screen. `z` means the options went to zero under the same id, the game clearing a set once a card is taken.
- `pair-pawns.ts` `choice`: 4 - rr; the zero-id rr 3 set, an unscored choice 1, is not kept as a set.
- `pair-pawns.ts` `kept`: null when no option, or two or more, were bought in the set's window.
- `pair-pawns.ts` `ROUND_GAP_S`: a gap starts a new replay round when rr goes back up or it lasts over this. On the 546 fetched replays, gaps where rr did not go up lasted 17 s at most, and a new round's rr went up after 12 s or more.
- `pair-pawns.ts` `roundsOfPawn`: a pawn's rows run tick after tick inside a round and a round opens at rr 3 and counts down; round starts within 10 s across pawns are one round. The game round comes from purchases, not from here.
- `pair-pawns.ts` `PAIR_MIN`: a pawn pairs with a player only on 3 or more distinct option ids bought.
- `pair-pawns.ts` `pairPawns`: picks the one-pawn-per-player assignment that matches the most distinct option ids to purchases. A pawn whose player differs between best assignments is left out; `fwd` and `bwd` hold the best totals before and from pawn i per player mask.

## scripts/train/replays/read-match.ts

- `read-match.ts` `Purchase`: the metadata's [game_time_s, item_id, sold_time_s, upgrade bits]; the bits are upgrade_info >>> 16 and 3 means enhanced.
- `read-match.ts` `offsetOf`: game time is tick / rate plus the match's offset: the median, over paired sets with exactly one option bought, of that option's first purchase time minus the set's last tick / rate.
- `read-match.ts` `KEPT_AFTER_S`: a set's window runs from its first tick to this many seconds after its last.
- `read-match.ts` `creditSets`: a purchase inside two windows is credited to the later-opened set; the kept card is the one option credited, and none or two or more leave it unknown.
- `read-match.ts` `markRerolls`: a re-roll is a set with no purchase credited whose next set in the replay round has other options at the same rr.
- `read-match.ts` `PURCHASE_GAP_S`: a player's draftable purchases split into rounds at gaps over this many seconds.
- `read-match.ts` `ROUNDS_MAX`: a player with more purchase clusters than this is left out.
- `read-match.ts` `roundsOf`: a set's round is the cluster number of its kept purchase; with no kept card it takes the round of the nearest set of the same replay round that has one, else the cluster near its window's end.
- `read-match.ts` `DraftMatch`: one line of build/train/drafts.jsonl.gz; `offset` is null with no paired set of one option bought.
- `read-match.ts` `rankMatches`: most qualifying players first, the higher match id on a tie.
- `read-match.ts` `boundedOrder`: each match's qualifying count lies between its players marked by win rate (lo) and all with 10 or more earlier games (hi). Reading from the highest hi down stops once the n-th best count is over the next hi, so the rest need no badge.

## scripts/train/replays/repair.ts

- `repair.ts`: a replay's option slot can hold the id of the bonus item a card comes with, or of the owned part it uses, in place of the main item; such a set looked like three cards of unlike tiers. Rule 1: a slot whose id is a component of an item the player bought inside the set's window becomes that item (`fix: bought`). Rule 2, on credited sets: a slot whose tier is under the round's set tier and whose id is a part of exactly one item of that tier the player bought becomes it (`fix: part`). A slot holding 0 is filled from a buy of the set tier within 3 s of the set's close (`fix: filled`). A set still holding a 0 or tiers more than one apart is marked `bad` and kept in the file, so the re-roll counts of the sets after it stay right; `rowsOf` leaves it out.
- `repair.ts` `repairLow`: the bonus id a slot held is kept in the set's `bonus` (one entry a slot, 0 where none), because the player saw that bonus on the card; `sets.ts` `readsOf` gives it to the call as the card's named bonus, so the card is valued with that item and not the tier's average.
- `repair.ts` `setTiers`: the tiers a round's sets deal, from data/draw-rules.json; a set whose tier is under its round's rule is dropped with the `bad` ones.

## scripts/train/replays/rebuild.ts

- `rebuild.ts` `main`: rebuilds drafts, drafts-fresh and drafts-new from their caches and prints how many sets each repair rule fixed or dropped.
- `rebuild.ts` `WANT`: a cap on the matches read; unset means as far as the fetch got, and a cache without read.json reads 500.
- `rebuild.ts` `earlierFrom`: the kept form is the count below the window followed by the ids inside it.
- `rebuild.ts` `ReadResult`: `missing` names cache files the rebuild needed and did not find, in which case nothing is written; `passed` counts matches with no metadata items or a demo that is not ok.
- `rebuild.ts` `readCaches`: matches are taken in the fetch's order (order.json) as far as the fetch worked through it (read.json), passing over the same matches the fetch did.

## scripts/train/duel-values.ts

- `duel-values.ts` `main`: `npm run duel`. The damage model the round fit takes as an input: per hero and item, log of (gun DPS times effective health with the item) over (the same without). It reads the extracted heroes.vdata and abilities.vdata; only numbers go into data/duel-values.json.
- `duel-values.ts` `STAT_OF`: the item properties counted: weapon damage %, fire rate %, clip size (% and flat), bonus health (flat, % of base, max health %), bullet resist %. Only always-on properties count: a property with a condition (`ConditionallyApplied`, an active, a proc, a stack) is left to the fitted hero-item term, because its uptime is not in the data. An item with none of these gets 0.
- `duel-values.ts` `gunDps`: sustained DPS over a full clip and reload; a burst gun fires `burst` bullets per cycle with `burstGap` between them.
- `duel-values.ts` `effectiveHealth`: health over (1 - bullet resist), resist capped at 90%.
- `duel-values.ts` `statsOf`: `enhanced` reads the Enhanced values of the same properties (the game's upgrade bonus on the item).
- `duel-values.ts` `duelValue`: rounded to 3 decimals; 0 when a hero has no gun numbers.

## scripts/train/rounds/

- `lake.py`: the deadlock-api data lake holds match_player rows as parquet behind a DuckLake catalog. The catalog attaches, so base and delta files are both read, but a query through it took too long; the script asks the catalog for the file list and reads each file directly over https, one at a time, keeping Street Brawl rows of matches after the patch. Rows are grouped per match in 32 buckets by match id because one pass ran out of memory. It prints the row and match counts.
- `fetch.ts` `main`: `npm run rounds:fetch`. Runs lake.py with `uv run --with duckdb`, then turns each match into one line of `build/train/rounds/matches.jsonl.gz`. `--no-pull` skips the lake. The gzip stream is waited on (`drain`), because unbounded writes grew to 6.6 GB.
- `build.ts` `buildMatch`: a match is kept when it is Unranked, 4 against 4, its round winners end at 3 wins, nobody left, and the buy times split into as many windows as rounds. Each dropped match is counted under its reason.
- `build.ts` `windowStarts`, `BUY_GAP_S`: the 30 s cluster rule: draft buys more than 30 s after the one before start a new round's window. The pooled buys of all players are tried first, then the player's own.
- `build.ts` `ENHANCED_BITS`: `upgrade_info >>> 16 == 3` marks an Enhanced card, read on shop item ids only; the same bits on an ability id mean something else.
- `build.ts` `Owned`: [item id, Enhanced, the first round it is owned at the start of, the round it is gone from (9 = never)]. An item bought in round r's draft is owned in round r.
- `build.ts` `roundsOf`: one round per row: both teams' heroes and items at round start, the score before it, the winner.
- `read.ts` `windowOf`: Fit is start at or after the patch and match id below FIRST_TEST 149643942; Tune from there to Dec 10; Held-out from Dec 11 00:00 ET (`HELD_FROM`).
- `data.ts` `RoundSet`: typed arrays, eight seats per match, items as (item index, span) with the span packed as Enhanced, from and until; a Fit of 374,360 matches fits in under 1 GB. Replay-draft matches are left out of Fit so the replay drafts stay a clean check.
- `model.ts` `lossOf`: P(team 0 wins the round) = sigmoid of the difference of team sums of hero-by-round, hero-item, item-round and Enhanced terms, plus one weight times the summed duel values, a per-round weight on the score lead, and a per-player effect. The score lead and the player effects are controls and do not ship. With rank above 0, the dot product of summed hero vectors with the enemy's summed item vectors is added.
- `model.ts` `l2At`: the duel weight and the score-lead weights are not penalised; player effects carry their own L2 (4, fixed, not tuned); the rest carry the tuned L2.
- `model.ts` `scaleOf`: each parameter is divided by the square root of its curvature at 0 (a quarter of the rounds it appears in, plus its L2) before L-BFGS sees it. Without this the 897,518 player effects and the few hero terms differ so much in scale that 150 iterations did not come near the minimum.
- `fit.ts` `tuneL2`: first the player L2 of 256, 64, 16, 4 at the item L2 of 64, then the item L2 of 64, 16, 4, 1 at the player L2 kept, each fit started from the one before (`tuneOver`); the lowest Tune log-loss is kept. The player L2 is tuned because at a fixed 4 the 897,518 player effects fitted Fit to a log-loss of 0.492 a round against 0.630 on Tune, and Held-out predictions were too far from 50%.
- `fit.ts` `MAX_ITER` (rounds): 300, because the rank-8 fit still had a gradient of 8 at 150.
- `fit.ts` `tryRank`: the rank-8 hero against enemy item terms are kept only when Tune log-loss falls by more than 2 paired SE (match-clustered). When kept, the ranked fit is the shipped one: its vectors go into the table (`vecsOf`) and the bootstrap refits it; the facts record the gain either way.
- `fit.ts` `main`: `--bootstrap-only` reads the vectors and `fit-state.json` of an earlier run and redoes only the bootstrap and the table, since the fits before it take about an hour.
- `fit.ts` `cardScores`: the score of every hero, plain item and round with no enemy read; the tie margin and the sign cuts are taken over these.
- `fit.ts` `work`: the bootstrap: 24 refits on Poisson match weights, 60 iterations from the shipped fit, in worker processes, each written to build/train/rounds/boot/ so a restart skips the ones done. The first 6 seeds go on to 240 iterations.
- `fit.ts` `spreadOf`, `LONG_MOVE`: the SD of each card score over the refits. On the 6 long seeds the median spread at 240 iterations is compared with the one at 60; more than 10% apart and the 240-iteration spreads ship, else the 60-iteration spreads of all 24 seeds. data/win-se.json is the result (`packSe`), and the table's `tie` its median.
- `fit.ts` `reachOf`: per round, the Fit matches that reached it; it ships in the table and weights `winScore`.
- `fit.ts` `termsOf`: folds the duel weight into the hero-item and Enhanced terms; the Enhanced duel gain is the average over heroes, since the table has one Enhanced value per item.
- `fit.ts` `packed`: tries steps of 1/1000, 1/500, 1/250 and 1/100 logit and keeps the finest that fits 40,000 bytes.
- `stats.ts` `pairedGap`: mean per-round loss difference with an SE over matches.
- `report.ts` `heldOut`: reads Held-out, once per report: the full model against a hero-only model (hero-by-round, score lead and player terms, fitted at the same L2), with ten equal-count calibration bins.
- `report.ts` `offerSlope`: on the replay drafts, per item: x is the mean, over sets offering it, of the item's win value less the best other card's, y is the match-win rate of players offered it less that of players not offered it; the slope is weighted by offers and its SE comes from 400 Poisson resamples of matches. Being offered a card is dealt, not chosen, so the gap is not the player's taste.
- `report.ts` `differing`: every logged draft line replayed with the shipped call against `drafts` of data/calls-before.json.
- `orders.ts` `expectedRate`: a player's round-win rate in their other Fit matches, shrunk towards 50% by 20 rounds; an order's player-adjusted rate is 50% plus its round wins less the sum of its players' expected rates, per round.
- `orders.ts` `WIN_ORDER_MIN`: 2,500 Fit matches with the full order, the plan's floor.

## scripts/train/sets.ts

- `sets.ts` `SetRow`: `p` is the player's index in the match's player list; `rerolls` is as the set opened; `min` is game time in minutes, which the mod does not read.
- `sets.ts` `tokensOf`: the tokens the build-fit model was trained on: ability points as -(bar * 3 + tier), draftable items bought plain.
- `sets.ts` `gameFactsOf`: also the shop facts the repair reads (tiers, components, the set tiers of each round).
- `sets.ts` `rowsOf`: leaves out sets the repair marked `bad`; re-rolls left is the round's allowance less the sets marked rerolled before it in the round; owned items are draftable items bought before the set's first tick in game time and not sold by then.
- `sets.ts` `cardKey`: `<id>:1` enhanced, `<id>:0` plain.
- `sets.ts` `rng`: seeded so the SEs and the random scorer's Y2 are the same on every run.
- `sets.ts` `windowsOf`, `fitOf`: Fit is the old window's matches from PATCH on and below FIRST_TEST. Every match after the old and fresh windows is New Test, however many arrive; they wait for a later refit. Frozen and fresh Test matches are never fitted on.
- `sets.ts` `frozenOf`: a Test match read after the Test list was fixed is left out.

## scripts/train/workers.ts

- `workers.ts` `workerCount`: the mod's call takes about 115 ms a set, so other processes share the work: SBH_WORKERS, else the cores less one, at most 3; 0 for none.
- `workers.ts` `fromWorkers`: starts the calling script again once per worker with PART and the worker's number; each serves every n-th item (`servePart`) and the answers come back in item order.

## scripts/train/yardstick-full.ts

- `yardstick-full.ts` `Yardstick`: `unread` counts Test sets with a known kept card on which the mod makes no call, from an unread card or no data for the hero.
- `yardstick-full.ts` `scored`: Y1 is the share of sets whose kept card is among the cards tied for first; either-card also counts the close call's second card. SEs resample whole matches, so sets of one match move together.
- `yardstick-full.ts` `testRows`: a fixed order: the old window's sets from the first Test match on, then the fresh window's.

## scripts/train/yardstick-sample.ts

- `yardstick-sample.ts` `stratified`: each hero-round cell gets its share by largest remainder, then rows within a cell are drawn by seed.

## scripts/train/yardstick.ts

- `yardstick.ts` `FirstCard`: a hit reads the item ids tied for the call's first card at 2 decimals and the close call's second card.
- `yardstick.ts` `firstCard`: the card to take, else the best scored card, and any card level with it; null when the call names none.
