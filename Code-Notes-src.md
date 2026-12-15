# Code Notes: src

> What the code under `src/` cannot show: reasons, game and API behaviour, where numbers come from, links between files.
> The code carries no comments. Add or change an entry here in the same change as the code it is about.
> Entry form: file, symbol, fact. Other pages: Code-Notes-scripts, Code-Notes-scripts-train, Code-Notes-tests.

## Constraints

- `hud.ts` `ATTR`: scripts of different layouts share no variables, so the draft, names and imbue scripts pass data through attributes on the topmost HUD panel, which also outlive a reload of the draft script.
- `panel.ts` `tryGet`: a panel the game has removed throws on any read and the draft script must keep ticking, so every panel call goes through it; a throw or an unset value becomes null.
- `main.ts` `listenToPlates`: the draft script adds no listener and no panel to a card, never listens to a purchase event and never takes focus; everything it draws sits in its own panels.
- `bonus-ask.ts` `askBonus`: a script can read nothing of a card's bonus picture, but the game's item tooltip names the item, so the name comes from the tooltip, pointed at by the player or opened unseen.
- `hud.ts` `ownedSlots`: the HUD's panel ids and classes are the game's own and undocumented, so each read checks what it gets.
- `panel.ts` `say`: writes `SBH <kind> <part>/<parts>: <text>` in parts of 400 characters; `npm run report` reads these lines, so everything a step learns is logged this way.
- `panorama.d.ts` `Panel`: holds only the parts of the Panorama script API the mod uses; reads are typed `unknown` where the game may hand back anything (a removed panel, a value never set), so callers check them.

## src/draft/bonus-ask.ts

- `bonus-ask.ts` `bonusTips`: keyed `key:slot` per card of a set; holds the bonus item names the game's tooltip showed for that card.
- `bonus-ask.ts` `askTries`: asks sent per bonus picture, keyed `key:slot:n`.
- `bonus-ask.ts` `ASK_MS`: with the two constants after it: how long one ask waits for the tooltip, the pause between asks, and the asks per picture.
- `bonus-ask.ts` `watchBonusTip`: a hovered card keeps its hover style while the cursor is on its bonus picture, so a tooltip naming an item that is none of the three cards and not owned names that card's bonus.
- `bonus-ask.ts` `panelEvent`: with a card's tooltips on, the game stores an `onmouseover` action on each bonus picture that opens the item tooltip; `DispatchPanelEvent` runs a stored action by name. The script runs it, reads the name, then runs `onmouseout`; cursor, picture and card are not touched.
- `bonus-ask.ts` `askStep`: sends the event one tick after `sbh_ask` is set, because the names script keeps the tooltip unseen only while that attribute is set, then waits for the tooltip's name.
- `bonus-ask.ts` `bonusRead`: one entry per `hasBonusN` class on the card; an entry the tooltip has not named yet is scored as the average of the items the bonus can be.

## src/draft/bonus.ts

- `bonus.ts` `BONUS_NAMED_MAX`: the player can see the bonus picture the script cannot, so when the bonus can be this many items or fewer the hover box lists the card's score for each.
- `bonus.ts` `BonusAdjust`: `rows` cents are hundredths of a point; `cands` lists each item an unnamed bonus can be with what it adds over the average the score counts.
- `bonus.ts` `bonusAdjust`: a card built from an owned item uses it up and the game gives one item of its tier in its place, so the card is worth the bonus score less the used-up item's. With fewer bonus pictures than owned parts, the highest tier part is the one used up; a missing engine score is a fault, not a zero.
- `bonus.ts` `bonusFromTip`: a tooltip name counts as the bonus only when it is a draftable item, none of the three cards, and not owned.
- `bonus.ts` `bonusTarget`: `got` holds the names read so far by position; the answer is the first picture with no name and tries left.

## src/draft/call.ts

- `call.ts` `unexplained`: used with no fitted table or a card the table cannot read; a matched card keeps its hero letter when there is a table and shows `?` with none, because the letter comes from the table.
- `call.ts` `callOn`: exists because scripts work the rule call out once per set and reuse it; `ruled` is read, never changed.
- `call.ts` `REROLL_DEALS`: the number of dealt re-rolls behind the re-roll box's expected best.
- `call.ts` `poolNamed`: with no model numbers for the re-roll box, the rule's pair moves go under their own names.
- `call.ts` `rerollOnModel`: re-rolls the set REROLL_DEALS times on the game's draw, seeded so it is the same every time, and scores each dealt set as its own set with one re-roll fewer, since two inputs depend on the whole set. The engine never scores a card by its neighbours, so one pass over all dealt cards serves every set.

