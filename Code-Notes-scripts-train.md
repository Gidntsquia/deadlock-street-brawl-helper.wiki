# Code Notes: scripts/train

> What the code under `scripts/train/` (replay reading, fits, yardstick, the Python trainers) cannot show: reasons, API limits, where numbers come from.
> The code carries no comments. Add or change an entry here in the same change as the code it is about.
> Entry form: file, symbol, fact. Other pages: Code-Notes-src, Code-Notes-scripts, Code-Notes-tests.

## Constraints

- `sets.ts` `FIRST_TEST`: the first Test match of the old window; matches below it are Fit, the rest Test, and no fit, table or ability order may read a match from it on.
- `drafts.ts` `BADGE_MIN`: a player qualifies with badge 70 or more from /v1/players/rank, or a Street Brawl win rate of 55% or more over 100 or more games, and 10 or more earlier games on the hero.
- `drafts-fetch.ts` `DIR`: account ids stay in build/; nothing written to data/ or the drafts files' consumers holds one. `SBH_DRAFTS_DIR` points the caches elsewhere, which the restart test uses.
- `drafts-fetch.ts` `get`: hero-stats and metadata share a budget of 65,000 MB read per IP per hour, and a hero-stats call of 200 accounts reads about 22 MB. It waits out 429 and 503 for up to three hours and retries network errors 10 times.
- `drafts.ts` `waitBeforePost`: no hour may hold more than 200 demo queries per IP, counted over both windows, and queries are `gap` ms apart.

## scripts/train/abilities.ts

- `abilities.ts` `ORDER_MIN`: a hero's leading order ships when this many matches used it; under it the hero keeps the build-fit model's marking.
- `abilities.ts` `OrderCount`: the round per pill, where a pill is ability * 3 + tier - 1, with how many matches used the order and how many won.
- `abilities.ts` `ranked`: most matches first, then more wins, then the order whose lower slots come in earlier rounds.
- `abilities.ts` `lowerSlotsFirst`: decided by the first pill, in bar order, that the two orders put in different rounds.
- `abilities.ts` `setsOf`: a point belongs to the first round whose summed points (6, 12, 17, 22, 32) cover the summed cost so far; inside a round the walk is by cost, then slot, as `orderPlan` walks.
- `abilities.ts` `roundsPlayed`: a round is closed when a later round's points were spent, or every point of the match was.
- `abilities.ts` `Row`: `seq` holds tokens in the order picked: item ids and ability points.
- `abilities.ts` `HeroRow`: `abilities` are ability class names; the first four are the bar.
- `abilities.ts` `scoreRow`: each round is scored on the picks before its first point, which is what the mod has seen when that point is about to be bought.
- `abilities.ts` `agreementOf`: orders are counted from matches below FIRST_TEST and scored on later matches. A round is a hit when the pills marked at its first purchase equal the pills bought with its points; `pipPlan` and `orderPlan` are scored on the same rounds.

## scripts/train/drafts-fetch.ts

- `drafts-fetch.ts` `FROM`: the old window starts 2026-11-29 00:00 ET (EST, UTC-5) and runs to 12-06 ET.
- `drafts-fetch.ts` `FRESH_FROM`: the fresh window starts where the old one ends, 2026-12-07 00:00 ET.
- `drafts-fetch.ts` `SPARE`: the number of matches ranked exactly.
- `drafts-fetch.ts` `QUERY`: the research file's demo query ("Drafts inside replays").
- `drafts-fetch.ts` `WindowMatch`: `p` rows are [account, hero, team, slot].
- `drafts-fetch.ts` `AccountStats`: `heroes` maps a hero id to the count of games below the window's first match id, then the hero's match ids from there up to the window's last.
- `drafts-fetch.ts` `heroStats`: asked 200 accounts per call, 4 calls at once.
- `drafts-fetch.ts` `badges`: asked 500 per call; the rank endpoints allow 10,000 accounts a minute and 100,000 an hour.
- `drafts-fetch.ts` `itemsOf`: per-match metadata is served from S3 at 100 calls per 10 s per IP. The bulk endpoint gives the same items (checked on match 149525546, all 8 players) but draws on the hero-stats budget. A match the API cannot serve answers 503, not 404, and counts as missing after 2 minutes.
- `drafts-fetch.ts` `posted`: times of demo queries from both windows, because the hour's limit is per IP.
- `drafts-fetch.ts` `demo`: a demo query is never sent twice: a job in flight (pending.json) is polled, and a query is sent only when the hour's count allows it.
- `drafts-fetch.ts` `rank`: badges are fetched only where they can change the order (see `boundedOrder`). With SBH_FRESH_PARTIAL=1 the fresh window ranks on cached hero stats; an account without stats does not qualify, so the ranking only misses some matches.
- `drafts-fetch.ts` `demos`: read.json holds how far the order was worked through so drafts:read knows which caches must exist; a match without metadata items cannot give kept cards, so the next in rank takes its place without a demo query.
- `drafts-fetch.ts` `freshEnd`: the fetch's first start, kept so a restart ranks the same window.
- `drafts-fetch.ts` `SBH_FRESH_FIRST`: the fresh window is ranked while the pool is fetched; once ranked, its first n matches with a demo come before the rest of the pool.

