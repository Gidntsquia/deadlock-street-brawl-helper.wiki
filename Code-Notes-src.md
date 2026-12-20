# Code Notes: src

> What the code under `src/` cannot show: reasons, game and API behaviour, where numbers come from, links between files.
> The code carries no comments. Add or change an entry here in the same change as the code it is about.
> Entry form: file, symbol, fact. Other pages: Code-Notes-scripts, Code-Notes-scripts-train, Code-Notes-tests.

## Constraints

- `attributes.ts` `ATTR` (src/shared): scripts of different layouts share no variables, so the draft, names and imbue scripts pass data through attributes on the topmost HUD panel, which also outlive a reload of the draft script.
- `panel_walk.ts` `tryGet`: a panel the game has removed throws on any read and the mod's scripts must keep ticking, so every panel call goes through it; a throw or an unset value becomes null.
- `bonus-tooltip.ts` `askBonus`: a script can read nothing of a card's bonus picture, but the game's item tooltip names the item, so the name comes from the tooltip, pointed at by the player or opened unseen.
- `hud.ts` `ownedSlots`: the HUD's panel ids and classes are the game's own and undocumented, so each read checks what it gets.
- `log.ts` `say`: writes `SBH <kind> <part>/<parts>: <text>` in parts of 400 characters; `npm run report` reads these lines, so everything a step learns is logged this way.
- `api.d.ts` `Panel`: holds only the parts of the Panorama script API the mod uses; reads are typed `unknown` where the game may hand back anything (a removed panel, a value never set), so callers check them.
- `plates.ts` `drawPlates`: the draft script adds no listener and no panel to a card, never listens to a purchase event and never takes focus; everything it draws sits in its own panels.

## src/draft/core/bonus-value.ts

- `bonus-value.ts` `BONUS_NAMED_MAX`: the player can see the bonus picture the script cannot, so when the bonus can be this many items or fewer the hover box lists the card's score for each.
- `bonus-value.ts` `BonusAdjust`: `rows` cents are hundredths of a point; `cands` lists each item an unnamed bonus can be with what it adds over the average the score counts.
- `bonus-value.ts` `bonusAdjust`: a card built from an owned item uses it up and the game gives one item of its tier in its place, so the card is worth the bonus score less the used-up item's. With fewer bonus pictures than owned parts, the highest tier part is the one used up; a missing engine score is a fault, not a zero.
- `bonus-value.ts` `bonusFromTip`: a tooltip name counts as the bonus only when it is a draftable item, none of the three cards, and not owned.
- `bonus-value.ts` `ASK`: `waitMs` is how long one ask waits for the tooltip, `gapMs` the pause after any ask ends, `tries` the asks per picture and also the refunded asks per picture.
- `bonus-value.ts` `bonusTarget`: `got` holds the names read so far by position; the answer is the first picture of a landed card with no name, tries left and refunds left. Only the bonus card's own reveal counts, so a late third card does not hold the ask back.
- `bonus-value.ts` `bonusAsk`: the whole rule of an ask as one move per tick. An open tooltip of the player never blocks a start: `tipBefore` is the tooltip name at the tick the mouseover is sent, and a name counts only when it differs from it and passes `bonusFromTip`. A tooltip that changes to a card of the set means the player's cursor took the tooltip back, so the ask ends at once and is refunded. A refund spends no try, but refunds are capped like tries, because the names script hides the tooltip while an ask runs and an uncapped retry would blank the tooltip of a card the player keeps pointing at.

## src/draft/core/call.ts

- `call.ts` `REROLL_DEALS`: the number of dealt re-rolls behind the re-roll numbers.
- `call.ts` `callFor`: the rule call supplies the plates (names, reads, notes). The take and the close mark come from the win values (`cardValue`) and the pick model's utilities of the held cards (`Held.utility`, data/fit-table.json); the re-roll call comes from the pick model. `Held.near` is the round's set-1 keep value, read with `keepValue` at choice 1 and no re-roll count. With no win table, or fewer than two read cards (`PAIR`), the rule call stands and no plate has model rows (`box` null).
- `call.ts` `readCall`: with one card unread, or one the win table lacks, the take is the better of the two read cards by win value; that plate keeps its rule plate (`?`, no box) and no re-roll is called, since the pick gap needs the whole set. The judged loop asked for this: a set with a strong card on offer got no call at all because one slot could not be read.
- `call.ts` `winCall`, `GOOD_SIGNS` (win-table.ts): a set whose best card has the sign `++` or `+++` is never re-rolled, whatever the pick gap. The judged loop asked for this: on set 3 the keep value is 0, so any positive pick gap re-rolled away a card the plate itself marked good. The re-roll box still prints the pick gain and the keep value. A set in which no card has one of those signs is re-rolled on any pick gap above 0: its keep value is the lower of the fitted one and 0, and `keep` in the call and the box is that value, so the box's last line agrees with the call. The user named a round-1 set of three `+` cards a re-roll that the fitted keep value held; a judged loop on his named calls kept this rule (the two other tries: the same plus an expected best win value above the best now, which tied, and that without the pick gap, which missed two named calls). No number was added.
- `call.ts` `orderOf`: the band rule. A card is behind when its win value is under the best win value less BAND_PER_ROUND times the rounds left (6 less the round). The take is the card with the highest pick utility among those not behind, the higher win value on equal utilities. The win model cannot tell cards inside the band apart (its misfit a round on Tune is 0.037 logit, and the band is twice that), so there the kept card of strong players decides; outside it the win value does. The second card is the next pick utility inside the band and is close when it is within `Held.near` of the take's: a gap that small is one a strong player would not spend a re-roll on. With no pick utilities (no pick table, or a card unread) the take is the highest win value and `closeTo` marks the runner-up.
- `call.ts` `winCall`: the re-roll block (`GOOD_SIGNS`) reads the sign of the best win value, not of the take. A re-roll call names no close card. `onHero` is the plain card's win value on the hero, logged as before. A plate's `bonus` is the part and bonus net of a card that uses up an owned part, null otherwise. The box of a card behind the band ends with `Behind on win value`; the `Pick value` row is the card's pick utility less the highest of the set, so the card strong players keep most reads 0.00. Plate signs stay the win value's.
- `call.ts` `closeTo`: used only when the set has no pick utilities (a card unread, or no pick table). The runner-up is close when it is within the pair's own standard error, the root of the two cards' squared bootstrap spreads (data/win-se.json), which treats the two as independent. Without that table the win table's `tie` is the margin.
- `call.ts` `pickGap`: the pick model's utility of the best card of each dealt set, averaged over the dealt sets, less the utility of the best card held. It is the gain a strong player would see in a re-roll, in the pick model's units.
- `call.ts` `keepValue`: the call is re-roll when `pickGap` is above the keep value of the round and set. The keep values are fitted (`keepValues`, scripts/train/fit-tables.ts) as the value of the choices still to come: 0 on the last set, since nothing follows it; on set 2 the mean gain of a re-roll on set 3; on set 1 the mean of the better of a re-roll on set 2 and that set's own keep value. With two re-rolls left sets 2 and 3 use 0, because a re-roll spent there still leaves one for each later set. No pick table or no keep values: never re-roll.
- `call.ts` `dealtSets`: deals the set again REROLL_DEALS times on the game's draw. The seed is `Extras.seed` plus the round times SEED_PER_ROUND plus the choice times SEED_PER_CHOICE plus the held ids, so one set gives the same numbers on every run and two sets of a match do not share deals.
- `call.ts` `estimateOf`: the dealt sets, their best win values and their mean best pick utility are kept for the last set only. The key is the reads without the bonus reads (card names and Enhanced, round, set, re-rolls, owned, enemies), the seed, and the identity of the input, grades and tables, so a redraw of the same set (a bonus name read, a hover) computes nothing again and a new set replaces the entry. `estimates.made` counts the computations for the test.
- `call.ts` `pickGap`: the pick gain of one set without the cache, for the report's replay under several seeds.
- `call.ts` `keepValue`: 2 is the last set with a fitted keep value and 3 the last set of a round; `unpackFit` refuses a keep table without both columns, so no fallback is read here.
- `call.ts` `Odds`: the win-value numbers of the re-roll box (best now, expected best, chance of a better card). They are shown, not decided on.
- `call.ts` `shown`: values leave the call at 3 decimals of a logit, the table's own step, so a logged value is the value the call compared.
- `call.ts` `callSteps`: the call as a generator that yields once per dealt set, so the game can stop it between sets (`slices.ts`). `callFor` runs the same generator to its end, which is why the sliced and the unsliced call cannot differ. `estimateOf` writes its cache entry only when the last step ends, so a call stopped halfway leaves the entry of the set before.
- `call.ts` `dealtWinTops`: a card's win value is worked out once per item and Enhanced flag inside one estimate, since the 600 dealt sets repeat the same cards.