## src/draft/data.ts

- `data.ts` `Packed`: rows of `{item_id, wins, matches}` as one flat list: index into `SlimData.ids`, wins, matches.
- `data.ts` `pm`: two-item rows as a flat list: index a, index b, wins, matches.
- `data.ts` `pills`: the round (1 to 5) that buys each pill in the app's standard order, 4 abilities in bar order by tier 1, 2, 3; null means no reliable order.
- `data.ts` `cls`: `m_strCSSClass` from the local abilities.vdata; '' when the item has none, and the grid then shows `item_passive`.
- `data.ts` `po`: the same in every hero file, so it is stored once.
- `data.ts` `imbue`: hero id to item id to a flat list of `[bar 1-4, matches, wins, ...]`.
- `data.ts` `fitted`: null means the rule call stands.
- `data.ts` `orders`: hero id to the round that buys each pill in its most common high-elo order; a hero without one keeps the model's marks.
- `data.ts` `inputFor`: turns one hero's packed rows back into the objects `adviseDraft` takes; null when the hero or its numbers are missing. Only the last hero's input is kept.

## src/draft/display.ts

- `display.ts` `SIGNS`: lowest first; the minus is U+2212, the character the app's `formatSigned` writes, and `points` uses the same one.
- `display.ts` `plateCells`: a plate with a sign shows no number.
- `display.ts` `tipLines`: the close-call and re-roll notes go above the rows, other notes below.
- `display.ts` `rerollLines`: `Gain` is worked out from the two numbers as shown so the box adds up; with no fitted table only the rule's gain, hold and chance lines show.
- `display.ts` `bucketLine`: a row at nothing prints as `0.00`.
- `display.ts` `winLine`: the item's shrunk win rate on the hero against the hero's average item; '' with no matches.
- `display.ts` `plateWidth`: a rough width measured on screen: 22 px of padding, about 10.5 px a character, 10 px a cell, in layout px.
- `display.ts` `platesTouch`: plates are given as centre x, top y and width; touching means closer than 8 px on the same row.
- `display.ts` `draftLog`: feeds the `SBH draft` line the report reads: per card every hover row with its value, the card marked beside the take, and the two numbers of the re-roll rule.
- `display.ts` `pipsLog`: feeds the `SBH pips` line: points handed out by this round, points spent, the budget the marks share, and each mark's cost.
- `display.ts` `missingPanels`: names the mod's own panels the layout did not give it; with any missing, nothing is drawn.

## src/draft/draw.ts