## scripts/train/drafts-read.ts

- `drafts-read.ts` `WANT`: a cap on the matches read; unset means as far as the fetch got, and a cache without read.json reads 500.
- `drafts-read.ts` `earlierFrom`: the kept form is the count below the window followed by the ids inside it.
- `drafts-read.ts` `ReadResult`: `missing` names cache files the rebuild needed and did not find, in which case nothing is written; `passed` counts matches with no metadata items or a demo that is not ok.
- `drafts-read.ts` `readCaches`: matches are taken in the fetch's order (order.json) as far as the fetch worked through it (read.json), passing over the same matches the fetch did.

## scripts/train/drafts-sets.ts

- `drafts-sets.ts` `TICKS_ASSUMED`: ticks per second when the result has no tick-rate column.
- `drafts-sets.ts` `NO_DRAFT`: the id a pawn shows while no draft is open.
- `drafts-sets.ts` `hexU32`: the demo gives little-endian hex strings such as `4f91272900000000`; numbers pass through.
- `drafts-sets.ts` `DraftSet`: `r` is the replay round shared by all pawns; `o` the three item ids (0 is an empty slot); `s` seconds on screen. `z` means the options went to zero under the same id, the game clearing a set once a card is taken.
- `drafts-sets.ts` `choice`: 4 - rr; the zero-id rr 3 set, an unscored choice 1, is not kept as a set.
- `drafts-sets.ts` `kept`: null when no option, or two or more, were bought in the set's window.
- `drafts-sets.ts` `ROUND_GAP_S`: a gap starts a new replay round when rr goes back up or it lasts over this. On the 546 fetched replays, gaps where rr did not go up lasted 17 s at most, and a new round's rr went up after 12 s or more.
- `drafts-sets.ts` `roundsOfPawn`: a pawn's rows run tick after tick inside a round and a round opens at rr 3 and counts down; round starts within 10 s across pawns are one round. The game round comes from purchases, not from here.
- `drafts-sets.ts` `PAIR_MIN`: a pawn pairs with a player only on 3 or more distinct option ids bought.
- `drafts-sets.ts` `pairPawns`: picks the one-pawn-per-player assignment that matches the most distinct option ids to purchases. A pawn whose player differs between best assignments is left out; `fwd` and `bwd` hold the best totals before and from pawn i per player mask.

## scripts/train/drafts.ts

- `drafts.ts` `Purchase`: the metadata's [game_time_s, item_id, sold_time_s, upgrade bits]; the bits are upgrade_info >>> 16 and 3 means enhanced.
- `drafts.ts` `offsetOf`: game time is tick / rate plus the match's offset: the median, over paired sets with exactly one option bought, of that option's first purchase time minus the set's last tick / rate.
- `drafts.ts` `KEPT_AFTER_S`: a set's window runs from its first tick to this many seconds after its last.
- `drafts.ts` `creditSets`: a purchase inside two windows is credited to the later-opened set; the kept card is the one option credited, and none or two or more leave it unknown.
- `drafts.ts` `markRerolls`: a re-roll is a set with no purchase credited whose next set in the replay round has other options at the same rr.
- `drafts.ts` `PURCHASE_GAP_S`: a player's draftable purchases split into rounds at gaps over this many seconds.
- `drafts.ts` `ROUNDS_MAX`: a player with more purchase clusters than this is left out.
- `drafts.ts` `roundsOf`: a set's round is the cluster number of its kept purchase; with no kept card it takes the round of the nearest set of the same replay round that has one, else the cluster near its window's end.
- `drafts.ts` `DraftMatch`: one line of build/train/drafts.jsonl.gz; `offset` is null with no paired set of one option bought.
- `drafts.ts` `rankMatches`: most qualifying players first, the higher match id on a tie.
- `drafts.ts` `boundedOrder`: each match's qualifying count lies between its players marked by win rate (lo) and all with 10 or more earlier games (hi). Reading from the highest hi down stops once the n-th best count is over the next hi, so the rest need no badge.

