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

## Remove it

In Deadlock Mod Manager, click `Remove` on the mod. By hand, delete the vpk you added.

## When something looks wrong

- A game update can change one of the five layouts the mod patches. If the menu or the draft screen looks broken, remove the mod and
  check the releases page for a newer zip.
- Two mods that patch the same layout can't both win. The mod patches the menu, the draft panel, the item tooltip, the sell popup, the
  quickbuy row and the imbue ability picker.
- A line under the cards that says one owned item is not identified means two or more items share the icon the game shows. Hover that
  item in your item grid (Tab) and the line goes away.
