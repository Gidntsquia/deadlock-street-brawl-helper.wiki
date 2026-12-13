# Mod What A Script Can Read

These are my notes on what a mod's script can see in Deadlock's HUD. They're from a test mod (130 tests and 2,531 logged values in one match on 2026-12-07) and later matches. Sizes are for a 2560x1440 HUD at uiscale 1.33, which is 1920x1080 in layout pixels.

## What 0.5.14 does with these

It uses them to rate your cards, highlight the pick, tell you when to re-roll (with scores that match the cards, new in 0.5.14) and mark your ability points. [Mod How It Works](Mod-How-It-Works) goes through it.

## Reads that work

| Read | Panel path | What was seen |
| --- | --- | --- |
| Own hero | `TopBar` > the player entry with class `LocalPlayer` > `CitadelHeroBadge`, attribute `heroid` | `heroid` 19, label "SHIV". The ids equal deadlock-api.com's hero ids |
| Enemy heroes | `TopBar` > `TeamEnemy` > `PlayersContainer` children > `CitadelHeroBadge`, attribute `heroid` | Four ids, each matching its label |
| Card name | `OptionsContainer` > `DraftOption1..3` > label `ItemName` | The English item name. 33 names over 23 drafts each matched one item, case ignored |
| Card marks | Classes on `DraftOption1..3` | `ModTier<n>`, `isEnhanced`, `isRare`, `isArmor` / `isTech` / `isWeapon`, `selected`, and `hidden` / `anticipation` / `reveal` while a card lands |
| Bonus item on a card | `hasBonus1`, `hasBonus2` on the card, pictures `BonusItem1`, `BonusItem2` | That a bonus is there, and its active mark. No name from the picture; the item tooltip names it while the cursor is on the picture |
| Round | Label `DraftTitle` | `ROUND 2` |
| Choice | Label `CountLabel` | `CHOICE 3 OF 3` |
| Re-roll count | Label `ReRollCount`; class `depleted` on `ReRollPanel` | `1 Re-Roll Remaining` |
| Pick | Class `selected` on the card, plus its `ItemName` | 12 of 12 picks named |
| Owned item grid | `CitadelModsPurchasedPanel#ModPurchasedPanelUniversal` > `#ModIconsContainer` > `CitadelModIcon#ModIcon0..14` > `Panel#modIconContainer` | Classes `hasAbility` (filled), `isTier0` (empty), `isArmor` / `isTech` / `isWeapon`, `isActiveItem`, `isEnhanced`; tier on `TierContainer` > `mod_tier_label.ModTierLevel<n>` |
| Owned item class | The item's own class on `#modIconContainer` | Equals the item's top-level `m_strCSSClass` in `scripts/abilities.vdata`. An item with no class shows `item_passive` |
| Ability pips | `abilities` > `slot_signature_1..4` > `AbilityButton` > `AbilityUpgradePips` > `AbilityUnlock1..3.abilityUpgradeContainer` > `.abilityLevelPip` | 12 containers, cost labels 1, 2, 5; classes `canUnlock`, `hasAbilityUpgrade` (bought), `canAffordUpgrade` |
| Item names shown elsewhere | The item tooltip, the sell popup, a quickbuy row | A script added to those layouts can store the name in a root attribute the draft script reads |

## Reads that don't work

- The shop header ("Infernus's Recommended Mods", heroid 1) shows the wrong hero.
- Cards don't give a script an item id or class name. `itemname`, `abilityname`, `mod_name` and `itemid` are all empty, so the printed name is all there is.
- Item icons in your inventory don't give anything either. I tried 30 attribute names and 33 text fields. Weapon Shielding, Spirit Shielding and Battle Vest all show up as `bulletShield` and only the picture is different, which a script can't check.
- The bonus item on a card is just a picture.
- The shop doesn't mark which items you own. I checked 156 shop panels.

## What the script engine offers

- `$.Msg` writes to `console.log`. `$.Schedule`, `$.CreatePanel`, `$.Localize`, `$.GetContextPanel`, `$.RegisterEventHandler`, `SetPanelEvent`, `SetAttributeString` and `BLoadLayout` work.
- `$.AsyncWebRequest` and `BLoadLayoutAsync` don't exist, so a script can't use the network.
- Scripts from different layouts can't see each other's variables. You can pass values through an attribute on the root panel.
- The scoring code runs in 14 to 33 ms. A 15 MB script takes 672 ms to load.
- The draft script gets reloaded a few times per match (3 in the test match), so save anything important in a panel attribute.
- Card panels get reused between drafts. An attribute set on `DraftOption1` is still there next time.
- The `CitadelItemDraftEnterState` event fires with states 0 to 4.
- Looking for the ability pips the first time means going through about 33,000 panels, which took 1,089 ms once per load.

## Things that crashed the game

- Listening to `CitadelPurchaseModItem` or `CitadelShopModIconClickedInPurchasePanel` crashed the game. The build won't allow those or `SetFocus`.

## Layout facts

- The cards are 400x400 layout px at 334,475 / 760,229 / 1186,475 inside the draft panel.
- While `canAffordUpgrade` is on, `.upgradeReadyFlash` covers the pip. You have to collapse it to see a color set on the pip's container.
- Cards are dealt over about a second. All three are up once the third card loses its `reveal` class.
- If a card is built from an item you own, picking it uses up that item and you get a different one of the same tier in any category. I've seen Spirit Lifesteal turn into Enduring Speed, Extra Spirit into Melee Lifesteal and Compress Cooldown into Battle Vest.

## What it reads

While you play, the mod reads what's already on your screen through the game's HUD. That's your hero, the enemy heroes, the names on the three cards, the round, how many re-rolls you have, the items you own and your ability points. It doesn't read the game's memory or files, and it won't click or pick anything for you.

It doesn't send anything anywhere. Mods like this can't make web requests, so all the item data comes packed inside the mod.

## How it was built

I had [Claude Code](https://claude.com/claude-code) write the code. I came up with how the mod should work, decided what went in and tested it in my own matches. You can see all the changes in the [commit history](https://github.com/Gidntsquia/deadlock-street-brawl-helper/commits/main).

## Is it fair?

You get the same three cards you'd get without it. The mod helps you pick the way good players already pick, and you could learn all of it yourself by playing enough. Street Brawl is mostly a for-fun mode anyway. I like the mod for trying a hero I've never played, since I don't have to know the right items or ability order yet.
