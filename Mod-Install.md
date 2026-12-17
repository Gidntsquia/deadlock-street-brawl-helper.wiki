# Mod Install

Download `sb-helper-<version>.zip` from the newest `mod-v` release on the [releases page](https://github.com/Gidntsquia/deadlock-street-brawl-helper/releases). Inside is one file, `pak06_dir.vpk`. New versions start as pre-releases, so the newest one can sit above the one marked Latest. If the mod doesn't load, try `sb-helper-<version>-plain.zip` from the same release, which is the same mod with readable scripts. The game has to be set to English, because the mod matches items by the names on the cards.

## With Deadlock Mod Manager

1. Close Deadlock.
2. Open [Deadlock Mod Manager](https://deadlockmods.app/), go to `Mods Library` and click `Add Local Mod`.
3. Pick the zip, name it `Street Brawl Helper`, then turn it on in the list.

## By hand

1. Close Deadlock.
2. Unzip `pak06_dir.vpk` into `<Steam library>\steamapps\common\Deadlock\game\citadel\addons`. Make the `addons` folder if you don't have one.
3. If another mod already has `pak06_dir.vpk` there, rename this one to the next free number, like `pak07_dir.vpk`.

If you've never used a mod before, the game also needs to be told to look in `addons`. Deadlock Mod Manager does this for you. The mod itself doesn't touch `gameinfo.gi`.

## Checking that it works

Start Deadlock and look for `SB helper <version> loaded` in the top left of the menu. Then play a Street Brawl match. The ratings show up on your first item pick.

## What you get

- A letter and a sign above each card, with the one to take highlighted.
- A breakdown of the win value when you hover them.
- A gold RE-ROLL THIS SET label when you should re-roll. Hovering it compares your best card to what you can expect from a re-roll. The call follows what strong players kept and re-rolled.
- Marks on the ability points to buy each round.

[Mod How It Works](Mod-How-It-Works) explains these more.

## Removing it

Click `Remove` in Deadlock Mod Manager, or delete the vpk you added.

## If something looks wrong

- A game update can break the menu or the item pick screen. If that happens, remove the mod and check for a newer release.
- It won't get along with other mods that change the same screens (the menu, item picks, item tooltips, selling, quickbuy and the imbue picker).
- Sometimes you'll see a line under the cards saying one of your items couldn't be identified. Some items share an icon, so hover that item in your inventory (Tab) and it'll figure it out.

## More

[Mod About](Mod-About) covers what the mod reads, how it was built and whether it's fair.
