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

- `ability-orders.ts` `ORDER_MIN`: a hero's leading order ships when this many matches used it; under it the hero keeps the build-fit model's marking.
- `ability-orders.ts` `OrderCount`: the round per pill, where a pill is ability * 3 + tier - 1, with how many matches used the order and how many won.
- `ability-orders.ts` `ranked`: most matches first, then more wins, then the order whose lower slots come in earlier rounds.
- `ability-orders.ts` `lowerSlotsFirst`: decided by the first pill, in bar order, that the two orders put in different rounds.
- `ability-orders.ts` `setsOf`: a point belongs to the first round whose summed points (6, 12, 17, 22, 32) cover the summed cost so far; inside a round the walk is by cost, then slot, as `orderPlan` walks.
- `ability-orders.ts` `roundsPlayed`: a round is closed when a later round's points were spent, or every point of the match was.
- `ability-orders.ts` `Row`: `seq` holds tokens in the order picked: item ids and ability points.
- `ability-orders.ts` `HeroRow`: `abilities` are ability class names; the first four are the bar.
- `ability-orders.ts` `scoreRow`: each round is scored on the picks before its first point, which is what the mod has seen when that point is about to be bought.
- `ability-orders.ts` `agreementOf`: orders are counted from matches below FIRST_TEST and scored on later matches. A round is a hit when the pills marked at its first purchase equal the pills bought with its points; `pipPlan` and `orderPlan` are scored on the same rounds.

## scripts/train/calls-proof.ts

- `calls-proof.ts` `BEFORE`: data/calls-before.json: the calls of the build before this one on every proof set (packed, null where it made none), on the logged drafts, and a hash of the proof sets' keys. It was made once by running that build's code from a git worktree on the reads `--reads <file>` writes; the proof stops when the hash does not match today's sets.
- `calls-proof.ts` `proofRows`: every set of the frozen, fresh and New Test matches in a fixed order, re-rolled sets included, because the re-roll agreement needs them.
- `calls-proof.ts` `logReplay`: replays every draft line of every saved log: no call may be take with the expected best above the best now, and a set whose best two scores are closer than the margin must be a tie.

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

- `fit-tables.ts` `main`: `npm run qualifying`: fits the recipe on old-window Fit and writes data/fit-table.json with the facts the proof prints (counts, L2, pair scale, tie margin, which table ships). Matches after Dec 10 are never part of Fit, however many the fetch brought.
- `fit-tables.ts` `fitRecipe`: the one fit both `npm run qualifying` and `npm run loop:score` make. `L2` and `PAIR_SCALE` are no longer picked on the holdout: the agreement loop scores a change to them on 5 folds of Fit, which sees about 0.15 points where the holdout saw 0.3.
- `fit-tables.ts` `SHIPPED_BEFORE`, `SHIP_SES`: the table shipped before the refit. The refit ships unless its fresh Test Y1 is below that table's by more than 2 paired match-cluster SE; fresh Test alone cannot tell a difference under about 1 point, so a bare "lower" would keep the old table on noise.
- `fit-tables.ts` `tieMarginOf`: read per bin: of TIE_GRID, the largest margin whose own tenth-wide bin has the top card kept within TIE_SES SE of half the holdout sets; the first when none is. Read over every set under the margin instead, the first bin outside 2 SE would end the search (0.1 on the first refit, where the 0.1 to 0.2 bin was 55.8% of 382 sets and the 0.2 to 0.3 bin 54.9% of 406).
- `fit-tables.ts` `sharesIn`: one row per margin bin; `sharesUnder` is the same over all sets under the margin. The proof prints both.

## scripts/train/fit.ts

- `fit.ts` `HOLD_SHARE`: the newest share of Fit matches the penalty is chosen on; the final fit uses every Fit match.
- `fit.ts` `MAX_ITER`: the fits on the 30,998 Fit sets converge in under 500 iterations.
- `fit.ts` `LossSets`: `ow` is where the input weights start in x.
- `fit.ts` `fit`: a conditional logit where a card's utility is its strength on the hero plus its strength across heroes plus weighted context inputs; weights are rounded at the steps the mod carries, so the table scored is the table shipped.
- `fit.ts` `tiedTop`: cards equal to the highest utility at 2 decimals are tied for first.

## scripts/train/loop-score.ts

