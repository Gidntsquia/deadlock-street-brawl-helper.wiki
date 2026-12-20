# Code Notes: tests

> What the tests cannot show: where a fixture comes from, a number worked by hand, why a case exists. A test sits in the `__tests__` folder beside the code it tests, under `src/draft/core/`, `scripts/build/`, `scripts/check/`, `scripts/report/`, `scripts/train/` and `scripts/train/rounds/`.
> At most one comment of two lines stands in a file; every other reason is here. Add or change an entry in the same change as the test it is about.
> Entry form: file, symbol or the first words of the test's title, fact. Other pages: Code-Notes-src, Code-Notes-scripts, Code-Notes-scripts-train.

## Constraints

- `fixtures.ts` `madeUp`: a hero the data does not have (a real hero's kit under id 9999, Madeup) proves no rule names a hero or item; `rates(k, mean)` sets the win rate of the k-th of three tier-4 items over 3000 matches.
- `fixtures.ts` `LOGGED`: logs/ is not committed, so sets of logs/console-2026-12-08-2328.log are kept in the fixtures as the mod read them. Every test runs the shipped call; no test replays an earlier build's rules.

## scripts/build/__tests__/fake-panorama.ts

- `fake-panorama.ts` `FakePanel`: a panel tree that counts `GetParent` and `FindChildTraverse` calls, per id too. `fakeGame` gives a script a `$` whose `Schedule` queue runs on a fake clock and replaces `Date.now` inside the script; `msPerRead` moves the clock 1 ms at each read so work takes time and a call splits into slices.

## scripts/build/__tests__/small-scripts.test.ts

- `small-scripts.test.ts` `an unchanged tick`: over 10 unchanged ticks the names script of 0.5.20 made 50 `GetParent` and 10 `FindChildTraverse` calls and the imbue script 50 and 30, counted in the same fake; now they make none. Both logged the same lines as now.
- `fake-panorama.ts` `testScript`: the bundled draft script on committed data, built once a test file into its own slim file, so the tests need no game install and no file of another test is written over.

## scripts/build/__tests__/compile.test.ts

- `compile.test.ts`: the minified stylesheet keeps its `@keyframes` blocks whole; every release up to 0.5.23 shipped without them.

## scripts/build/__tests__/draft-screen.test.ts

- `draft-screen.test.ts`: each test plays one case the screen once got wrong: pills built after the first draft, a top bar and item grid the game rebuilds, a re-roll on the first set of a match, and a hover on the second bonus picture. `takeAway` makes a panel invalid with all its children, as the game does when it rebuilds a part of the HUD. Later cases: a draft that closes during a bonus ask, an open hover box on a redrawn call, and pills whose style the game refuses, which get the mod's own panels.

## scripts/build/__tests__/draft-events.test.ts

- `draft-events.test.ts` `draftHud`: the smallest HUD the draft script advises on: a top bar with the round label and both teams, and a draft panel with the mod's own panels and the first set of `LOGGED`. The real bundle runs in it, so the events, the slices and the kept panels are tested as shipped.
- `draft-events.test.ts` `only the pip timer runs`: the fake HUD has no ability pills, so the pip job never clears and the 0.25 s timer is the one schedule left after the panel hides: 80 in 20 s.

## scripts/report/__tests__/high-elo.test.ts

- `high-elo.test.ts` `2.304`: the last two cards tie for first at 2 decimals, so the take of Spirit Burn counts as well as the second slot.

## scripts/train/__tests__/abilities.test.ts

- `abilities.test.ts` `two orders with the same count`: order B buys slot 3 in round 1 where A buys slot 4, so B leads on lower slots; the match count is compared before wins or slots.
- `abilities.test.ts` `rounds as played`: with six points spent round 1 is not closed until a round-2 point is bought.

## scripts/train/__tests__/drafts-fetch.test.ts

- `drafts-fetch.test.ts` `stub`: stands in for the API with no network: a POST answers with the next job id and a poll answers `done` or `failed`; every call is recorded.
- `drafts-fetch.test.ts` `a job sent before a stop`: the first run writes the job to pending.json before polling it; on the restart pending.json names the match, so the job is polled and nothing is sent.
- `drafts-fetch.test.ts` `a pending job of another match`: the earlier query is dated an hour back so the 18.5 s gap between queries, tested in drafts.test.ts, does not slow this test.

## scripts/train/__tests__/drafts.test.ts

- `drafts.test.ts` `HAND`: the saved match read by hand from the plan's rules by a separate Python reading of the fixture, not by this code: per hero the pawn and each set as [set id, choice, kept card, round].
- `drafts.test.ts` `HAND_REROLLED`: the hand reading's sets with no option bought in their window and a set of other options next at the same rr.
- `drafts.test.ts` `29.4765625`: the offset by hand: the median over paired sets with exactly one option bought of purchase time minus last tick / 64.
- `drafts.test.ts` `a twice-offered card`: hero 4's card 395944548 was offered in set 51 (round 2) and set 72 (round 3) and bought at 449 s, inside set 72's window. Hero 85's card 3261353684 was offered twice in round 2 and bought at 680 s in round 4, so neither set keeps it.
- `drafts.test.ts` `a pawn whose draft drops out`: modelled on match 149516107, pawn 77: round 1 seen from 0 s, gone from 44.9 to 60.0 s with rr 2 before and after, then round 2 at 166.6 s. A new round 12 s later with rr up is round 3.
- `drafts.test.ts` `a purchase in two windows`: at offset 0 set 1 runs from 10 s to 25 s and set 2 from 12 s to 27 s; card 7 is in both and bought at 20 s.
- `drafts.test.ts` `a made-up re-roll: no purchase credited`: the same options again at the same rr is no re-roll.
- `drafts.test.ts` `pawns pair by the assignment`: pawn 1 matches player 0 on 4 ids, pawn 2 matches player 1 on 2 ids (under 3), and pawn 3 holds the same ids as players 2 and 3.
- `drafts.test.ts` `rounds: draftable purchases split`: hero 72 gets two more lone purchases of a draftable card far from the others, which makes 6 clusters.

## scripts/train/__tests__/fit-pairs.test.ts

- `fit-pairs.test.ts` `made`: hero 1 sees cards 10 and 20; against enemy 7 he keeps 20, otherwise 10.

## scripts/train/__tests__/fetch-errors.test.ts

- `fetch-errors.test.ts`: the faults that once lost data: a job polled 400 times and stored as failed, an API error stored as a match with no items, and a query sent again without end. The waits run on a fake `setTimeout`.

## scripts/train/__tests__/duel-values.test.ts

- `duel-values.test.ts`: an item whose Enhanced copy raises a conditional property must count neither value; data/duel-values.json is not read here.

## scripts/train/__tests__/made-drafts.ts

- `made-drafts.ts` `FIX`: the saved match 149525546 without account ids; `madeSet` and `match` make one set and one match with only the fields a test names.

## scripts/train/__tests__/fit.test.ts

- `fit.test.ts` `made-up sets where one card is always kept`: hero 1 always keeps card 20 and hero 2 keeps 30 over 40; hero 3 has no set, so only the card's strength across heroes puts 20 first for him.
- `fit.test.ts` `a context input that decides the kept card`: every set offers the same three cards and the kept one has the highest first input, so without the input Y1 is about 1 in 3; an input that never varies gets no weight.

## scripts/train/__tests__/lbfgs.test.ts

- `lbfgs.test.ts` `a logistic fit on one yes/no feature`: 300 rows without the feature winning 150, and 200 rows with it winning 140.

## scripts/train/__tests__/qualifying.test.ts

- `qualifying.test.ts` `the tie margin`: a bin outside 2 SE does not stop a wider bin inside it from being chosen.

## scripts/train/__tests__/sets.test.ts

- `sets.test.ts` `2463960640`: round 2 choice 2 opened after the choice-1 card was bought at 293 s; its own kept card was bought at 297 s, 0.4 s after choice 3 opened (296.6 s), so it is owned only from round 3 on.

## scripts/train/__tests__/yardstick.test.ts

- `yardstick.test.ts` `a made-up tie for first`: 2.304 and 2.3 are both 2.30, so they tie; 0.01 behind is no tie and counts only through the close call. An unread card has no score and never ties.

## scripts/train/rounds/__tests__/rounds.test.ts

- `rounds.test.ts` `player`: buys at 10 s, 100 s and 200 s are three round windows; the third buy is the first item again with the Enhanced bits, so the item is Enhanced from round 1 in the built match (the flag is per item, not per buy).
- `rounds.test.ts` `the gradient of the round loss is its slope`: central differences on made matches, with and without rank terms, at the largest gradient entries and at the duel and score-lead weights.
- `rounds.test.ts` `an ability order is ranked`: the player wins 6 of 7 rounds on one order and 1 of 7 on the other; the floor is lowered to 2 matches so the made data reaches it.

## src/draft/core/__tests__/call.test.ts

- `call.test.ts` `a win table that favours a card the old fit did not`: the set is scored by the older pick model's table (data/fit-table.json) to find its first card, then a made win table gives another card the highest value and `callFor` must return that card.
- `call.test.ts` `the deal estimate of a set is computed once`: another set is called first so the count starts from a miss; the redraw adds a bonus name to one card, which must not compute again, and its call is then compared with one computed afresh after the cache was replaced.

## src/draft/core/__tests__/card-deal.test.ts

- `card-deal.test.ts` `RULES`: a made-up deck: tier 4 items 1 to 8 and tier 5 items 11 to 16, item 16 of weight 0, item 15 countered by enemy hero 900.
- `card-deal.test.ts` `a tier 4 slot draws a Good item`: Good holds item 1 alone, so it comes up by the bucket share. In tier 5, item 15 has 2 / 4.4 with the enemy's counter and 1 / 3.4 without.

## src/draft/core/__tests__/fit-table.test.ts

- `fit-table.test.ts` `the packed table is the rounded one`: card numbers 0 (7 plain), 2 (30 plain) and 3 (30 enhanced) are each stored as the step from the one before.

## src/draft/core/__tests__/fixtures.ts

- `fixtures.ts` `draftOf`: the three cards as a round-5 draft on the made-up hero with nothing owned.
- `fixtures.ts` `shippedWin`: the committed win table as the mod unpacks it; `table` is the older pick model's.

## src/draft/core/__tests__/imbue.test.ts

- `imbue.test.ts` `win rate decides among bars with 200 matches`: a bar under 200 matches is not called however often it wins; an item that cannot go on ability 4 leaves bar 4 out.

## src/draft/core/__tests__/pip-plan.test.ts

- `pip-plan.test.ts` `ORDER`: the hero order is 1:1 and 2:1 in round 1, 3:1 and 1:2 in round 2, the rest later.
- `pip-plan.test.ts` `AP`: points handed out per round in these cases: 2 in round 1, 3 more in round 2.
- `pip-plan.test.ts` `the marks are everything the points of the round buy`: by round 2 the game shows only tier 1 pills as affordable, yet 1:2 is marked because it opens once 1:1 is bought; it was once left out until then.
- `pip-plan.test.ts` `an order of 12 pills`: the game hands out 6, 6, 5, 5, 10 points; the first pill that does not fit ends the walk even when a cheaper one later would.

## src/draft/core/__tests__/plate-text.test.ts

- `plate-text.test.ts` `centsOf`: reads `Label +1.23`, `Label −0.40` or `Label 0.00` as hundredths; the minus is U+2212.
- `plate-text.test.ts` `no text a user reads`: the plate's rows and notes are texts for users, so they are run through the build's check for refused characters.

## src/draft/core/__tests__/rule.test.ts

- `rule.test.ts` `LEECH`: the Leech draft of the 16:06 ET match of 2026-12-07 (hero 66); Leech uses up the owned Spirit Lifesteal.
- `rule.test.ts` `the tooltip over a bonus picture`: a name of another tier than the item used up is not this card's bonus, and the average stands.
- `rule.test.ts` `on a made-up hero`: three items 6 points over, at and 6 points under the mean give one clear take; two alike at 3 points over give a close call.

## src/draft/core/__tests__/scoring.test.ts

- `scoring.test.ts` `popularity that neither wins nor the kit back`: read on every item of a real hero (13): the amount is never negative and is taken off whole.
- `scoring.test.ts` `a win rate is pulled toward its prior`: the same 20 points over the mean on 50 matches moves the rate under 3 points and on 50,000 over 15. An Enhanced row has a prior of fewer matches.

## Call, close mark and repair tests

- `call.test.ts`: the re-roll test replaces the keep values with a very high and a very low table to see the call flip on the same set, then checks the shipped values against the logged gap: the keep value is the fitted one, or the lower of it and 0 on a set with no `++` or `+++` card. The no-good-card test takes a logged set with a pick gap above 0 under a very high keep table: with a flat win table no card has a good sign and it is re-rolled at keep 0; with a win table that makes one card `++` the same set is held by the high keep value. The two-re-roll test reads `keepValue` on sets 2 and 3. The standard-error close-mark test passes no pick table, the only case that margin is used in. The band tests take the shipped pick table's order of a logged set and a made-up win table: round 1 has five rounds left, so a band of 0.37; a made table's value counts five times. The part test owns a component of an offered item and checks main less part plus bonus.
- `repair.test.ts`: a set whose option slot holds a bonus id gets the bought main item back; a set with a zero slot or tiers two apart is marked `bad`.

## src/draft/core/__tests__/bonus-value.test.ts

- The may-ask cases are the five ways an ask can go: the bonus card's own slot revealed, a tooltip already open, a tooltip name that did not change, a tooltip naming a card of the set (refunded, no try spent), and the tries used up.

## scripts/build/__tests__/bundle-data.test.ts

- Guards that the packed data holds only the fields a shipped script reads; a field read in `src/` and missing from the pack shows here before it shows as a blank in a match.

## scripts/check/__tests__/comments.test.ts

- The limit under test is 1 comment a file of at most 2 lines; consecutive `//` lines count as one comment.

## scripts/report/__tests__/marks.test.ts

- Reads the `SBH bonusowned` line into the draft that picked the unread bonus card.

## scripts/report/__tests__/
- `log-line.ts` `line`: one log line as the game writes it, for tests that make a log up.
- `choose-log.test.ts`: the watcher's file of December 31 is newer than a console.log of January 1 only by its text; log clocks carry no year.
- `restart.test.ts`: the same draft number in two game starts of one log; each pick and pill must join the draft of its own start.
- `boxes-page.test.ts`: two matches of one log on different heroes, each replayed with its own hero's order.

## src/draft/core/__tests__/slices.test.ts

- `slices.test.ts` `sliced`: the fake clock moves a fixed number of ms at each step, so a slice's length is exact. The second logged set is called between the sliced and the unsliced call of the first, so the unsliced one is computed and not read from the estimate cache.
- `draft-events.test.ts`: the first draft's `aheadMs` is above its `engineMs` because the estimate ran while the fake cards waited out the reveal; a name added to `sbh_names` afterwards must not log a second draft line.
- `slices.test.ts`: steps cost at most half of `SLICE_MS`, since a slice ends before a step that would pass the limit only when the step before it fits.

## Lag and bonus stage tests

- `slices.test.ts` `at 1 ms a step`: with the fake clock at 1 ms a step no piece of a logged set's estimate may pass 4 ms, and the test also wants more than 400 pieces as proof the estimate was cut up at all, which is why a change that pauses once every 8 deals fails it.
- `lag-lines.test.ts`: `msPerRead` makes every panel read cost fake time, so one tick is slow on purpose and the draft must write `SBH slow` with its parts, `SBH job` for the setup, warm and call jobs, `SBH perf` when the panel closes, and `SBH reroll` with `used: true` when the fake set is swapped inside one choice. The warm estimate test reads `estimates` from the job lines: 1 more than without the warm-up, and the first real call equal.
- `lag-lines.test.ts` `16`: a tick reads 8 owned slots and looks up 2 panels in each, so 16 lookups; the slots themselves are kept from the tick before. An icon that went away costs one more.
- `bonus-stages.test.ts`: the fake game answers a bonus picture's `onmouseover` only at the stage a test names (`onPanelEvent`, fake-panorama.ts). The tick is 50 ms, so the reveal is seen at about 450 ms and the plate is checked at 470 ms, not 440.
- `bonus-stages.test.ts` `never read`: only the bonus card's plate is held, and it draws when 400 ms have passed since its reveal, with `SBH platewait` ending `ran out`.
- `bonus-value.test.ts` `asked face down`, `a failed face-down or turning try`: an early stage that gets no tooltip in 200 ms is a refund and is not asked again; the shown stage still has its six tries.
- `small-scripts.test.ts` `keeps the tooltip unseen`: the tooltip stays hidden for 0.3 s after `sbh_ask` clears even when it shows a name the ask did not expect.
- `lag.test.ts`: the report's round tables, the slow-moment table and the bonus line are built from made-up log lines, one match with slow moments and one with none.