- `draw.ts` `DrawRound`: one round of data/draw-rules.json, which `npm run extract` reads from the game's generic_data.vdata_c and heroes.vdata_c. `sets` gives the tier of a normal card, of a rare card, and the set's weight in the round's rare cards (null: even); `rareCount` weighs how many rare or enhanced cards a team gets.
- `draw.ts` `rarePerCard`: the chance one card of each set is rare, and that one card is enhanced; the team's counts spread over its cards.
- `draw.ts` `DrawRules`: `players` is players a side; `buckets` by tier holds the Good and Normal shares and the pick rate in percent an item needs to be Good (null: no split). `weights` lists only weights that are not 1; `counters` is enemy hero to item to weight multiplier.
- `draw.ts` `good`: hero id to the items above their tier's threshold in some phase of the hero's popular items.
- `draw.ts` `itemWeight`: an item's weight is 1 unless the table says otherwise, times the counter weight of each enemy hero that has one for it; owned items and weight 0 items are never dealt.
- `draw.ts` `poolOf`: in tiers 1 to 4 a card comes from the Good bucket (items the hero picks more often than the tier's threshold) or the Normal bucket by the tier's shares; tier 5 has no split.
- `draw.ts` `chances`: `removed` holds indexes into the pool; a bucket with nothing left hands its share to the other.
- `draw.ts` `Deck`: made once per call; `vals` maps tier to plain and enhanced scores by pool index, `order` maps tier to plain and enhanced pool indexes sorted by score, low to high.
- `draw.ts` `exactDeal`: counts every way a set can be dealt, since the 3 cards of a set are distinct: cards dealt to earlier slots of the same tier are gone from a later slot's pool.
- `draw.ts` `slotsMean`: deals each slot on its own, so cards may repeat; it is the fast version for the hold value's many deals.
- `draw.ts` `seeded`: the same seed gives the same numbers in [0, 1), which keeps the re-roll numbers the same on every run.
- `draw.ts` `dealFrom`: null when a slot has nothing left to deal.
- `draw.ts` `redraws`: a re-roll deals 3 new cards with each slot's rarity (its tier) and enhanced state kept, leaving out the 3 cards it replaces and the owned items; a deal with an empty slot is left out.
- `draw.ts` `roundRules`: rounds past the table's end use its last entry.
- `draw.ts` `freshSlots`: `set` is 0 to 2; each card is rare and enhanced by the round's per-card chances.
- `draw.ts` `HOLD_DEALS`: deals per later set behind the hold value.
- `draw.ts` `RerollOdds`: `chance` is the share of re-rolls whose best card beats the set's best now; `hold` is what the re-roll is expected to gain if kept for the round's later sets, 0 on the last set.
- `draw.ts` `rerollOdds`: the re-roll's own deal is counted exactly. The hold value plays the later sets from the last back, each dealt HOLD_DEALS times with a seed, using the re-roll when its expected best less the deal's best beats keeping it.

## src/draft/fitted.ts

- `fitted.ts` `Fitted`: fitted by scripts/train/fit.ts on high-elo replay drafts to predict the kept card. Utility is `heroCard[<hero>|<key>] + card[<key>]` plus `w[j] * (x[j] - mean[j]) / sd[j]` per input; the key is `<item id>:1` enhanced, `<item id>:0` plain.
- `fitted.ts` `pair`: terms named `e<enemy hero>|<key>` and `o<owned item id>|<key>`, added when that hero is an enemy or that item is owned; a table with it reads PAIRED_FIT_INPUTS inputs.
- `fitted.ts` `CLOSE_PROB`: a second card is named when its fitted probability is within this of the first's.
- `fitted.ts` `FIT_REROLLS`: three states of re-rolls left: none, 1, 2 or more.
- `fitted.ts` `FIT_INPUTS`: counts the context inputs: the rule rows (ROW_KEYS), tier by round, tier by re-rolls left, and owned items in the card's category.
- `fitted.ts` `PAIRED_FIT_INPUTS`: a table with pair terms reads two more inputs: the card's tier and its rule score, each minus the best among the other offered cards.
- `fitted.ts` `ItemInfo`: the category is weapon, vitality or spirit.
- `fitted.ts` `cardsOf`: null when a card is unread or the rule could not score it.
- `fitted.ts` `pairedCardsOf`: the two extra inputs are 0 for a lone card; also null when a card is unread or unscored.
- `fitted.ts` `ModelRow`: `cents` are hundredths of the model score.
- `fitted.ts` `PackedFit`: `card` is a flat list of card number and value; a card number is 2 x (index into ids) + 1 for enhanced, stored as its step from the one before. Values and `w` are ten-thousandths, `mean` and `sd` millionths.
- `fitted.ts` `roundFit`: the fit rounds its table to the packed steps before it is scored, so the packed table is the scored one.
- `fitted.ts` `enemy`: the pair terms per enemy hero id and per owned item id, each a list shaped as `card`.

## src/draft/hud.ts

- `hud.ts` `names`: the attribute sb_helper_names.js fills with item names the tooltip, sell popup and quickbuy rows showed this match.
- `hud.ts` `seq`: this match's picks in order as model tokens, joined by `,`.
- `hud.ts` `imbue`: the hero's imbue suggestions as `item name=bar number` joined by `|`, read by the imbue picker's script.
- `hud.ts` `tip`: the item the game's tooltip shows now, written by sb_helper_names.js.
- `hud.ts` `ask`: set while the draft script asks a bonus picture for its tooltip, so the names script keeps that tooltip unseen.
- `hud.ts` `TYPE_CLASS`: pairs the item grid's category classes with the names the app's data gives them.
- `hud.ts` `heroIdOf`: reads the `heroid` property of a top-bar player's CitadelHeroBadge; it is 0 before the badge has one.
- `hud.ts` `roundText`: in citadel_hud_top_bar.xml the round label has a class but no id, and logs show both "ROUND n" and "Round n", so the box's labels are tested last first for a digit and the class or word; kept once found.
- `hud.ts` `slotCls`: the class each grid slot carried at the last read, tried first next time.
- `hud.ts` `localized`: an unresolved localization token comes back with its braces, so text holding `{`, `}` or `#` is treated as empty.
- `hud.ts` `storedNames`: the attribute holds names joined by `|`.

## src/draft/imbue.ts

- `imbue.ts` `ImbueStat`: `bar` is the ability's place, 1 to 4.
- `imbue.ts` `suggestImbue`: the best win rate among abilities with 200 matches or more, else the most matches; ability 4 is barred with `nonUlt`.

## src/draft/items.ts

- `items.ts` `itemByName`: matches the exact name a card prints, case and spacing aside; when two items share a name the first wins.
- `items.ts` `gradesOf`: the letter is the app's tier list grade of the item among its own tier.
- `items.ts` `componentsOf`: includes items reached through another item, not only direct parts.

## src/draft/main.ts

- `main.ts` `TICK_S`: seconds between looks while a set is dealt on the open draft panel.
- `main.ts` `IDLE_S`: the tick while the draft panel is up but no set is dealt (buy phase).
- `main.ts` `HIDDEN_S`: while the draft panel is hidden: one visibility read, 4 times a second, and nothing else.
- `main.ts` `hiddenTick`: besides visibility it reads the 12 pills while ability points are owed, because the marks stay after the draft closes.

## src/draft/model.ts

- `model.ts` `Token`: an item id (positive) or an ability point as -(ability * 3 + tier), ability 0-3, tier 1-3. The model is a one-layer GRU per hero trained by scripts/train/train.py; here it only runs forward.
- `model.ts` `q`: int8 weights in base64, tensors in this order: emb (V+1 x E, row V starts a match), wih (3H x E), whh (3H x H), bih (3H), bhh (3H), wout (V x H), bout (V).
- `model.ts` `HeroModel`: `s` holds one scale per tensor (weight = int8 * scale); `abilities` says whether the hero's training rows held ability points.
- `model.ts` `ModelFile`: `version` is the trained file's own and is not packed into the mod; a token's index in `tokens` is its output row.
- `model.ts` `int8Of`: decodes base64 by hand because Panorama's script has no atob.
- `model.ts` `stepGru`: uses PyTorch's gate order r, z, n.
- `model.ts` `nextLogits`: keeps the last answer because the re-roll box asks for the same picks once per dealt set; null with no model for the hero.
- `model.ts` `nextChances`: shares of the softmax; 0 for a token the model does not know.

## src/draft/panel.ts

- `panel.ts` `ctx`: the draft layout's own panel; the mod's panels sit under it and its offsets are the plates' origin.
- `panel.ts` `fail`: logs an error once per text and at most 21 different ones, so a fault hit every tick does not flood the console.
- `panel.ts` `cursor`: `$.MousePosition` is the only cursor call, since Deadlock gives the draft script no `GameUI`. The answer is untyped and checked as a pair or as named fields; this game's `GetPositionWithinWindow` logged `{"x":0,"y":0}`.
- `panel.ts` `hudRoot`: the topmost panel of the HUD, found once by climbing from the draft panel.
- `panel.ts` `kept`: panels found from the HUD root are kept because searching the whole HUD every tick costs the game time; a missing one is looked for again, since the game builds parts of the HUD after the draft script loads.
- `panel.ts` `offsetTo`: an unplaced panel reports offsets near the float limit, so anything at 1e7 or above counts as not laid out and gives null.
- `panel.ts` `uiScale`: screen px per layout px.
- `panel.ts` `relPos`: layout px measured from the draft panel; null until the game has sized the panel.
- `panel.ts` `absPos`: screen px, summed up to the topmost panel.
- `panel.ts` `place`: a box the panel already has is not set again.

## src/draft/pip-find.ts

- `pip-find.ts` `pushKids`: pushes children so they come off the stack in order.
- `pip-find.ts` `walkHud`: walks the whole HUD less the mod's own panel for every panel with id `abilities`, and for `slot_signature_N` panels with pips that sit under none of them.
- `pip-find.ts` `pipSlots`: the HUD holds more than one `abilities` panel and a second `slot_signature_N` set with no pips, so only one with an `AbilityUpgradePips` child counts. The walk costs 0.2 to 0.9 s, so it runs once per match; slots gone invalid are looked up under their own parents.
- `pip-find.ts` `pipStates`: indexed ability * 3 + tier - 1; `canUnlock` is not "buyable" (it was seen on 2:2 while 2:1 was not bought), so only `canAffordUpgrade` counts.
- `pip-find.ts` `readPips`: each point bought since the last read gets an `SBH ability` line and a token on the end of the match's pick order.
- `pip-find.ts` `costLabel`: the cost label sits a few levels down inside a pill.

## src/draft/pip-marks.ts

- `pip-marks.ts` `AP`: the game's ability point colour (apCurrencyColor); the constant after it is the game's off-black for a marked pill.
- `pip-marks.ts` `PIP_STYLE`: an off-white edge, a glow outside it and a third larger than the game's pill; these do not depend on the fill, which the game's own "can upgrade" look painted over.
- `pip-marks.ts` `UPGRADE_CLS`: the classes the game puts on a buyable pill; logged on each mark so the report counts the marks the game agreed with.
- `pip-marks.ts` `placeOver`: when the game's pill is not found, the mod's pill goes over its third of the pip column.
- `pip-marks.ts` `flashOf`: the game's `.upgradeReadyFlash` child fills a buyable pill with a pulsing light green over its fill and edge, so it is hidden on a marked pill.
- `pip-marks.ts` `stylePill`: the fill is set first and its refusal sends the mark to an overlay; each extra is set on its own so one the game refuses does not cost the others, and its name goes into `refused`.
- `pip-marks.ts` `pointRate`: null when the hero's model has no ability points; asked once per length of the plan, each planned point going on the end of the picks as if bought.
- `pip-marks.ts` `diag`: per pip not marked, how far the search got: slot, pip column, pill, a spare panel of the mod, and both places.
- `pip-marks.ts` `markOne`: keeps the mark from the last pass when the pill and its look have not changed.
- `pip-marks.ts` `markPips`: uses the hero's most common high-elo order where the data carries one, else the model's marking; with the mod's panels missing nothing is marked but the plan is still logged. `retry` counts passes with pips not all found.
- `pip-marks.ts` `pipTrack`: runs 4 times a second; with points owed the pills are read and marks redone when a pill changed, and with none owed they are read only while the draft panel is up.
- `pip-marks.ts` `watchPips`: a new round clears the marks.

## src/draft/pips.ts

- `pips.ts` `PipState`: buyable means the `canAffordUpgrade` class.
- `pips.ts` `PILL_COST`: what the three tiers of an ability cost, in ability points.
- `pips.ts` `planStart`: the points to plan with are those handed out by this round less those spent, and at least the dearest pill shown buyable.
- `pips.ts` `pipPlan`: marks every pill the round's points buy. The budget is points handed out less points bought, not what the order has spent, because the order carries a point between rounds and that point would go unmarked.
- `pips.ts` `AP_SUMS`: the points Street Brawl has handed out by the end of each round.
- `pips.ts` `roundsOfOrder`: a pill's round is the first whose summed points cover it; null unless every one of the 12 pills is there once.
- `pips.ts` `orderPlan`: walks the order by round, then cost, then slot, and stops at the first pill that does not fit.

## src/draft/plates.ts

- `plates.ts` `CARD_BOX`: layout px of the three cards at 1920x1080, used until the game has sized them.
- `plates.ts` `CIRCLE`: the card's circle inside its 400 px box is 350 px across and centred, measured on a recording.
- `plates.ts` `REROLL_H`: the re-roll plate is taller than a card's because players missed the call at card height.
- `plates.ts` `SLOT_W`: the widest a plate's slot may be; slots as wide as 800 px lay over each other and no plate got a hover.
- `plates.ts` `REROLL_SLOT`: hover slot 4 is the RE-ROLL THIS SET plate; the cards are 1 to 3.
- `plates.ts` `ROW_H`: one hover box row in layout px, for 18 px text.
- `plates.ts` `lostPanels`: panels go missing after a game update that renames the draft panel or a broken install; then nothing is drawn but the call is still worked out and logged.
- `plates.ts` `layout`: a slot is as wide as the distance between cards, wide enough for an imbue cell and never over a neighbour's slot; the re-roll call shows with the third card, like the plates.
- `plates.ts` `drawPlate`: plate, ring and veil come when that card's reveal ends and ease in through sb_helper.css; the bonus cell is net of the owned item the card uses up; glow and take plate wear the card's category colour.
- `plates.ts` `draw`: the imbue cell drops the ability name when two plates would touch.
- `plates.ts` `showTip`: the re-roll plate's box shows only on a called re-roll; the box widens up to 640 px because bonus rows are longer than the 300 px the other rows fit in.
- `plates.ts` `pollHover`: in some matches no plate mouse event fired, so each tick the plates are also asked for their hover style and the mouse position is tested against their boxes.
- `plates.ts` `logPlates`: logged once per draft, 300 ms after the plates are drawn; the report counts the plates placed from it.

## src/draft/reroll.ts

- `reroll.ts` `MAX_ACTIVES`: a fifth active item is penalised in a re-rolled card's score, as it is for the set's own cards.
- `reroll.ts` `drawValue`: the re-roll scale leaves out the synergy, counter and upgrade parts and keeps base, the rules' move and the enhanced bonus of an enhanced slot.
- `reroll.ts` `freshDraw`: odds come from the game's draw table (data/draw-rules.json through draw.ts), not from guessed chances; `set` is 0 to 2 and `best` is on the re-roll scale.
- `reroll.ts` `REROLL_CHANCE`: a re-roll is called when over half of re-rolls bring a better best card and the expected gain beats keeping it.

## src/draft/rule.ts

- `rule.ts` `CLOSE_CALL`: with no re-roll called, a second card within this much of the first is marked as well.
- `rule.ts` `unsure`: counts cards that matched no item.
- `rule.ts` `startDraft`: `dealt` carries the engine's scores of a set dealt for the re-roll box, which then gets no advice and no re-roll numbers of its own.
- `rule.ts` `rankedOf`: prefers the same item in the same enhanced state, else the same item.
- `rule.ts` `moveRows`: each setting row replaces the engine row it names or stands alone, and the matches the win rate rests on go under the win row; returns the sum in hundredths.
- `rule.ts` `rowTexts`: a part at nothing is left out; a part with no number (NaN) prints its label alone.
- `rule.ts` `addBonus`: the score stays the rows' sum so the hover box still adds up to it.
- `rule.ts` `fitShares`: shares of `buildFit`; null without a model or picks.
- `rule.ts` `finishPlate`: an unread bonus counts as an average until the player hovers the picture, so the plate gets a note asking for the hover.
- `rule.ts` `poolValue`: the scale of the engine's re-roll gain: no synergy, counter or upgrade part, with the bonus and the moved rows' cents in.
- `rule.ts` `shrunkRate`: the plain card shrinks toward its item's prior (WIN_PRIOR_MATCHES), the enhanced-only row toward the item's own shrunk rate on the hero (ENHANCED_PRIOR_MATCHES), so 150 matches count for what 150 can say; null when the hero has no enhanced rows.
- `rule.ts` `enhancedBeats`: the tier term alone had a plain card one tier up beat every enhanced card (enhanced Radiant Regeneration on Victor wins 54.6% of 6217, plain Indomitable 53.8%). An enhanced copy that wins more scores above by the gap, 10 per win-rate point in ten.
- `rule.ts` `bestOf`: the engine's order breaks a tie in plate score.
- `rule.ts` `drawCall`: the re-roll note is put before the other notes, after a close call, because the hover box shows 15 lines and cuts the last ones.
- `rule.ts` `markTake`: slot 0 means none; with an unread card, only a card above what the unread one could be is taken.
- `rule.ts` `ruleCall`: no re-roll call is made on a set with an unread card or on a dealt set.

## src/draft/scoring.ts

- `scoring.ts` `POPULARITY_WEIGHT`: the engine's 1.0 lets pick rate outweigh win rate; 0.2 agreed best with the calls made over one played match.
- `scoring.ts` `UNBACKED_SHARE`: popularity counts in full only when wins or the kit back it, so a universal pick that wins at average does not rank high.
- `scoring.ts` `BUILD_FIT_WEIGHT`: the three cards' build-fit shares sum to 1, times this; the model already learns what players pick, so a larger weight counts popularity twice.
- `scoring.ts` `withPopularity`: for the report's replays of builds with other weights; a `share` of 0 turns the unbacked rule off, and `fit` defaults to the earliest builds' weight.
- `scoring.ts` `popularityLack`: sqrt(popularity) times the part nothing backs; it uses the shrunk win rate so a handful of matches backs nothing.
- `scoring.ts` `WIN_PRIOR_MATCHES`: matches of prior belief behind an item's win rate on a hero, so an item rarely played there reads as it does elsewhere.
- `scoring.ts` `ENHANCED_PRIOR_MATCHES`: the same prior for an enhanced-only row, toward the item's own shrunk rate on the hero.
- `scoring.ts` `WinRow`: `below` is (rate - mean) x 10 under the mean, else 0, because the engine scales the lift by pick share, which hides an item few take because it is poor; `delta` is `below` minus the engine's win term.
- `scoring.ts` `winTable`: the mean is weighted by matches; the pooled enhanced rows are the only all-hero rows the data carries.
- `scoring.ts` `Scoring`: the training scripts try settings; the mod ships one.
- `scoring.ts` `SHIPPED_SCORING`: the shipped setting, taken from data/merge.json.
- `scoring.ts` `ItemValueFile`: data/item-value.json: item ids, and per hero one value per id in hundredths of a win-rate point (null: no value); empty when the shipped setting does not use it.
- `scoring.ts` `PAIR_PRIOR_MATCHES`: matches of prior belief behind the pair row's rate of holding both items, pulled toward the card's own rate.
- `scoring.ts` `rowValues`: rows other than tier at multiplier 1, so with nothing owned a card scores tier plus each row times `Scoring.rows`.

## src/draft/shipped.ts

- `shipped.ts` `CLASS_NAMES`: every item class name an owned slot may carry, in the data's order; the data itself is packed by scripts/slim.ts.
- `shipped.ts` `imbueFor`: null when the card is not an imbue item or the hero has no rows.

## src/draft/slots.ts

- `slots.ts` `SlotRead`: `i` is the grid slot 0 to 14; `cls` is the table class found on #modIconContainer; `type` is weapon, vitality or spirit; `tier` is 1 to 5, 0 when the label did not read.
- `slots.ts` `localized`: the result of `$.Localize('{s:mod_name}', icon)`, '' when empty.
- `slots.ts` `route`: pick is a card picked this match; class is one candidate; localize is the icon's own name; tooltip is a name seen in a tooltip, sell popup or quickbuy row.
- `slots.ts` `candidatesOf`: the same class (or no class), and the same type, tier and active flag where they read.
- `slots.ts` `nameSlots`: slots sharing a candidate list are named together since the owned ids have no order; picked cards are tried first because a pick is owned for sure, then names seen in a tooltip, sell popup or quickbuy row.
- `slots.ts` `roundOf`: `ROUND 2` gives 2; 0 when it does not read.
- `slots.ts` `choiceOf`: `CHOICE 2 OF 3` gives 2; 0 when it does not read.
- `slots.ts` `rerollsOf`: `1 Re-Roll Remaining` gives 1, a depleted panel 0, and null when neither reads.

## src/draft/state.ts

- `state.ts` `state`: a reload of the script starts it afresh; what must outlive a reload is kept in attributes on the HUD's root (hud.ts).
- `state.ts` `PipMark`: either the game's pill restyled (`style`) or one of the mod's pills drawn over its place (`overlay`); `cls` holds the game's "can buy" classes last seen.
- `state.ts` `lastKey`: the three card names joined by `|`; '' while not all three are named.
- `state.ts` `revealOn`: per card, when it landed; the game keeps `reveal` on a card for about 300 ms only, and 0 means the card is away.
- `state.ts` `sawAway`: a card of this set was seen away, so the set is being dealt and its plates come as its cards land.
- `state.ts` `spentKey`: the set a pick or a dismiss was seen on; it is never advised again.
- `state.ts` `stale`: per card, already picked or dismissed when its names appeared.
- `state.ts` `hovered`: 1 to 3 a card's plate, 4 the re-roll plate, 0 none.
- `state.ts` `job`: the draft whose points are still owed; its marks follow the pills after the draft panel closes.

## src/draft/step.ts

- `step.ts` `REVEAL_MS`: the game's DraftOptionRevealDuration; a plate fades in this long after its card takes `reveal`, so cards finish at about 0.6, 1.0 and 1.4 s, rare and legendary later by their anticipation.
- `step.ts` `REVEAL_WAIT_MS`: a set whose cards were never seen away shows its plates this long after the third card landed.
- `step.ts` `CARD_CLS`: the card classes watched; each change is logged as `SBH card` with the ms since the names changed.
- `step.ts` `warm`: builds a new hero's engine input, letters and imbue list before the first draft needs them; the letters come from the fitted table, since no letter table is shipped.
- `step.ts` `newNames`: fires for a new set, a re-roll or the cards going; old plates go at once because a re-roll swaps the names under them, and the new set counts its landings from here.
- `step.ts` `watchPicks`: a card already gone when its names came does not spend the set.
- `step.ts` `namedSlots`: a match's first draft starts from nothing, because the stored names and picks belong to the last match.
- `step.ts` `callOn`: a slot with no name does not stop the call; the line under the cards says which slot is not named.
- `step.ts` `advise`: on the first draft since the script loaded, a round past 1 means the game was restarted or the HUD reloaded mid-match.
- `step.ts` `showSet`: names must hold one more tick because the game may set the three labels a frame apart. Plates come when the third card lands; only a set never seen away waits, so no plate sits on an old card.

## src/draft/tiers.ts

- `tiers.ts` `HERO_GRADE_TENTHS`: tenths of a hero's ranked items at which each letter ends: S the top 10%, A the next 20%, B 40%, C 20%, D the rest.
- `tiers.ts` `heroGradeAt`: `r` is 1 for the best of `n`.
- `tiers.ts` `HERO_INPUTS`: the context inputs that are the same for a hero and item in every draft: win rate, pick rate, hero fit, tier, unbacked popularity.
- `tiers.ts` `heroTiersOf`: ranked by H, the hero and item part of the model score, ties by id; an item the table lacks gets `-`. Cached per hero and table.
- `tiers.ts` `bucketRows`: three rows in hundredths that sum to the model score exactly; Extra's inputs count from 0 so a plain card has none, and Base takes the rounding gap so the box adds up to the plate.

## src/draft/types.ts

- `types.ts` `BonusRead`: the game gives the bonus item with the pick, in place of an owned item the card is built from; `name` is '' when the item is a picture only.
- `types.ts` `rerolls`: null when the label did not read.
- `types.ts` `seq`: this match's picks in order, items and ability points; absent means no build fit.
- `types.ts` `grade`: the item's letter on the hero played (`heroTiersOf`); `-` when the table lacks the item, `?` with no table or match. `general` is the all-hero letter, logged as `grades`.
- `types.ts` `bonusCounted`: false when the owned item a bonus replaces has no name, so the bonus is not counted; `bonus` itself is net of the owned items the card uses up.
- `types.ts` `sign`: one of SIGNS, or `?` on a scored card with no model score.
- `types.ts` `nums`: the rows unrounded, in points, as the fitted table reads them; absent on an unscored card.
- `types.ts` `ROW_KEYS`: the keys of `Plate.nums`; their order is the fitted table's input order.
- `types.ts` `tie`: the slot of a second card within CLOSE_CALL of the take; 0 when none.
- `types.ts` `gain`: null with no re-roll left or an unread card; `best` is null with no fitted table or no deal.
- `types.ts` `setAt`: the round's set a choice is in, 0 to 2.

## src/imbue/sb_helper_imbue.js

- `sb_helper_imbue.js` `tick`: the script of the imbue picker popup; it fills the suggested ability's option in the game's ability point colour, reading the suggestions from the HUD attribute the draft script leaves. Every popup is logged, suggested or not.

## src/layout/sb_helper.css

- `sb_helper.css` `#SbHelperMenu`: colours are the game's own (citadel_base_styles.css, citadel_item_draft_option.css): off-black #10130D, off-white #FFEFD7, courage #EC9719, fortitude #7BBA1D, spirit #CE90FF, legendary gold #FFD277, rare #b6ffe3, ability points #d8b8ff; fonts oracle (VALVEOracle) and block (VALVEPulp).
- `sb_helper.css` `#SbhTip.SbhOn`: an id rule beats a class rule; without this rule the tip and the line stayed collapsed in a played match.
- `sb_helper.css` `.SbhSlot.SbhOn`: the fade runs each time a panel is shown, as the game's own courageAnimateIn: 0.3 s ease-in.
- `sb_helper.css` `SbhTagGroove`: the grooved tag of the game's rare and legendary indicators (TagGroove1), on the advised plate.
- `sb_helper.css` `.SbhGlow`: a solid ring in the category's colour with that colour's light around it, because the light alone was too easy to miss.
- `sb_helper.css` `.SbhPlate.SbhTake`: filled with its card's colour with dark text, because a dark plate with a thin coloured edge was hard to tell from the other two.

## src/names/sb_helper_names.js

- `sb_helper_names.js` `tick`: a tooltip counts again each time it opens, because the draft script empties the store when a match starts; while `sbh_ask` is set the item tooltip stays unseen so the draft script can read a bonus name from it.
