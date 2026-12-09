# Mod What A Script Can Read

What a Panorama script inside Deadlock's HUD can and cannot read, found with a probe mod (130 tests, 2,531 logged values, one match on
2026-12-07) and the matches after it. Layout sizes are for a 2560x1440 HUD at uiscale 1.33, which is 1920x1080 layout px.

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

- The shop header ("Infernus's Recommended Mods", heroid 1) is the wrong hero.
- A card has no item id, class name or source a script can read. `itemname`, `abilityname`, `mod_name` and `itemid` are all empty. The
  printed name is the only identity.
- An owned icon exposes no attributes, dialog variables, `Data()` keys or image source. 30 attribute names and 33 text fields were tried.
  Items that share `m_strCSSClass` (Weapon Shielding, Spirit Shielding and Battle Vest all show `bulletShield`) differ only in the
  picture, which a script can't compare.
- The bonus item on a card is a picture only.
- The shop marks no item as owned: 156 shop panels, 0 with an owned class.

## What the script engine offers

- `$.Msg` lines reach `console.log`. `$.Schedule`, `$.CreatePanel`, `$.Localize`, `$.GetContextPanel`, `$.RegisterEventHandler`,
  `SetPanelEvent`, `SetAttributeString` and `BLoadLayout` exist. `$.AsyncWebRequest` and `BLoadLayoutAsync` do not, so a script has no
  network access.
- Scripts of different layout includes do not share scope. A root panel attribute is the way to pass a value between them.
- The app's engine, bundled by esbuild, runs in 14 to 33 ms. A 15 MB script loads in 672 ms.
- The draft script is loaded again several times in a match (3 times in the probe match), so anything it must remember goes in a panel
  attribute.
- The card panels are reused from one draft to the next: an attribute set on `DraftOption1` in one draft reads back in the next.
- Event `CitadelItemDraftEnterState` fires with states 0 to 4.
- The first walk of the HUD for the pips covers about 33,000 panels and took 1,089 ms in one tick, once per load.

## Things that crashed the game

- Listening to `CitadelPurchaseModItem` or `CitadelShopModIconClickedInPurchasePanel`. Both crashed the game. The build refuses those
  names and `SetFocus` in the mod's sources.

## Layout facts

- The cards are 400x400 layout px at 334,475 / 760,229 / 1186,475 inside the draft panel.
- The game's `.upgradeReadyFlash` child covers a pip while `canAffordUpgrade` is on. A fill on the pip's container shows only when that
  child is collapsed.
- The game deals the three cards over about a second. The third card's `reveal` class going away is the moment all three are up.
- When a card's item is built from an item you own, the pick uses that item up and the game gives one item of the used-up item's tier,
  of any category, in its place (seen: Spirit Lifesteal to Enduring Speed, Extra Spirit to Melee Lifesteal, Compress Cooldown to Battle Vest).