## src/draft/core/card-deal.ts

- `card-deal.ts` `DrawRound`: one round of data/draw-rules.json, which `npm run extract` reads from the game's generic_data.vdata_c and heroes.vdata_c. `sets` gives the tier of a normal card, of a rare card, and the set's weight in the round's rare cards (null: even); `rareCount` weighs how many rare or enhanced cards a team gets.
- `card-deal.ts` `rarePerCard`: the chance one card of each set is rare, and that one card is enhanced; the team's counts spread over its cards.
- `card-deal.ts` `DrawRules`: `players` is players a side; `buckets` by tier holds the Good and Normal shares and the pick rate in percent an item needs to be Good (null: no split). `weights` lists only weights that are not 1; `counters` is enemy hero to item to weight multiplier.
- `card-deal.ts` `good`: hero id to the items above their tier's threshold in some phase of the hero's popular items.
- `card-deal.ts` `itemWeight`: an item's weight is 1 unless the table says otherwise, times the counter weight of each enemy hero that has one for it; owned items and weight 0 items are never dealt.
- `card-deal.ts` `poolOf`: in tiers 1 to 4 a card comes from the Good bucket (items the hero picks more often than the tier's threshold) or the Normal bucket by the tier's shares; tier 5 has no split.
- `card-deal.ts` `ratesWithout`: `first` and `second` are indexes into the pool of the cards already dealt from it in this set, -1 for none; a bucket with nothing left hands its share to the other.
- `card-deal.ts` `seeded`: the same seed gives the same numbers in [0, 1), which keeps the re-roll numbers the same on every run.
- `card-deal.ts` `redrawSteps`: a re-roll deals 3 new cards with each slot's rarity (its tier) and enhanced state kept, leaving out the 3 cards it replaces and the owned items; a deal with an empty slot is left out.
- `card-deal.ts` `redrawSteps`: yields after each dealt set; the deals and their order are those of the loop it replaced, so the seed gives the same sets.
- `card-deal.ts` `redrawSteps`: each card's pool is found once before the 600 deals and the places taken in a set sit in one array used again for every deal; two cards share a pool when they share a tier.
- `card-deal.ts` `dealtKey`: one number per item and Enhanced flag, used as the key of everything kept per dealt card inside an estimate; a text key was built about 3,600 times an estimate.

## src/draft/core/card-value.ts

- `card-value.ts` `cardValue`: a card whose item is built from an owned part gives that part up and comes with a bonus item of the part's tier, so its win value is the main item's less the part's plus the bonus's. The part's value is scored as owned (Enhanced when the owned one is).
- `card-value.ts` `usedPart`: the highest-tier owned item among the card item's components. One part is handled; an item with two owned parts counts the higher one only.
- `card-value.ts` `bonusPart`: the bonus named on the card when the mod read it and the table knows it; otherwise the average win value of the free draftable items of the part's tier (active ones only when the card marks the bonus as active), since the game deals one of those. An empty bonus read means the card shows no bonus and none is added.
- `card-value.ts` `se`: the root of the main card's and the part's squared spreads; the bonus adds none.

## src/draft/core/fit-table.ts

- `fit-table.ts` `Fitted`: fitted by scripts/train/fit.ts on high-elo replay drafts to predict the kept card. Utility is `heroCard[<hero>|<key>] + card[<key>]` plus `w[j] * (x[j] - mean[j]) / sd[j]` per input; the key is `<item id>:1` enhanced, `<item id>:0` plain.
- `fit-table.ts` `pair`: terms named `e<enemy hero>|<key>` and `o<owned item id>|<key>`, added when that hero is an enemy or that item is owned; a table with it reads PAIRED_FIT_INPUTS inputs.
- `fit-table.ts` `FIT_REROLLS`: three states of re-rolls left: none, 1, 2 or more.
- `fit-table.ts` `FIT_INPUTS`: counts the context inputs: the rule rows (ROW_KEYS), tier by round, tier by re-rolls left, and owned items in the card's category.
- `fit-table.ts` `PAIRED_FIT_INPUTS`: after the FIT_INPUTS come the card's tier and rule score, each minus the best among the other offered cards (`ABOVE_THE_OTHERS`), the card's tier on set 2 and on set 3 (`CHOICES`), and the count of owned Enhanced items times the tier and times whether the card is Enhanced (`ENHANCED_OWNED`).
- `fit-table.ts` `ItemInfo`: the category is weapon, vitality or spirit.
- `fit-table.ts` `FIT_TERM_STEP`: the pick table's card, hero and pair terms are packed at 2 decimals, the rest at `FIT_STEP`. At 4 decimals the vpk was 20,004 bytes over its cap; at 2 the calls of the 30 capture drafts and the named calls are the same and the pick gain moves by at most 0.01. The keep values were computed from the 4-decimal fit.
- `fit-table.ts` `fitCardsOf`: the two extra inputs are 0 for a lone card; also null when a card is unread or unscored.
- `fit-table.ts` `PackedFit`: `card` is a flat list of card number and value; a card number is 2 x (index into ids) + 1 for enhanced, stored as its step from the one before. Values and `w` (the fitted `weights`; the packed key keeps its letter because data/fit-table.json is written with it) are ten-thousandths, `mean` and `sd` millionths.
- `fit-table.ts` `roundFit`: the fit rounds its table to the packed steps before it is scored, so the packed table is the scored one.
- `fit-table.ts` `keep`: per round, the keep value used on set 1 and on set 2 (set 3 is 0), in ten-thousandths; see `keepValue` in call.ts.
- `fit-table.ts` `enemy`: the pair terms per enemy hero id and per owned item id, each a list shaped as `card`.
- `fit-table.ts` `termsOf`, `utilityIn`: a card's utility is a sum of one term per input. Four inputs depend on the other two cards of the set (build fit share, the Enhanced beat, and the tier and score against the best other card); the rest are the same in every dealt set, so `termsOf` keeps them per card and `utilityIn` adds them in the same order as `utility`, swapping in the four set terms, which gives the same float.

## src/draft/core/hero-input.ts

- `hero-input.ts` `Packed`: rows of `{item_id, wins, matches}` as one flat list: index into `SlimData.ids`, wins, matches.
- `hero-input.ts` `pm`: two-item rows as a flat list: index a, index b, wins, matches.
- `hero-input.ts` `pills`: the round (1 to 5) that buys each pill in the app's standard order, 4 abilities in bar order by tier 1, 2, 3; null means no reliable order.
- `hero-input.ts` `cls`: `m_strCSSClass` from the local abilities.vdata; '' when the item has none, and the grid then shows `item_passive`.
- `hero-input.ts` `po`: the same in every hero file, so it is stored once.
- `hero-input.ts` `imbue`: hero id to item id to a flat list of `[bar 1-4, matches, wins, ...]`.
- `types.ts` `fitted`: null means the rule call stands.
- `hero-input.ts` `orders`: hero id to the round that buys each pill in the order of data/ability-orders.json (`npm run abilities`): the one with the best round-win rate in public matches, or the leading high-elo order for a hero with no rated one; a hero without one keeps the model's marks.
- `hero-input.ts` `inputFor`: turns one hero's packed rows back into the objects `adviseDraft` takes; null when the hero or its numbers are missing. Only the last hero's input is kept.

## src/draft/core/imbue.ts

- `imbue.ts` `ImbueStat`: `bar` is the ability's place, 1 to 4.
- `imbue.ts` `suggestImbue`: the best win rate among abilities with 200 matches or more, else the most matches; ability 4 is barred with `nonUlt`.

## src/draft/core/items.ts

- `items.ts` `itemByName`: matches the exact name a card prints, case and spacing aside; when two items share a name the first wins.
- `items.ts` `gradesOf`: the letter is the app's tier list grade of the item among its own tier.
- `items.ts` `componentsOf`: includes items reached through another item, not only direct parts.

## src/draft/core/pip-plan.ts

- `pip-plan.ts` `PipState`: buyable means the `canAffordUpgrade` class.
- `pip-plan.ts` `PILL_COST`: what the three tiers of an ability cost, in ability points.
- `pip-plan.ts` `planStart`: the points to plan with are those handed out by this round less those spent, and at least the dearest pill shown buyable.
- `pip-plan.ts` `pipPlan`: marks every pill the round's points buy. The budget is points handed out less points bought, not what the order has spent, because the order carries a point between rounds and that point would go unmarked.
- `pip-plan.ts` `AP_SUMS`: the points Street Brawl has handed out by the end of each round.
- `pip-plan.ts` `roundsOfOrder`: a pill's round is the first whose summed points cover it; null unless every one of the 12 pills is there once.
- `pip-plan.ts` `orderPlan`: walks the order by round, then cost, then slot, and stops at the first pill that does not fit.

## src/draft/core/plate-text.ts

- `plate-text.ts` `modelRows`: the box's three rows in hundredths of a logit: `Win value` is the card's score, `On this hero` the hero-item term over the rounds left, `Rounds left` the rest of the score over the same rounds (the item's round terms, the Enhanced term and, when the table has them, the term against the enemy heroes), written as the score less the hero row so the box adds up after rounding. Both rows are rounded from the value at 3 decimals (`shown`), the same value the re-roll box's `Best card now` is rounded from, so the two never differ by a hundredth. Nothing in the box is a count or rate of other players.
- `plate-text.ts` `PICK_ROW`: with a pick table the box and the `SBH draft` line's model rows end with `Pick value`: the card's pick utility less the highest of the set, so the most kept card reads 0.00 and the rest are negative. It is not part of the win value and the rows above it still sum to it.
- `plate-text.ts` `plateCells`: a plate shows its sign and, on an Enhanced card, the word; an unscored card shows `?`.
- `plate-text.ts` `ruleHover`: the hover lines of a plate the rule call made: the close-call line (`lead`) above the rule rows, other notes below. A win-value plate's `hover` is its box, made in `winCall`.
- `plate-text.ts` `amount`: the one number format of the boxes, 2 decimals; the minus is U+2212, the character the app's own boxes use; `plus` asks for a sign on a gain.
- `plate-text.ts` `draftLog`: feeds the `SBH draft` line the report reads: per card every hover row with its value, the card marked beside the take, and the two numbers of the re-roll rule.
- `plate-text.ts` `pipsLog`: feeds the `SBH pips` line: points handed out by this round, points spent, the budget the marks share, and each mark's cost.
- `plate-text.ts` `rerollLines`: `Gain` is worked out from the two numbers as shown so the box adds up; with no re-roll numbers the box has no lines. `Better card` is the share of deals that beat the best now, so it can be over half while `Gain` is below zero.

## src/draft/core/rule.ts

- `rule.ts` `unsure`: counts cards that matched no item.
- `rule.ts` `rowTexts`: a part at nothing is left out; a part with no number (NaN) prints its label alone.
- `rule.ts` `fitShares`: shares of `buildFit`; null without a model or picks.
- `rule.ts` `shrunkRate`: the plain card shrinks toward its item's prior (WIN_PRIOR_MATCHES), the enhanced-only row toward the item's own shrunk rate on the hero (ENHANCED_PRIOR_MATCHES), so 150 matches count for what 150 can say; null when the hero has no enhanced rows.
- `rule.ts` `enhancedBeats`: the tier term alone had a plain card one tier up beat every enhanced card (enhanced Radiant Regeneration on Victor wins 54.6% of 6217, plain Indomitable 53.8%). An enhanced copy that wins more scores above by the gap, 10 per win-rate point in ten.
- `rule.ts` `bestOf`: the engine's order breaks a tie in plate score.
- `rule.ts` `CLOSE_CALL_CENTS`: with no fitted table and no re-roll called, a second card within this many hundredths of the first is marked as well.
- `rule.ts` `ruleCall`: With an unread card, only a card above what the unread one could be is taken. An unread bonus counts as an average until the player hovers the picture, so the plate gets a note asking for the hover.
- `rule.ts` `withMoves`, `rankOf`: kept per ranked list in a WeakMap, because one estimate asks for the same card's rows and rank in many dealt sets; the entry goes when the list does.

## src/draft/core/scoring.ts

- `scoring.ts` `POPULARITY_WEIGHT`: the engine's 1.0 lets pick rate outweigh win rate; 0.2 agreed best with the calls made over one played match.
- `scoring.ts` `UNBACKED_SHARE`: popularity counts in full only when wins or the kit back it, so a universal pick that wins at average does not rank high.
- `scoring.ts` `popularityLack`: sqrt(popularity) times the part nothing backs; it uses the shrunk win rate so a handful of matches backs nothing.
- `scoring.ts` `WIN_PRIOR_MATCHES`: matches of prior belief behind an item's win rate on a hero, so an item rarely played there reads as it does elsewhere.
- `scoring.ts` `ENHANCED_PRIOR_MATCHES`: the same prior for an enhanced-only row, toward the item's own shrunk rate on the hero.
- `scoring.ts` `WinRow`: `below` is (rate - mean) x 10 under the mean, else 0, because the engine scales the lift by pick share, which hides an item few take because it is poor; `delta` is `below` minus the engine's win term.
- `scoring.ts` `winTable`: the mean is weighted by matches; the pooled enhanced rows are the only all-hero rows the data carries.
- `scoring.ts` `BUILD_FIT`: the three cards' build-fit shares sum to 1, times this; the model already learns what players pick, so a larger weight counts popularity twice.
- `scoring.ts` `movesOf`: what the rule takes off or adds to the engine's score of an item on the hero: the win row and the unbacked popularity, in hundredths.

## src/draft/core/sequence-model.ts

- `sequence-model.ts` `Token`: an item id (positive) or an ability point as -(ability * 3 + tier), ability 0-3, tier 1-3. The model is a one-layer GRU per hero trained by a script that is no longer in the repository; here it only runs forward.
- `sequence-model.ts` `weights`: int8 weights in base64, tensors in this order: emb (V+1 x E, row V starts a match), wih (3H x E), whh (3H x H), bih (3H), bhh (3H), wout (V x H), bout (V).
- `sequence-model.ts` `HeroModel`: `scales` holds one scale per tensor (weight = int8 * scale); `abilities` says whether the hero's training rows held ability points.
- `sequence-model.ts` `ModelFile`: a token's index in `tokens` is its output row.
- `sequence-model.ts` `int8Of`: decodes base64 by hand because Panorama's script has no atob.
- `sequence-model.ts` `stepGru`: uses PyTorch's gate order r, z, n.
- `sequence-model.ts` `nextLogits`: keeps the last answer because the re-roll box asks for the same picks once per dealt set; null with no model for the hero.
- `sequence-model.ts` `nextChances`: shares of the softmax; 0 for a token the model does not know.
- `sequence-model.ts` `Logits`: the softmax maximum and sum are stored with the cached logits, so the 600 dealt sets of one estimate do not sum the vocabulary again.

## src/draft/core/slices.ts

- `slices.ts` `SLICE_MS`: the most work one piece may do, 4 ms. A frame at 144 a second is 6.9 ms, so a 4 ms piece leaves the game room to draw; at 10 ms the user still saw lag spikes through round 1, and at 25 ms he saw 15 to 22 long pieces in a row when the cards came out. The call with a re-roll left took 785 ms in one step before it was cut up and froze the game that long. `runJob` schedules the first piece too, so the tick that starts a call stays short.
- `slices.ts` `SLOW_MS`: 8 ms, past one frame at 120 a second; a tick or a piece this long is a slow moment and gets logged with what it was doing (`SBH slow`, the `slow` list of `SBH job`).
- `slices.ts` `Job`: `longestMs`, `overLimit` (pieces strictly over `SLICE_MS`) and `slow` (pieces of `SLOW_MS` or more) are counted as the pieces run, for the `SBH job` line. A piece can pass the limit only by its last step, so these count steps that are too long, which is what the next change has to cut.
- `slices.ts`: the deal loops pause after every deal. Pausing once every 8 deals was tried in the judged loop and made the estimate about 2% faster, but `slices.test.ts` counts on a pause a deal and the guard refused it.
- `slices.ts` `slice`: runs steps until the time used plus the length of the last step would pass `SLICE_MS`, so a slice ends before the step that would cross the limit. A single step longer than the limit still runs whole. The clock is a parameter so the tests use a fake one.
- `slices.ts` `finish`: runs a job to its end in one go, for the tests, the report's replay and `pickGap`.

## src/draft/core/slot-names.ts

- `slot-names.ts` `SlotRead`: `i` is the grid slot 0 to 14; `cls` is the table class found on #modIconContainer; `type` is weapon, vitality or spirit; `tier` is 1 to 5, 0 when the label did not read.
- `slot-names.ts` `localized`: the result of `$.Localize('{s:mod_name}', icon)`, '' when empty.
- `slot-names.ts` `route`: pick is a card picked this match; class is one candidate; localize is the icon's own name; tooltip is a name seen in a tooltip, sell popup or quickbuy row.
- `slot-names.ts` `candidatesOf`: the same class (or no class), and the same type, tier and active flag where they read.
- `slot-names.ts` `nameSlots`: slots sharing a candidate list are named together since the owned ids have no order; picked cards are tried first because a pick is owned for sure, then names seen in a tooltip, sell popup or quickbuy row.

## src/draft/core/types.ts

- `types.ts` `BonusRead`: the game gives the bonus item with the pick, in place of an owned item the card is built from; `name` is '' when the item is a picture only.
- `types.ts` `rerolls`: null when the label did not read.
- `types.ts` `seq`: this match's picks in order, items and ability points; absent means no build fit.
- `types.ts` `grade`: the item's letter on the hero played (`winLetters`); `-` when the table lacks the item, `?` when the rule call stands. `ruleGrade` is the all-hero letter, logged as `grades`.
- `types.ts` `Plate`: `rows` and `notes` are what the log line carries; `lead` holds the lines that go above the rows (close call, re-roll chance); `values` the box as numbers in cents; `hover` the lines the tooltip shows. `look` is `plain` only when the rule call stands with no take.
- `types.ts` `sign`: one of the win table's five signs, or `?` when the rule call stands.
- `types.ts` `ModelRow`: `cents` are hundredths of a logit of round-win chance.
- `types.ts` `gain`: null with no re-roll left or an unread card; `best`, `expected`, `chance` and `deals` are null with no win table or no deal.
- `types.ts` `nums`: the rows unrounded, in points, as the fitted table reads them; absent on an unscored card.
- `types.ts` `ROW_KEYS`: the keys of `Plate.nums`; their order is the fitted table's input order.
- `types.ts` `setAt`: the round's set a choice is in, 0 to 2.
- `types.ts` `tie`: the slot of the second card of a tie, 0 when none or when the call is re-roll.

## src/draft/core/win-se.ts

- `win-se.ts` `PackedSe`: the bootstrap spread of a card's win value, per hero, item and starting round, one character each: character k of ALPHABET stands for `base * ratio^k`, a log scale over the range the spreads cover, so a value is within half a step of `ratio` of the fitted one. `enhanced` holds the spread of each item's Enhanced term the same way.
- `win-se.ts` `seOfRuns`: the SD over the bootstrap refits of the reach-weighted hero-item plus item-round sum, which is the part of `winScore` that differs between cards; the hero against enemy item term is left out.
- `win-se.ts` `winSe`: an Enhanced card adds the Enhanced term's spread in quadrature.

## src/draft/core/win-table.ts

- `win-table.ts` `PackedWin`: fitted by scripts/train/rounds/fit.ts on round wins of public Street Brawl matches. Every list is whole numbers of 1/`step` logit. `hero[<hero id>]` holds one value per entry of `items`: the hero-item term with the duel value times its weight already added. `itemRound` is item by round, five per item; `enhanced` one per item. The player terms, the score-lead control and the hero-by-round terms are not in it: the first two are not about a card, and the third is the same for every card of a set.
- `win-table.ts` `rank`, `heroVec`, `itemVec`: present when the fit kept the hero against enemy item terms: a vector per hero and per item, `rank` numbers each. An item's value against one enemy hero is minus the dot product of that hero's vector with the item's (the model adds hero vector times enemy item vector to the team whose hero it is, so for the item's owner it counts against). A table without them scores with no enemy term.
- `win-table.ts` `winScore` `versus`: the enemy term summed over the enemy heroes read on the draft screen and the rounds left; an enemy the table lacks adds 0. It is part of `total`.
- `win-table.ts` `tie`: the median over hero, item and round of the bootstrap SE of a card's score on Fit. The call uses it as the close margin only when data/win-se.json is missing.
- `win-table.ts` `reach`: per round, the number of Fit matches that reached it. `reachShares` divides by the count at the current round: the share of matches at this round that go on to each later one.
- `win-table.ts` `cuts`: the 10th, 30th, 70th and 90th percentile of score per round left over every hero, item and round, so the five signs split the cards as the old signs did.
- `win-table.ts` `winScore`: a card bought in round r is owned in rounds r to 5, so its score is the per-round term summed over those rounds, each weighted by `reachShares` (a match can end after 3 rounds, so a round-4 term counts by the share of matches that get there). `weight` is the sum of the shares. null when the table lacks the hero or the item.
- `win-table.ts` `winSign`: the score divided by the summed reach shares, so a round-1 card and a round-5 card are held to the same cuts. The minus is U+2212.
- `win-table.ts` `winLetters`: the item's rank among the hero's items by the plain card's score for the rounds left: S the top 10%, A the next 20%, B 40%, C 20%, D the rest; ties by id. Cached per table, hero and rounds left.

## src/draft/main.ts

- `main.ts` `TICK_S`: seconds between looks while a set is dealt on the open draft panel.
- `main.ts` `IDLE_S`: the tick while the draft panel is up but no set is dealt (buy phase).
- `main.ts` `HIDDEN_S`: the period of the pip timer, the one timer that runs while the draft panel is closed.
- `main.ts` `trackPips`: reads the 12 pills while ability points are owed, because the marks stay after the draft closes.
- `main.ts` `listen`: the tick is started by the game's draft events (`CitadelOpenItemDraft`, `CitadelItemDraftEnterState`) and not by a timer that waits for a draft, so the script does nothing between drafts. `CitadelExitItemDraft` is only logged. Each registration has its own try, because an event name the game does not know may throw: then `SBH event` logs it with `refused: true` and the script draws nothing and polls nothing, so a build whose events are refused is seen in the log and not as a silent mod. These three names are not on the build's refuse list, which holds the purchase events and `SetFocus` that crashed the game.
- `main.ts` `tick`: stops once the panel reads not visible after it was visible. An event may fire before the panel shows, so the tick waits up to `WAIT_MS` (2 s) for a visible read, looking every `WAIT_S`, then stops. One `visible(ctx)` read at load starts it when the script reloads with a draft open; `openedBy` is then `load`.
- `main.ts` `pipTimer`: the only timer that runs with the draft closed. It runs while `state.pips.job` is set (ability points owed, marks to follow) and ends when the job clears or the tick starts again. `waitTicks` in `SBH perf` counts hidden ticks with no pip job, which is the idle polling this change removes.
- `main.ts` `hiddenTick`: the first hidden tick drops a call still in slices, since its plates would have nowhere to show. It also ends an open bonus ask: `sbh_ask` left at 1 would keep every item tooltip of the game unseen.

## src/draft/panorama/bonus-tooltip.ts

- `bonus-tooltip.ts` `bonusTips`: keyed `key:slot` per card of a set; holds the bonus item names the game's tooltip showed for that card.
- `bonus-tooltip.ts` `askTries`: asks spent per bonus picture, keyed `key:slot:n`; `askRefunds` counts the refunded ones the same way. The `try` of a `bonusask` line is their sum.
- `bonus-tooltip.ts` `watchBonusTip`: a hovered card keeps its hover style while the cursor is on its bonus picture, so a tooltip naming an item that is none of the three cards and not owned names that card's bonus. Of two bonus pictures the one that carries the hover style gets the name; with neither it goes to the first picture that has none.
- `bonus-tooltip.ts` `panelEvent`: with a card's tooltips on, the game stores an `onmouseover` action on each bonus picture that opens the item tooltip; `DispatchPanelEvent` runs a stored action by name. The script runs it, reads the name, then runs `onmouseout`; cursor, picture and card are not touched.
- `bonus-tooltip.ts` `askBonus`: reads the panels into an `AskSet` and carries out the move `bonusAsk` returns. The mouseover goes out one tick after `sbh_ask` is set, because the names script keeps the tooltip unseen only while that attribute is set.
- `bonus-tooltip.ts` `bonusRead`: one entry per `hasBonusN` class on the card; an entry the tooltip has not named yet is scored as the average of the items the bonus can be.

## src/draft/panorama/bundled-data.ts

- `bundled-data.ts` `CLASS_NAMES`: every item class name an owned slot may carry, in the data's order; the data itself is packed by scripts/build/bundle-data.ts.
- `bundled-data.ts` `imbueFor`: null when the card is not an imbue item or the hero has no rows.

## src/draft/panorama/draft-log.ts

- `draft-log.ts` `logDraft`: `engineMs` is the work of the call summed over its slices plus the reads before it, `slices` the number of slices, `wallMs` the time from the start of the call to its plates, `openedBy` the event that started the tick or `load`. The log lines moved here from draft-screen.ts to keep that file under the length limit.

## src/draft/panorama/draft-screen.ts

- `draft-screen.ts` `logBonusOwned`: when a picked card had a bonus picture with no name read, the items owned at the next set that were not owned before and are not the picked item are the bonus; `SBH bonusowned` logs them under the pick's draft number. With nothing gained it waits one more draft, then logs an empty name.
- `draft-screen.ts` `revealOn`: per card, when it landed; the game keeps `reveal` on a card for about 300 ms only, and 0 means the card is away.
- `state.ts` `seen.sawAway`: a card of this set was seen away, so the set is being dealt and its plates come as its cards land.
- `state.ts` `seen.spentKey`: the set a pick or a dismiss was seen on; it is never advised again.
- `draft-screen.ts` `stale`: per card, already picked or dismissed when its names appeared.
- `draft-screen.ts` `opensMatch`: round 1 choice 1 before any re-roll. The early estimate of that set must not carry the last match's picks, because the call after it starts with none and would estimate again.
- `bonus-tooltip.ts` `REVEAL_MS`: the game's DraftOptionRevealDuration; a plate fades in this long after its card takes `reveal`, so cards finish at about 0.6, 1.0 and 1.4 s, rare and legendary later by their anticipation. `isShown` is the one test for it.
- `draft-screen.ts` `REVEAL_WAIT_MS`: a set whose cards were never seen away shows its plates this long after the third card landed.
- `draft-screen.ts` `CARD_CLS`: the card classes watched; each change is logged as `SBH card` with the ms since the names changed.
- `warm.ts` `warm`: a new hero's engine input, letters and imbue list are built in a `setup` job before the first draft needs them (the letters come from the fitted table, since no letter table is shipped). When it ends and no set's cards are known, a `warm` job calls a practice set of the hero's first three tier-1 items with one re-roll left and throws the call away. That first estimate is the slow one: the script engine has not run the code before and the per-hero tables are not built, and in round 1 it used to land on the first real set. The practice set differs from any dealt set, so the first real call is worked out as before; the estimate count rises by 1.
- `warm.ts` `warm`: a `call` job is never pushed out by the warm-up, and the warm-up waits while one runs.
- `draft-screen.ts` `watchPicks`: a card already gone when its names came does not spend the set.
- `draft-screen.ts` `advise`: on the first draft since the script loaded, a round past 1 means the game was restarted or the HUD reloaded mid-match.
- `draft-screen.ts` `showSet`: names must hold one more tick because the game may set the three labels a frame apart. Plates come when the third card lands; only a set never seen away waits, so no plate sits on an old card.
- `state.ts` `seen`: what the draft screen has seen of the set on show, read and changed by `draft-screen.ts` and `draft-log.ts`: `key` is the three card names joined by `|`, '' while not all three are named.
- `draft-screen.ts` `newSet`: fires for a new set, a re-roll or the cards going; old plates go at once because a re-roll swaps the names under them, and the new set counts its landings from here.
- `draft-screen.ts` `matchStart`: a match's first draft starts from nothing, because the stored names and picks belong to the last match.
- `draft-screen.ts` `advise`: a slot with no name does not stop the call; the line under the cards says which slot is not named.
- `draft-screen.ts` `advise`, `showAdvice`: the call of a new set runs in slices (`sliced.ts`) and the plates draw when the last slice ends. A signature that changes while the call runs starts the call again without a new draft number; a new set, a spent set or a closed panel drops it (`endJob`). A draft number is taken when the call starts, so a dropped call leaves a gap in the numbers.
- `draft-screen.ts` `showSet`: on a tick with the signature unchanged the panels found before are used again (`keep`, panels.ts) and the layout is not run; the plates are laid out when they are drawn and once more with the plate log 300 ms later, when the cards have stopped moving.

## src/draft/panorama/hud.ts

- `attributes.ts` `names`: the attribute sb_helper_names.js fills with item names the tooltip, sell popup and quickbuy rows showed this match.
- `attributes.ts` `seq`: this match's picks in order as model tokens, joined by `,`.
- `attributes.ts` `imbue`: the hero's imbue suggestions as `item name=bar number` joined by `|`, read by the imbue picker's script.
- `attributes.ts` `tip`: the item the game's tooltip shows now, written by sb_helper_names.js.
- `attributes.ts` `ask`: set while the draft script asks a bonus picture for its tooltip, so the names script keeps that tooltip unseen.
- `hud.ts` `TYPE_CLASS`: pairs the item grid's category classes with the names the app's data gives them.
- `hud.ts` `heroIdOf`: reads the `heroid` property of a top-bar player's CitadelHeroBadge; it is 0 before the badge has one.
- `hud.ts` `roundText`: in citadel_hud_top_bar.xml the round label has a class but no id, and logs show both "ROUND n" and "Round n", so the box's labels are tested last first for a digit and the class or word; kept once found.
- `hud.ts` `slotCls`: the class each grid slot carried at the last read, tried first next time.
- `hud.ts` `localized`: an unresolved localization token comes back with its braces, so text holding `{`, `}` or `#` is treated as empty.
- `hud.ts` `storedNames`: the attribute holds names joined by `|`.
- `hud.ts` `hudRoot`: the topmost panel of the HUD, found once by climbing from the draft panel (`topOf`, panel_walk.ts).
- `hud.ts` `kept`: panels found from the HUD root are kept because searching the whole HUD every tick costs the game time; a missing one is looked for again, since the game builds parts of the HUD after the draft script loads, and so is one that is no longer valid, since the game rebuilds parts of it.
- `hud.ts` `roundOf`: `ROUND 2` gives 2; 0 when it does not read.
- `hud.ts` `choiceOf`: `CHOICE 2 OF 3` gives 2; 0 when it does not read.
- `hud.ts` `rerollsOf`: `1 Re-Roll Remaining` gives 1, a depleted panel 0, and null when neither reads.
- `hud.ts` `localHero`, `cardPanels`, `cardNames`: the local player's entry and badge, the three cards and their name labels are found once and kept; they were looked up from the HUD root on every tick. A hero that reads 0 forgets all kept panels so the next tick looks again.

## src/draft/panorama/log.ts

- `log.ts` `fail`: logs an error once per text and at most 21 different ones, so a fault hit every tick does not flood the console.

## src/draft/panorama/panels.ts

- `panels.ts` `ctx`: the draft layout's own panel; the mod's panels sit under it and its offsets are the plates' origin.
- `panels.ts` `cursor`: `$.MousePosition` is the only cursor call, since Deadlock gives the draft script no `GameUI`. The answer is untyped and checked as a pair or as named fields; this game's `GetPositionWithinWindow` logged `{"x":0,"y":0}`.
- `panels.ts` `offsetTo`: an unplaced panel reports offsets near the float limit, so anything at 1e7 or above counts as not laid out and gives null.
- `panels.ts` `uiScale`: screen px per layout px.
- `panels.ts` `relPos`: layout px measured from the draft panel; null until the game has sized the panel.
- `panels.ts` `absPos`: screen px, summed up to the topmost panel.
- `panels.ts` `place`: a box the panel already has is not set again.
- `panels.ts` `keep`: a panel found before is used again while the game says it is valid, and looked up again when it is not or was never found. `forgetPanels` empties the kept panels at each new set and each new call, because a re-roll may rebuild the cards.

## src/draft/panorama/pip-marks.ts

- `pip-marks.ts` `AP`: the game's ability point colour (apCurrencyColor); the constant after it is the game's off-black for a marked pill.
- `pip-marks.ts` `PIP_STYLE`: an off-white edge, a glow outside it and a third larger than the game's pill; these do not depend on the fill, which the game's own "can upgrade" look painted over.
- `pip-marks.ts` `UPGRADE_CLS`: the classes the game puts on a buyable pill; logged on each mark so the report counts the marks the game agreed with.
- `pip-marks.ts` `placeOver`: when the game refuses the pill's style, the mod's own pill goes over the game's. Marks are only planned once all 12 pills were found, so a missing pill needs no case here.
- `pip-marks.ts` `flashOf`: the game's `.upgradeReadyFlash` child fills a buyable pill with a pulsing light green over its fill and edge, so it is hidden on a marked pill.
- `pip-marks.ts` `stylePill`: the fill is set first and its refusal sends the mark to an overlay; each extra is set on its own so one the game refuses does not cost the others, and its name goes into `refused`.
- `pip-marks.ts` `pointRate`: null when the hero's model has no ability points; asked once per length of the plan, each planned point going on the end of the picks as if bought.
- `pip-marks.ts` `diag`: per pip not marked, how far the search got: slot, pill, a spare panel of the mod, and both places.
- `pip-marks.ts` `markOne`: keeps the mark from the last pass when the pill and its look have not changed. An overlay takes a spare panel no kept mark holds, so marks that left the plan are dropped first.
- `pip-marks.ts` `markPips`: uses the hero's order in data/ability-orders.json where it has one, else the model's marking; with the mod's panels missing nothing is marked but the plan is still logged. `retry` counts passes: after a draft whose pills were not all found the HUD is walked again after 1, 3 and 8 s (`retryPips`), since the game may build the pills after the first draft opens. The walk figures belong to the first pips line after a walk; later lines say 0.
- `pip-marks.ts` `pipTrack`: runs 4 times a second; with points owed the pills are read and marks redone when a pill changed, and with none owed they are read only while the draft panel is up.
- `pip-marks.ts` `watchPips`: a new round clears the marks.

## src/draft/panorama/pip-read.ts

- `pip-read.ts` `pushKids`: pushes children so they come off the stack in order.
- `pip-read.ts` `walkSteps`: walks the whole HUD less the mod's own panel for every panel with id `abilities`, and for `slot_signature_N` panels with pips that sit under none of them.
- `pip-read.ts` `pipSlots`: the HUD holds more than one `abilities` panel and a second `slot_signature_N` set with no pips, so only one with an `AbilityUpgradePips` child counts. The walk costs 0.2 to 0.9 s, so it runs once per match; slots gone invalid are looked up under their own parents.
- `pip-read.ts` `pipStates`: indexed ability * 3 + tier - 1; `canUnlock` is not "buyable" (it was seen on 2:2 while 2:1 was not bought), so only `canAffordUpgrade` counts.
- `pip-read.ts` `readPips`: each point bought since the last read gets an `SBH ability` line and a token on the end of the match's pick order.
- `pip-read.ts` `costLabel`: the cost label sits a few levels down inside a pill.
- `pip-read.ts` `walkSteps`, `WALK_STEP`: the once-a-match walk of the HUD yields every 40 panels and runs in pieces of `SLICE_MS` (4 ms) over the ticks (`walkOn`, true while it is unfinished); before it was cut up it took 724 ms in one step. The pill marks of a match's first draft come when the walk ends, a few ticks later. `pipSlots` finishes the walk in one go if something asks for the slots before that.

## src/draft/panorama/plates.ts

- `plates.ts` `missingPanels`: names the mod's own panels the layout did not give it; with any missing, nothing is drawn.
- `plates.ts` `CARD_BOX`: layout px of the three cards at 1920x1080, used until the game has sized them.
- `plates.ts` `CIRCLE`: the card's circle inside its 400 px box is 350 px across and centred, measured on a recording.
- `plates.ts` `REROLL_H`: the re-roll plate is taller than a card's because players missed the call at card height.
- `plates.ts` `SLOT_W`: the widest a plate's slot may be; slots as wide as 800 px lay over each other and no plate got a hover.
- `plates.ts` `REROLL_SLOT`: hover slot 4 is the RE-ROLL THIS SET plate; the cards are 1 to 3.
- `plates.ts` `ROW_H`: one hover box row in layout px, for 18 px text.
- `plates.ts` `lostPanels`: panels go missing after a game update that renames the draft panel or a broken install; then nothing is drawn but the call is still worked out and logged.
- `plates.ts` `layout`: a slot is as wide as the distance between cards, never over a neighbour's slot; the re-roll call shows with the third card, like the plates.
- `plates.ts` `drawPlate`: plate, ring and veil come when that card's reveal ends and ease in through sb_helper.css; the plate has a sign cell and an Enhanced cell only: the bonus and imbue cells are gone because the win value reads neither, while the imbue suggestion still goes to the picker popup and the `SBH imbue` log line; glow and take plate wear the card's category colour.
- `plates.ts` `showTip`: the re-roll plate's box shows only on a called re-roll; the box widens up to 640 px because bonus rows are longer than the 300 px the other rows fit in. `drawPlates` fills an open box again, since a bonus name read under the cursor changes its numbers.
- `plates.ts` `pollHover`: in some matches no plate mouse event fired, so each tick the plates are also asked for their hover style and the mouse position is tested against their boxes.
- `plates.ts` `logPlates`: logged once per draft, 300 ms after the plates are drawn; the report counts the plates placed from it.

## src/draft/panorama/sliced.ts

- `sliced.ts` `runJob`: runs each piece from `$.Schedule(0, ...)`, which the game runs on a later frame, so frames are drawn between pieces. One job at a time: a new job or `cancelJob` makes the old one stop at its next piece. The kinds are `setup` (a new hero's input and letters), `warm` (the practice estimate), `ahead` (the estimate before the cards show) and `call`.
- `sliced.ts` `logEnd`: every job writes one `SBH job` line when it ends, fails, is replaced or the panel closes: kind, draft, round, slices, workMs, maxSliceMs, over4ms, over8ms, wallMs, end, the tick's phase, `drawMs` (the time its `done` took, which is the plates being drawn for a call), `estimates` (the count made since load) and `slow`, up to 20 pieces of 8 ms or more as `[ms, phase]`. The user reported lag the old log could not place; this line says which job, and how much of it, ran in pieces that were too long.
- `sliced.ts` `finished`: the result is handed over on a frame of its own, so drawing the plates never shares a frame with the last piece of the call.

## src/draft/panorama/state.ts

- `state.ts` `state`: a reload of the script starts it afresh; what must outlive a reload is kept in attributes on the HUD's root (hud.ts).
- `state.ts` `PipMark`: either the game's pill restyled (`style`) or one of the mod's pills drawn over its place (`overlay`); `cls` holds the game's "can buy" classes last seen.
- `state.ts` `hovered`: 1 to 3 a card's plate, 4 the re-roll plate, 0 none.
- `state.ts` `job`: the draft whose points are still owed; its marks follow the pills after the draft panel closes.

## src/imbue/sb_helper_imbue.js

- `sb_helper_imbue.js` `tick`: the script of the imbue picker popup; it fills the suggested ability's option in the game's ability point colour, reading the suggestions from the HUD attribute the draft script leaves. Every popup is logged, suggested or not.
- `sb_helper_imbue.js` `tick`: the HUD root, the menu, the options box and the name label are found once and kept (`kept`, panel_walk.ts); the suggestions attribute is read once each time the popup opens. Before, every tick walked 5 parents and made 3 `FindChildTraverse` calls, 10 times a second for the whole match.

## src/layout/sb_helper.css

- `sb_helper.css` `#SbHelperMenu`: colours are the game's own (citadel_base_styles.css, citadel_item_draft_option.css): off-black #10130D, off-white #FFEFD7, courage #EC9719, fortitude #7BBA1D, spirit #CE90FF, legendary gold #FFD277, rare #b6ffe3, ability points #d8b8ff; fonts oracle (VALVEOracle) and block (VALVEPulp).
- `sb_helper.css` `#SbhTip.SbhOn`: an id rule beats a class rule; without this rule the tip and the line stayed collapsed in a played match.
- `sb_helper.css` `.SbhSlot.SbhOn`: the fade runs each time a panel is shown, as the game's own courageAnimateIn: 0.3 s ease-in.
- `sb_helper.css` `SbhTagGroove`: the grooved tag of the game's rare and legendary indicators (TagGroove1), on the advised plate.
- `sb_helper.css` `.SbhGlow`: a solid ring in the category's colour with that colour's light around it, because the light alone was too easy to miss.
- `sb_helper.css` `.SbhPlate.SbhTake`: filled with its card's colour with dark text, because a dark plate with a thin coloured edge was hard to tell from the other two.

## src/names/sb_helper_names.js

- `sb_helper_names.js` `tick`: a tooltip counts again each time it opens, because the draft script empties the store when a match starts; while `sbh_ask` is set the item tooltip stays unseen so the draft script can read a bonus name from it. After the ask ends (`hideForAsk`) the tooltip stays unseen until it has been closed for 10 ticks (0.3 s) or shows another name: the draft script sends the mouseout and clears `sbh_ask` in the same step, and in 0.5.21 the tooltip came back to full opacity while the game was still fading it out, so it flashed with no cursor on the card. A popup names its item in one of two labels; the one that held a name is kept, or every tick would look for the other.
- `sb_helper_names.js` `tick`: the HUD root, the panel type and the name labels are read once at load; a label is found again only when its text reads null. Before, every tick walked 5 parents and searched for a label, 33 times a second in the tooltip. After the ask ends (`hideForAsk`) the tooltip stays unseen until it has been closed for 10 ticks (0.3 s) or shows another name: the draft script sends the mouseout and clears `sbh_ask` in the same step, and in 0.5.21 the tooltip came back to full opacity while the game was still fading it out, so it flashed with no cursor on the card.

## src/shared

- `panel_walk.ts` `topOf`: the draft, names and imbue scripts each run in a layout of their own; the build bundles this file into each with esbuild, so the panel walk has one copy.

- `fit-table.ts` `fitCardsOf`: after the two inputs against the best other card come the set of the round (2 or 3) times the card's tier, and the count of owned Enhanced items times the card's tier and times whether the card is Enhanced. A value that is the same for every card of a set cannot move a choice among them, so each is multiplied by something of the card. They are appended last so a table fitted without them still scores (`utility` reads only as many inputs as the table has weights).
- `panel_walk.ts` `kept`: a panel found once under a parent and found again only when a read of it gives null, which is what a removed panel gives through `tryGet`.

- `dealt-picks.ts` `dealtPickMean`: the mean over the 600 dealt sets of the pick model's best utility. The dealt sets repeat about 60 cards, so each card is ruled once on its own (`aloneOf`: score before build fit, tier, summed terms, next-pick chance, shrunk win rate) and a set only adds what depends on its three cards together (`topUtility`: build fit shares from the three chances, the Enhanced beat, the best other card). It gives the same number as ruling each set whole, which `npm run golden -- --diff` and `npm run yardstick` check; in Node without the JIT a logged draft fell from 32 ms to 13 ms.
- `rule.ts` `ruleCall`: the engine is asked with no re-roll left because only its ranked cards are used; with one left it also values a fresh draw of every set (`expectedBestOfSet`), which the call never read.
- `card-deal.ts` `chancesLeft`, `pick`: the pick chances of a pool with no card or one card taken out are the same for every deal, so they are kept on the pool. With two taken out `pick` multiplies each weight by its bucket's rate as it walks the pool and builds no array; the sums run in the order they always did, so a seed deals the same sets. The pick now halves a list of running sums kept beside the chances for each pair taken out, which cost less than the walk once the sums were kept; where the drawn number lies within `ROUNDING` (1e-9) of a running sum, the walk runs instead, so a seed deals the same sets (612,000 picks of the logged drafts gave the same place, and none fell in that margin).
- `draft-screen.ts` `ahead`: while a set's cards are still hidden the call is run once with the reads of that moment and thrown away, so the re-roll estimate is in the cache when the cards land. The reads are taken again every 250 ms and the job restarts when they changed (the owned slots can lag a pick). A set that lands while this job runs waits for it. `aheadMs` on the `SBH draft` line is that work.
- `draft-screen.ts` `unchanged`: the screen signature changes when a tooltip adds a name to `sbh_names`, which made 0.5.21 run and draw the call again with the same reads (205 draft lines for 17 drafts, and restarts of a running job that showed the call up to 3.3 s late). Now equal reads only move the signature.
- `warm.ts` `setupSteps`: the first tick with a hero once did the hero input, grades, win letters and imbue bars in one step (232 ms in a match); they are one job in 4 ms pieces, imbue bars first because the imbue script waits for them.


## Lag: the 4 ms pieces and the log that names what is left

- `call.ts` `callSteps`, `valueSteps`, `rule.ts` `ruleSteps`, `scoring.ts` `baseSteps`, `hero-input.ts` `inputSteps`: the parts of a call that used to run whole before the estimate (the base scores of every item, the rule call, the three card values, a hero's input) now yield too. At 10 ms a piece they fitted in one; at 4 ms the base scores alone did not. The engine's `computeBaseScores` (vendor/app) was made a generator for this and `baseScoreSteps` is exported; its numbers are untouched.
- `dealt-picks.ts` `RANK_CHUNK`: the dealt cards are ranked by the engine 4 at a time with a pause between, since ranking all of them at once was one piece of over 4 ms. A larger chunk was measured and saved nothing.
- `dealt-picks.ts` `aloneOf`, `rule.ts` `scoredAlone`: a dealt card on its own needs only its score and the row numbers the pick model reads, so they are taken from its ranked row and its win and unbacked moves (`movesOf`). Before, each of the about 60 cards ran the whole rule call, which also wrote hover rows nobody read. The numbers are the rule call's own with build fit, pair, bonus and beat at 0, which is what a lone card gets.
- `fit-table.ts` `CardTerms.fixed`: a card's utility is a sum of one term per input; every term but four is the same in every set the card is dealt into, so they are summed once per card (`termsOf`) and `utilityIn` adds the four that depend on the set. The sum is added in another order than `utility` does, so the last bits can differ; the calls are equal on every logged draft (`npm run golden -- --diff`) and every yardstick set.
- `tick-log.ts` `tickEnd`: a tick of 8 ms or more writes `SBH slow` with its ms, draft, round, phase, the gap since the tick before and the ms spent in each part (reads, ahead, advise, draw, hover, pips, bonus, warm; `lap` closes a part). At most 200 a round. Hidden ticks are logged too, since a slow pip read is felt the same.
- `tick-log.ts` `sayPerf`: `SBH perf` is written when the draft closes, not only at the next round's start, so the last round of a match has one. `over4ms` counts ticks of 4 ms or more, `over8ms` of 8 ms or more, `visibleS` the seconds the panel was up.
- `draft-log.ts` `logUsedReroll`: when the set changes inside one round and choice and the old set was not picked from, the user re-rolled; `SBH reroll` is written with `used: true`, the round, the choice text, the cards before and after and the re-rolls left. It answers whether it was one: the set a re-roll brings on round 1 choice 1 does not start a match, so the picks and ability points kept so far stay (`seen.rerolled`). A called re-roll writes `SBH reroll` with `plate`, as before.
- `engine.ts` `itemById` (vendor/app): the items of an input are looked up in a map by id made once per input, the first of a repeated id kept as `find` did; `scoreOffer` searched the 200-item list for each card and owned item.
- `dealt-picks.ts` `topUtility`, `fillAbove`: the per-set work fills arrays kept at module level and finds the best and second-best value of the set in one pass, so a set builds no objects. Its sets are walked by index with one card list filled again for each set.
- `fit-table.ts` `termsOf`, `utilityIn`: the term formula is written out in both instead of called a term, and the four set inputs are skipped by comparing their index.
- `card-deal.ts` `redrawSteps`: each place in a pool and card position has one `Dealt` object, used in every set dealt there.
- `rule.ts` `splitRow`: the enhanced split rows are read from a map by item made once per row list; `shrunkRate` searched about 150 rows for each dealt card.
- `hud.ts` `iconAt`: the 15 `ModIcon` panels of the owned grid are kept once found and looked up again only when one is no longer valid; the grid was searched once a slot on every read of the owned items.
- `main.ts` `tick.entered`: the argument and time of the last `CitadelItemDraftEnterState`, logged with each bonus ask so a match shows which state the game was in when a face-down read worked.

## Bonus names: read before the card's number draws

- `bonus-value.ts` `AskStage`: a bonus picture is asked for its tooltip at up to three moments: `facedown` (the card is dealt but hidden), `reveal` (the card has left hidden or anticipation) and `shown` (it has landed). The earlier a read works, the less often a plate has to change after it drew. Which stage the game answers at is not known from files; the `stage` field of `SBH bonusask` in a match log says.
- `bonus-value.ts` `ASK.earlyWaitMs`: an early stage waits 200 ms for the tooltip, half of `waitMs`, and is asked once; a miss is counted as a refund, not a try, so the six tries of the shown stage are all still there. Two early misses use 2 of the 6 refunds.
- `bonus-value.ts` `PLATE_WAIT_MS`, `plateWaits`: a bonus card's plate is held back up to 400 ms after its reveal for the name. It ends `read` (the name came), `ran out` (400 ms passed; the plate draws with the average and may change once), or `drawn` (the call that counts the name is on show). Only that card's plate waits; the re-roll plate waits with it because its call can change with the name.
- `bonus-tooltip.ts` `askEnd`: an early ask always sends `onmouseout`, sent or not, because a face-down card may open a tooltip the script never saw. The `SBH bonusask` line carries `stage` and what the card looked like: its classes, ms since reveal, the draft state and ms since it, width, and whether the cursor was on the card.
- `bonus-tooltip.ts` `heldPlates`: writes `SBH platewait` with draft, slot, name, ms and end when a held plate is let go.
- `draft-screen.ts` `askNext`: runs at the top of `showSet`, before the wait for the cards to land, which is what lets an ask go out while the card is face down.
- `sb_helper_names.js` `ticksSinceAsk`: the tooltip stays unseen for 0.3 s after any ask ends, whatever name it shows, as well as while the asked name stays up. An early ask can open a tooltip with a name the script did not expect, and the old rule hid only the expected one.
- `CitadelShowModTooltip` and its variants must not be listened to: the game's argument builder for the event leaves the item slot empty, the same flaw that crashed the game on the purchase events. The tooltip is read by polling the attribute the names script writes, never by an event.