## scripts/train/fetch.ts

- `fetch.ts` `get`: an id range with no Street Brawl match answers 404; 8 requests run at once (the API allows 16), each worker walking its own match id range newest first from 2026-11-26.

## scripts/train/fit-pairs.ts

- `fit-pairs.ts` `MIN_PAIR_SETS`: Fit sets a pair term must be offered in to get a weight.
- `fit-pairs.ts` `MOD_INPUTS`: a card's x is the shipped fit's inputs, then the two new inputs the mod could read, then game time and the rare flag, which the mod does not read.
- `fit-pairs.ts` `CURVE_SHARES`: the oldest shares of the Fit matches the learning curve's logits are fitted on.
- `fit-pairs.ts` `XCard`: `pairs` are named `e<enemy hero>|<card>` and `o<owned item>|<card>`.
- `fit-pairs.ts` `XSet`: `kept` is the kept card's place, -1 when it is not known.
- `fit-pairs.ts` `xCards`: starts from the mod's own reading (`pairedCardsOf` in src/draft/fitted.ts) so the candidates score what ships; `min` and `rare` come from the replay only.
- `fit-pairs.ts` `fitX`: the penalty is l2 / 2 x the sum of squared weights, the same as `fit` in fit.ts, with the pair terms added.
- `fit-pairs.ts` `chooseFit`: the penalty with the highest Y1 on the newest 20% wins, the larger on a tie; the final fit then uses every set.
- `fit-pairs.ts` `treesInput`: what scripts/train/trees.py reads: per set the hero, the kept place and per card [card, pair columns, inputs].

## scripts/train/fit.ts

