# Mod About

What the mod reads while you play, how it was built and whether it's fair to use.

## What it reads

While you play, the mod reads what's already on your screen through the game's HUD. That's your hero, the enemy heroes, the names on the three cards, the round, how many re-rolls you have, the items you own and your ability points. It reads no game memory and no game files, and it never clicks or picks.

Mods like this can't make web requests, so all the item data comes packed inside the mod.

[Mod What A Script Can Read](Mod-What-A-Script-Can-Read) has the full list of where each of these comes from.

## How it was built

I had [Claude Code](https://claude.com/claude-code) write the code. I came up with how the mod should work, decided what went in and tested it in my own matches. You can see all the changes in the [commit history](https://github.com/Gidntsquia/deadlock-street-brawl-helper/commits/main).

The build also unpacks each finished vpk and fails if it doesn't match the code in the repo.

## Is it fair?

You get the same three cards you'd get without it. The mod helps you pick the way good players already pick, and you could learn all of it yourself by playing enough. I like the mod for trying a hero I've never played, since I don't have to know the right items or ability order yet.
