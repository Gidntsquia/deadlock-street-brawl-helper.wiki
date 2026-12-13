# Mod Install

The mod is one file, `pak06_dir.vpk`, inside `sb-helper-<version>.zip`. Get the zip from the newest `mod-v` entry on the
[releases page](https://github.com/Gidntsquia/deadlock-street-brawl-helper/releases). It works on the English client only, since it
matches the card names the game prints.

## With Deadlock Mod Manager

1. Close Deadlock.
2. Open [Deadlock Mod Manager](https://deadlockmods.app/), go to `Mods Library` and click `Add Local Mod`.
3. Pick the zip, name it `Street Brawl Helper`, confirm, then switch it on in the list.

## By hand

1. Close Deadlock.
2. Unzip `pak06_dir.vpk` into `<Steam library>\steamapps\common\Deadlock\game\citadel\addons`. Make the `addons` folder if it isn't there.
3. If the folder already has a `pak06_dir.vpk` from another mod, rename this one to the next free number (`pak07_dir.vpk`, `pak08_dir.vpk`, ...).

The mod doesn't change `gameinfo.gi`. If you've never used a mod before, the game also needs the `addons` search path that every Deadlock
mod needs; Deadlock Mod Manager sets that up for you.

## Check that it loaded

Start Deadlock. The queue screen shows a teal line `SB helper <version> loaded` in the top left corner. Then play a Street Brawl match:
the plates show on the first draft.

## What you get in 0.5.14

- A plate above each card: a tier letter for the item on your hero (`S` to `D`) and a sign for the card's score in this draft
  (`−`, `~`, `+`, `++` or `+++`). The card to take gets a ring and a filled plate.
- Hover a plate for three rows that sum to the card's score: `Base item value`, `Context` and `Extra`.
- A gold `RE-ROLL THIS SET` plate when a re-roll is the better call. Hover it for the best card now, the expected best after a
  re-roll and the gain, on the same scale as the cards (new in 0.5.14).
- Marks on the ability points to buy this round, in the order high-elo players on your hero most often buy them.

[Mod How It Works](Mod-How-It-Works) has the details.

## Remove it

In Deadlock Mod Manager, click `Remove` on the mod. By hand, delete the vpk you added.

## When something looks wrong

- A game update can change one of the five layouts the mod patches. If the menu or the draft screen looks broken, remove the mod and
  check the releases page for a newer zip.
- Two mods that patch the same layout can't both win. The mod patches the menu, the draft panel, the item tooltip, the sell popup, the
  quickbuy row and the imbue ability picker.
- A line under the cards that says one owned item is not identified means two or more items share the icon the game shows. Hover that
  item in your item grid (Tab) and the line goes away.

## What it reads

From the game's HUD the mod reads your hero, the enemy heroes, the three card names, the round, the re-roll count, your owned items and
your ability points. It reads no memory and no game files while you play, and it never clicks or picks for you.

It makes no network call and sends nothing. The game's script engine has no web request for a mod to use, and all the data the mod
needs is packed inside the vpk.

## How it was built

[Claude Code](https://claude.com/claude-code) wrote the code. I designed the mod, tested it in my own matches and decided what it
does. Every change is in the [commit history](https://github.com/Gidntsquia/deadlock-street-brawl-helper/commits/main).

## Fair play

The mod gives you no better cards than the game deals. It helps you choose among the three you were offered the way a skilled player
already does from experience, and anyone can learn the same choices by playing. Street Brawl is a for-fun mode, and the mod is most
useful when you try a hero you've never played and don't know its items or ability order yet.