- `loop-score.ts` `main`: `npm run loop:score`, the Metric of the agreement loop (plans/PLAN.md "Judged loop", number mode). It scores HEAD and prints the score as the last line; exit 0 always, because the loop script reads a non-zero exit as a crash.
- Y1: 5 folds of old-window Fit, fold = rank of the match id mod 5, each fold called by `fitRecipe` on the other four, packed and unpacked first so the table scored is the table the mod would carry. No re-roll deal runs for Y1; the first card does not depend on it.
- Re-roll agreement: `callFor` with the fold-0 table on 1,000 fold-0 sets with a re-roll left (seed 14), a set counting when the player re-rolled or kept a card. Deals are seeded per set, so two commits see the same deals.
- `resultOf`: the per-set results go to build/loop-score/<commit>.json and a stored commit is never scored twice (Capture and Metric of one candidate share one run). A tree with uncommitted changes is scored into `uncommitted.json` and pairs with HEAD.
- `reference`: the nearest ancestor with a stored result. The loop keeps on a bare "higher", so the keep margin is in the number: score = reference score + dY when |dY| is at least 2 paired SE + dR when |dR| is at least 2 paired SE. A gain inside the noise leaves the score where it was and the candidate is not kept.
- `guardFaults`: `--guard`. The start commit is the end of the reference chain. Fails when SCORE_FILES or the drafts file differ from it (a candidate must not edit its own yardstick), when re-roll is called on under half or over twice the players' share of the sample (never calling re-roll agrees with players more than any real rule, so the label could be silenced for points), or when the packed fold-0 table grew over 40,000 bytes (48,175 are left under the vpk cap).
- `setsFile`: the feature-set cache, see fit-sets.ts. `LOOP_JOB` and `LOOP_SETS` tell the forked processes which of the three jobs (sets, fits, rerolls) to serve.
- Frozen and fresh Test are never read here; they have chosen things in every release and are read once after the loop.

## scripts/train/loop-stats.ts

- `loop-stats.ts` `clusterRate`: a share over sets with a bootstrap SE of 200 resamples of whole matches (sets of one match are not independent).
- `loop-stats.ts` `pairedGain`: the difference per set on the rows both commits scored; pairing is what brings the SE of a Y1 gain from about 0.3 to under 0.1.
- `loop-stats.ts` `slicesText`: the Capture file `slices.md`, read before each round to pick hypotheses: Y1 by round, tier of the kept card, margin, Enhanced and hero, re-roll agreement by round and by what the player did, each with its set count and its gain over the reference.

## scripts/train/proof-stats.ts

- `proof-stats.ts` `Packed`: [item ids tied for first, the tie's second card or -1, 1 for a re-roll call, the scores in cents].
- `proof-stats.ts` `SLICES`: the two kinds of set the research found the call weakest on; a set is put in a slice by the new call's scores for both columns.
- `proof-stats.ts` `calibration`: per group the mean predicted keep share (softmax of the fitted scores) against the share kept, with the SE of the kept share.
- `proof-stats.ts` `rerollAgreement`: on sets with a re-roll left: how often the call (re-roll or not) is what the player did; `never` is the same for a caller that never re-rolls.

## scripts/train/proof-text.ts

- `proof-text.ts` `proofText`: `failed` lists each acceptance check the numbers miss; calls-proof.ts exits 1 when it holds any.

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

## scripts/train/replays/rebuild.ts

- `rebuild.ts` `WANT`: a cap on the matches read; unset means as far as the fetch got, and a cache without read.json reads 500.
- `rebuild.ts` `earlierFrom`: the kept form is the count below the window followed by the ids inside it.
- `rebuild.ts` `ReadResult`: `missing` names cache files the rebuild needed and did not find, in which case nothing is written; `passed` counts matches with no metadata items or a demo that is not ok.
- `rebuild.ts` `readCaches`: matches are taken in the fetch's order (order.json) as far as the fetch worked through it (read.json), passing over the same matches the fetch did.

## scripts/train/sets.ts

- `sets.ts` `SetRow`: `p` is the player's index in the match's player list; `rerolls` is as the set opened; `min` is game time in minutes, which the mod does not read.
- `sets.ts` `tokensOf`: the tokens the build-fit model was trained on: ability points as -(bar * 3 + tier), draftable items bought plain.
- `sets.ts` `rowsOf`: re-rolls left is the round's allowance less the sets marked rerolled before it in the round; owned items are draftable items bought before the set's first tick in game time and not sold by then.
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
