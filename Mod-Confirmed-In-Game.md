# Mod Confirmed In Game

What has been seen working in a real match, and what has only been built. All matches were played on 2026-12-07 (times US Eastern).

## Seen working

| What | Match | What was seen |
| --- | --- | --- |
| Every read in [Mod What A Script Can Read](Mod-What-A-Script-Can-Read) | 11:06, probe 0.2.0, Shiv | 23 drafts, 12 picks, no crash |
| Plates on every draft | 16:06, mod 0.4.0 | 39 of 39 logged drafts gave the same call and scores as the app's engine on the whole data |
| Plates land with the third card | 16:06 | 24 to 78 ms from the third card's reveal to the plates |
| Owned items named | 16:06 | 21 of 21 grid slots |
| Re-roll plate | 16:06 | Shown on 2 drafts, above the re-roll button |
| Hover box | 16:06 | The rows show and add up to the score |
| `Imbue:` cell | 16:06 | Shown on the plate; the 9 match counts and win rates in the report equal `data/imbue.json` |
| Unnamed owned item line | 15:08 | Battle Vest in the grid, three candidates. Advice went on with the other items |

## Built, not yet seen in a match

- The teal fill on the ability points. The game's upgrade flash covered it in the 16:06 match; the fix (the flash is collapsed on a
  marked pip) has not been played.
- The `Bonus` cell and its hover rows on a card with a bonus item.
- A restart in the middle of a match: the plates on the next draft, and owned items named after the reload.
- Naming look-alike owned items from the cards picked this match.
- The teal option in the imbue ability picker.

## Not checked

- Any client language other than English.
- Any HUD size other than 2560x1440 at uiscale 1.33.