- `fit.ts` `CLOSE_PROB`: the scorer is re-exported from the mod's src/draft/fitted.ts so the yardstick scores what ships.
- `fit.ts` `L2_GRID`: one L2 penalty on every weight, chosen among these by Y1 on the newest share of Fit matches.
- `fit.ts` `HOLD_SHARE`: the newest share of Fit matches the penalty is chosen on; the final fit uses every Fit match.
- `fit.ts` `MAX_ITER`: the fits on the 30,998 Fit sets converge in under 500 iterations.
- `fit.ts` `SHUFFLE_SEEDS`: a fit on shuffled kept cards is a noise scorer whose Test Y1 moves with the shuffle (32.2 to 35.8 over 8 seeds, against the Test sets' SE of 0.4). The check reads the mean of several and counts their spread.
- `fit.ts` `CONTEXT`: names in the order of a card's `x`: the rule call's rows as numbers (`Plate.nums`), tier by round, tier by re-rolls left, and owned items sharing the category.
- `fit.ts` `fitSetOf`: null when the kept card is unknown, a card is unread, or the set offered one card, since there is nothing to choose.
- `fit.ts` `Model`: `context` is empty for the per-card fit.
- `fit.ts` `LossSets`: `ow` is where the input weights start in x.
- `fit.ts` `fit`: a conditional logit where a card's utility is its strength on the hero plus its strength across heroes plus weighted context inputs; weights are rounded at the steps the mod carries, so the table scored is the table shipped.
- `fit.ts` `tiedTop`: cards equal to the highest utility at 2 decimals are tied for first.
- `fit.ts` `shuffled`: each kept card is drawn again at random among the set's cards (seeded), so a fit on these knows nothing.
- `fit.ts` `FitTable`: `tried` is Y1 on the newest 20% from a fit on the older 80%, per penalty; `perCard` is the same fit without context inputs; `shuffles` has one model per seed.
- `fit.ts` `fitTable`: refuses a set from `before` (the first Test match) on; on equal Y1 the larger penalty wins.
- `fit.ts` `topWeights`: a weight is the utility a card gains per standard deviation of the input.

## scripts/train/qual-meta.ts

- `qual-meta.ts` `MetaPick`: one output line is { m, h, w, e: enemy heroes, p: [game_time_s, item_id, 0, upgrade bits] } with no account id; the window holds 484k Street Brawl matches.
- `qual-meta.ts` `markWindow`: a hero that appears twice in one match cannot be joined to a picks line.
- `qual-meta.ts` `metaPickOf`: picks lines join on match and hero; 'mismatch' means the two win flags disagree.
- `qual-meta.ts` `need`: badges are fetched only where they decide, for an experienced player not already marked by win rate; that is the only network step, 500 accounts a call.

## scripts/train/qualifying.ts

- `qualifying.ts` `MIN_OFFERS`: offers a hero-card needs for a pick rate.
- `qualifying.ts` `MIN_PICKS`: picks a hero-item, copy, enemy or pair needs for a win rate; the 50-count rules are applied where the tables are read, so a hand count can be checked against every count.
- `qualifying.ts` `MIN_MODEL_ROWS`: qualifying Fit winners a hero needs for a build-fit model; one row is one winner's ordered picks.
- `qualifying.ts` `HeroCounts`: `cards` maps cardKey to [picks, offers]; `vs` maps enemy hero to item to wins and picks; `pairs` keys are `<a>:<b>` with a < b.
- `qualifying.ts` `enhancedBits`: upgrade bits of an owned item are 1 plain and 3 enhanced; the replays' kept copies agree on 18,123 of 19,096.
- `qualifying.ts` `buildTables`: offers come from the replays' Fit sets, a set offering each card once when its kept card is known or it was rerolled. With `meta`, picks are owned draftable items from the metadata below `meta.before`; every kept card the replays read is owned.
- `qualifying.ts` `analyticsOf`: no ability order is given, as that feeds the pill panel and not a card's score; pooled enhanced rows are empty because a pooled row mixes the card's picks on every hero.
- `qualifying.ts` `Facts`: `packed` is the smallest JSON the mod could carry the trees in, from trees.py.
- `qualifying.ts` `main`: runs the trees through uv with LightGBM, offline, and does not write the shipped data/fit-059.json; SBH_TABLE_SWAP=1 also rebuilds the withdrawn tables. The rule's rows do not depend on the re-rolls left.
- `qualifying.ts` `tableSwap`: rebuilds the withdrawn table-swap scorer's tables and build-fit model through uv with torch.

## scripts/train/sets.ts

- `sets.ts` `SetRow`: `p` is the player's index in the match's player list; `rerolls` is as the set opened; `min` is game time in minutes, which the mod does not read.
- `sets.ts` `tokensOf`: the tokens scripts/train/train.py reads: ability points as -(bar * 3 + tier), draftable items bought plain.
- `sets.ts` `rowsOf`: re-rolls left is the round's allowance less the sets marked rerolled before it in the round; owned items are draftable items bought before the set's first tick in game time and not sold by then.
- `sets.ts` `cardKey`: `<id>:1` enhanced, `<id>:0` plain.
- `sets.ts` `rng`: seeded so the SEs and the random scorer's Y2 are the same on every run.
- `sets.ts` `frozenOf`: a Test match read after the Test list was fixed is left out.

## scripts/train/train-qual.py

- `train-qual.py` `seqs`: the same one-layer GRU next-pick model as train.py (tokens, network, batches, epochs and int8 packing imported from it), trained per hero on qualifying winners' ordered picks below the first Test match, for heroes with 50 or more.
- `train-qual.py` `import`: train.py is imported after the path is set, and only loads items, heroes and abilities; its main() is not run.

## scripts/train/train.py

- `train.py` `picks.jsonl.gz`: per hero the newest 20,000 winning player-matches before the last 3 days train a one-layer GRU; the last 3 days are held out and scored top-1 and top-3.
- `train.py` `model-check.json`: one forward pass the TypeScript runtime must reproduce; data/model.json holds the int8 weights shipped in the vpk.
- `train.py` `winner-picks.json`: per hero each item's pick count among winners and among winners in the top quarter by badge, for the report.

## scripts/train/yardstick-quick.ts

- `yardstick-quick.ts` `FirstCard`: a hit reads the item ids tied for the call's first card at 2 decimals and the close call's second card.
- `yardstick-quick.ts` `firstCard`: the card to take, else the best scored card, and any card level with it; null when the call names none.

## scripts/train/yardstick-sample.ts

- `yardstick-sample.ts` `stratified`: each hero-round cell gets its share by largest remainder, then rows within a cell are drawn by seed.

## scripts/train/yardstick.ts

- `yardstick.ts` `Yardstick`: `unread` counts Test sets with a known kept card on which the mod makes no call, from an unread card or no data for the hero.
- `yardstick.ts` `scored`: Y1 is the share of sets whose kept card is among the cards tied for first; either-card also counts the close call's second card. SEs resample whole matches, so sets of one match move together.
- `yardstick.ts` `testRows`: a fixed order: the old window's sets from the first Test match on, then the fresh window's.
- `yardstick.ts` `workerCount`: the mod's call takes about 115 ms a set, so other processes share the work: SBH_WORKERS, else the cores less one, at most 3; 0 for none.
