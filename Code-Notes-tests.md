# Code Notes: tests

> What the tests in `scripts/__tests__/` and `src/draft/__tests__/` cannot show: where a fixture comes from, a number worked by hand, why a case exists.
> The code carries no comments. Add or change an entry here in the same change as the test it is about.
> Entry form: file, symbol or the first words of the test's title, fact. Other pages: Code-Notes-src, Code-Notes-scripts, Code-Notes-scripts-train.

## Constraints

- `rule-call.test.ts` `SOLOMON_DRAFT`: logs/ is not committed, so drafts of logs/console-2026-12-08-2328.log are kept in the tests as the mod read them; where the log exists the tests also read it and expect the same reads.
- `core.test.ts` `callForAs`: tests of how earlier builds called or displayed a draft replay it through scripts/old-rules.ts with that build's rules number; the mod itself ships only the current rules.
- `madeup.ts` `madeUp`: a hero the data does not have (a real hero's kit under id 9999, Madeup) proves no rule names a hero or item; `rates(k, mean)` sets the win rate of the k-th of three tier-4 items over 3000 matches.

## scripts/__tests__/abilities.test.ts

- `abilities.test.ts` `two orders with the same count`: order B buys slot 3 in round 1 where A buys slot 4, so B leads on lower slots; the match count is compared before wins or slots.
- `abilities.test.ts` `rounds as played`: with six points spent round 1 is not closed until a round-2 point is bought.
- `abilities.test.ts` `the file the mod carries`: Bishop, Knight, Rook and Queen are the plan's names for Solomon's four slots.

## scripts/__tests__/drafts-fetch.test.ts

- `drafts-fetch.test.ts` `stub`: stands in for the API with no network: a POST answers with the next job id and a poll answers `done` or `failed`; every call is recorded.
- `drafts-fetch.test.ts` `a job sent before a stop`: the first run writes the job to pending.json before polling it; on the restart pending.json names the match, so the job is polled and nothing is sent.
- `drafts-fetch.test.ts` `a pending job of another match`: the earlier query is dated an hour back so the 18.5 s gap between queries, tested in drafts.test.ts, does not slow this test.

## scripts/__tests__/drafts.test.ts

- `drafts.test.ts` `HAND`: the saved match read by hand from the plan's rules by a separate Python reading of the fixture, not by this code: per hero the pawn and each set as [set id, choice, kept card, round].
- `drafts.test.ts` `HAND_REROLLED`: the hand reading's sets with no option bought in their window and a set of other options next at the same rr.
- `drafts.test.ts` `29.4765625`: the offset by hand: the median over paired sets with exactly one option bought of purchase time minus last tick / 64.
- `drafts.test.ts` `a twice-offered card`: hero 4's card 395944548 was offered in set 51 (round 2) and set 72 (round 3) and bought at 449 s, inside set 72's window. Hero 85's card 3261353684 was offered twice in round 2 and bought at 680 s in round 4, so neither set keeps it.
- `drafts.test.ts` `a pawn whose draft drops out`: modelled on match 149516107, pawn 77: round 1 seen from 0 s, gone from 44.9 to 60.0 s with rr 2 before and after, then round 2 at 166.6 s. A new round 12 s later with rr up is round 3.
- `drafts.test.ts` `a purchase in two windows`: at offset 0 set 1 runs from 10 s to 25 s and set 2 from 12 s to 27 s; card 7 is in both and bought at 20 s.
- `drafts.test.ts` `a made-up re-roll: no purchase credited`: the same options again at the same rr is no re-roll.
- `drafts.test.ts` `pawns pair by the assignment`: pawn 1 matches player 0 on 4 ids, pawn 2 matches player 1 on 2 ids (under 3), and pawn 3 holds the same ids as players 2 and 3.
- `drafts.test.ts` `rounds: draftable purchases split`: hero 72 gets two more lone purchases of a draftable card far from the others, which makes 6 clusters.

## scripts/__tests__/fit-pairs.test.ts

- `fit-pairs.test.ts` `made`: hero 1 sees cards 10 and 20; against enemy 7 he keeps 20, otherwise 10.

## scripts/__tests__/fit.test.ts

- `fit.test.ts` `made-up sets where one card is always kept`: hero 1 always keeps card 20 and hero 2 keeps 30 over 40; hero 3 has no set, so only the card's strength across heroes puts 20 first for him.
- `fit.test.ts` `a context input that decides the kept card`: every set offers the same three cards and the kept one has the highest first input, so without the input Y1 is about 1 in 3; an input that never varies gets no weight.
- `fit.test.ts` `signal`: of cards 1 to 200 the lowest id offered is kept 4 times in 5. With few cards one noise ranking would lean the same way on every Test set; with 200 it averages out, as on the real hero-cards.
- `fit.test.ts` `y1Frac`: Y1 in percent with a tie for first counted as 1 / k, and its SE.
- `fit.test.ts` `the penalty is chosen on the newest 20%`: the log has a line per penalty tried, then one per final fit; matches 401 to 500 are held out for the choice, one set each.
- `fit.test.ts` `owned items in the card category`: 101 and 103 are weapon items like the card; 104 is spirit and 7 is unknown.
- `fit.test.ts` `two more inputs against the best other card`: by hand, card 101 is half plus 0.1 times 1, card 202 is 0.25 plus 1.5 (enemy 7) minus 0.1, card 303 is -0.75 (owned 105) minus 0.2; enemy 9 is not in the match.

## scripts/__tests__/lbfgs.test.ts

- `lbfgs.test.ts` `a logistic fit on one yes/no feature`: 300 rows without the feature winning 150, and 200 rows with it winning 140.

## scripts/__tests__/qualifying.test.ts

- `qualifying.test.ts` `the tables by hand`: Fit match 1 has hero 1 (won) keeping 10 then enhanced 20 with one re-roll; match 2 has hero 1 (lost) keeping 30; match 3 is Test. Enemy rows count whether or not the enemy qualifies.
- `qualifying.test.ts` `with the metadata`: match 5 is the first Test match and is not counted; the kept copy is enhanced when any owned copy has upgrade bits 3; a hero seen only in the replay has offers and no pick counts.
- `qualifying.test.ts` `the metadata: who qualifies`: account 2 has 11 earlier games on hero 12: 9 before the window plus 90 and 95 inside it, while 120 comes after the match. Accounts 5 and 6 are both on hero 15 and cannot be joined.
- `qualifying.test.ts` `FIT_STEP`: the fitted scorer's fit takes the rule score's rows as inputs, so that step alone may load the data of players at large; the test splits the file's text at that line.

## scripts/__tests__/report-drafts.test.ts

- `report-drafts.test.ts` `2.304`: the last two cards tie for first at 2 decimals, so the take of Spirit Burn counts as well as the second slot.

## scripts/__tests__/sets.test.ts

- `sets.test.ts` `2463960640`: round 2 choice 2 opened after the choice-1 card was bought at 293 s; its own kept card was bought at 297 s, 0.4 s after choice 3 opened (296.6 s), so it is owned only from round 3 on.
- `sets.test.ts` `draftMatch`: a made-up match with one qualifying player per hero, each with one set of three plain cards and a kept card.

## scripts/__tests__/yardstick.test.ts

- `yardstick.test.ts` `a made-up tie for first`: 2.304 and 2.3 are both 2.30, so they tie; 0.01 behind is no tie and counts only through the close call. An unread card has no score and never ties.

## src/draft/__tests__/core.test.ts

- `core.test.ts` `rng`: a small fixed random source, so a failure names the same draft every run.
- `core.test.ts` `LEECH`: the two bonus drafts of the 16:06 ET match of 2026-12-07 (hero 66), as the mod logged them.
- `core.test.ts` `an owned slot is named by class`: a card picked this match names a look-alike slot ahead of a tooltip name; two slots of a class need two seen names, and with one seen name neither is named.
- `core.test.ts` `a card with a bonus item`: a bonus picture with no name scores as the average of the items it can be.
- `core.test.ts` `the imbue suggestion needs 200 matches`: ability 1 wins every match but has 199, so ability 4 (60% of 300) is the call; when the item cannot go on ability 4, ability 2 (50% of 200) beats ability 3 (48%).

## src/draft/__tests__/fitted-table.test.ts

- `fitted-table.test.ts` `plainCall`: the call as the fitted table first showed it, before signs and model rows; signs-and-rows.test.ts covers those.
- `fitted-table.test.ts` `the packed table is the rounded one`: card numbers 0 (7 plain), 2 (30 plain) and 3 (30 enhanced) are each stored as the step from the one before.
- `fitted-table.test.ts` `badUiStrings`: the plate's rows and notes are texts for users, so they are run through the build's check for refused characters.

## src/draft/__tests__/hero-letters.test.ts

- `hero-letters.test.ts` `the letter of a rank`: with 35 items the cuts are round(3.5) = 4, round(10.5) = 11, round(24.5) = 25 and round(31.5) = 32; with 172 items they are 17, 52, 120 and 155.
- `hero-letters.test.ts` `a hero's letters from the mod's table`: H is the model score of the plain card alone in a draft, less every term that is not the hero's and item's; checked on 25 items through the rule score's call, which builds the inputs the table reads.
- `hero-letters.test.ts` `the tier row, then draft rows only`: some cards get a tier number of exactly 0 to show the tier row stays.
- `hero-letters.test.ts` `each input lands in the row the rows name`: the plain item's intercepts belong to the tier row and the enhanced copy's above them to the Enhanced row; the rounding gap goes onto the largest draft row, never the tier row.
- `hero-letters.test.ts` `draftLog`: in the log `grades` stays the all-hero letters (main.ts writes `general`), with the hero's letters and tier numbers beside it.
- `hero-letters.test.ts` `the letter of an enhanced card`: an item the table does not hold shows `-` and is not ranked; an unmatched card shows `?`; a hero with no row gets letters from the item's own terms, a missing hero entry counting 0.

## src/draft/__tests__/hover-boxes.test.ts

- `hover-boxes.test.ts` `centsOf`: reads `Label +1.23`, `Label −0.40` or `Label 0.00` as hundredths; the minus is U+2212.
- `hover-boxes.test.ts` `the re-roll box: six lines in order`: the call carries the numbers at 2 decimals with the gain worked out before the rounding, so a cent of slack is allowed.
- `hover-boxes.test.ts` `the mod's table: the unchanged call`: against the earlier letter-and-draft rows, Context is the three draft rows, Extra the Enhanced row and Base the rest, within a cent of rounding a row.
- `hover-boxes.test.ts` `SOLOMON`: Solomon's leading order; the slots are Bishop 1, Knight 2, Rook 3, Queen 4.
- `hover-boxes.test.ts` `an order as five sets`: 1.3 takes the sum to 11, inside round 2's 12; 2.2 takes it to 13 and is round 3; 4.2 lands on 17 exactly and is still round 3.
- `hover-boxes.test.ts` `the walk: rounds in turn`: off the order with 2 points on hand the walk marks 1.2 and stops at 4.2. The first pill that does not fit ends the walk even when a cheaper one later would; points saved from round 1 carry into round 2.

## src/draft/__tests__/madeup.ts

- `madeup.ts` `draftOf`: the three cards as a round-5 draft on the made-up hero with nothing owned.

## src/draft/__tests__/pair-terms.test.ts

- `pair-terms.test.ts` `pairedCall`: the call as the pair-term table first showed it.
- `pair-terms.test.ts` `carried`: the table as the mod carries it: packed, sent through JSON, then read back.
- `pair-terms.test.ts` `the pair-term table on a made-up hero`: the last input is the rule score above the best other card, so a weight on it alone brings the rule score's order back.

## src/draft/__tests__/reads-and-pills.test.ts

- `reads-and-pills.test.ts` `LEECH`: the Leech draft of the 16:06 ET match of 2026-12-07 (hero 66); Leech uses up the owned Spirit Lifesteal.
- `reads-and-pills.test.ts` `ORDER`: the hero order is 1:1 and 2:1 in round 1, 3:1 and 1:2 in round 2, the rest later.
- `reads-and-pills.test.ts` `AP`: points handed out per round in these cases: 2 in round 1, 3 more in round 2.
- `reads-and-pills.test.ts` `the marks are everything the points of the round buy`: by round 2 the game shows only tier 1 pills as affordable, yet 1:2 is marked because it opens once 1:1 is bought; it was once left out until then.
- `reads-and-pills.test.ts` `round 2 of the 12/08 22:52 match`: 1:1, 1:2, 2:1 and 2:2 were bought in round 1 (6 points). The game hands out 6, 6, 5, 5, 10; the hero's order bought only 5 points' worth in round 2.
- `reads-and-pills.test.ts` `the tooltip over a bonus picture`: a name of another tier than the item used up is not this card's bonus, and the average stands.
- `reads-and-pills.test.ts` `randomModel`: random weights at the size train.py makes, over every draftable item and the 12 points.
- `reads-and-pills.test.ts` `popularity that neither wins nor the kit back`: checked at weight 0.2, a tenth at the old weight of a half.
- `reads-and-pills.test.ts` `an enhanced card that wins more on the hero`: the raw rates were once read and wanted 200 matches of each; later rules weigh the win row on both sides of the average, so plain cards move too, but a plain card is never lifted.

## src/draft/__tests__/reroll-box.test.ts

- `reroll-box.test.ts` `suggested`: the suggested card is the highest model score, the first slot on a tie.
- `reroll-box.test.ts` `the mod's table: the unchanged call and plates`: best plus gain equals after as the box shows them, and a loss keeps its sign; the draw is seeded, so the same draft gives the same numbers.
- `reroll-box.test.ts` `the expected best is the mean`: plate scores are at 2 decimals while the box's mean is of the unrounded scores, hence the 0.011 allowance.
- `reroll-box.test.ts` `the heading names the model score`: with no table there are no model numbers, so the box shows the rule's own gain with the hold and the chance.

## src/draft/__tests__/reroll.test.ts

- `reroll.test.ts` `DRAFT_15`: draft 15 of logs/console-2026-12-08-2328.log as the mod read it: Solomon, round 5, choice 1, one re-roll left.
- `reroll.test.ts` `RULES`: a made-up deck: tier 4 items 1 to 8 and tier 5 items 11 to 16, item 16 of weight 0, item 15 countered by enemy hero 900.
- `reroll.test.ts` `a slot of tiers 1 to 4 draws its bucket`: Good holds item 1 alone, so it comes up 60% of the time. In tier 5, item 15 has 2 / 4.4 with the enemy's counter and 1 / 3.4 without; an empty bucket hands its share to the other.
- `reroll.test.ts` `the re-roll odds are every way`: the first set keeps the re-roll for two more sets, so holding it is worth something; the last set holds nothing.
- `reroll.test.ts` `the table is read from the game's files`: round 1 expects 2 rare cards over a team of 4 with 3 even sets, 2 / 3 / 12 per card, and 3 enhanced over 36 cards. Tier 5 has no threshold, so no Good items.

## src/draft/__tests__/rule-call.test.ts

- `rule-call.test.ts` `opts`: what the game hands the call: the build-fit model and the item pictures.
- `rule-call.test.ts` `draft 16 of the Solomon match`: the rule takes 0.3 points per point of win rate under the average, so Vampiric Burst stays under Witchmail; the shrunk rate sits between the raw rate and the mean.
- `rule-call.test.ts` `no hero or item is named in the rule`: 3000 matches against a prior of 500 shrink 6 points to a little over 5, at 10 score points per point of win rate.
- `rule-call.test.ts` `two cards 0.05 apart`: the first two cards sit under the hero's mean, where a point of win rate is a set number of score points, so the lower card's rate is stepped until the scores are `gap` hundredths apart.
- `rule-call.test.ts` `the draft line carries every row`: the three numbers feed one rule: a re-roll only when over half of re-rolls beat the best card and the gain beats the hold value.
- `rule-call.test.ts` `the report replays a log under both builds`: a redraw after the button was pressed shows one re-roll fewer and the set keeps the count it opened with; a set with no pick and no re-roll after it has no known outcome.

## src/draft/__tests__/scoring.test.ts

- `scoring.test.ts` `DRAFT_15`: draft 15 of logs/console-2026-12-08-2328.log (Solomon, round 5).
- `scoring.test.ts` `the current rules with the earlier setting`: reads every sixth saved choice where the logs are kept, because all of them take about a minute.
- `scoring.test.ts` `on a made-up hero`: the item 4 points under the mean has its whole gap in the below row; the one 3 points over has none there.

## src/draft/__tests__/signs-and-rows.test.ts

- `signs-and-rows.test.ts` `rng`: a seeded generator, so a failure repeats.
- `signs-and-rows.test.ts` `0x2212`: the minus sign is U+2212, not a hyphen.
- `signs-and-rows.test.ts` `model rows sum to the model score`: some inputs are given no spread because the model skips them, and the rows must too.
- `signs-and-rows.test.ts` `each input lands in the row the rows name`: the Enhanced row counts from 0 and the centring constant of its inputs is in Other, so a plain card has no Enhanced row.
- `signs-and-rows.test.ts` `the mod's table: the unchanged take`: the rule score sizes the enhanced points by hero and card (`enhancedFactor`), so the Enhanced row differs by card.
- `signs-and-rows.test.ts` `with no fitted table`: before the signs the plate carried the number as `Score:` with 2 decimals.
