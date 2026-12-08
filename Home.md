# Deadlock Street Brawl Helper wiki

The mod (branch `main`):

- [Mod Install](Mod-Install): the zip, the two ways to install it, how to check it loaded
- [Mod How It Works](Mod-How-It-Works): what is in the vpk, one draft step by step, owned items, the build
- [Mod What A Script Can Read](Mod-What-A-Script-Can-Read): the HUD reads that work, the ones that don't, what crashed the game
- [Mod Confirmed In Game](Mod-Confirmed-In-Game): what has been seen in a match and what has only been built
- [Street Brawl Advisor](Street-Brawl-Advisor): the mode's rules, the card scoring function, the re-roll maths (the mod runs the same engine)
- [Tier List](Tier-List): how heroes and items are graded S, A, B or C
- [Data Pipeline](Data-Pipeline): what `fetch-data` downloads, the analytics window, rate limits

## Electron app (old)

The app that reads the draft from the screen and draws an overlay. It lives on the `electron-app` branch.

- [Screen Reader](Screen-Reader): how cards, tiers, labels, portraits and your picks are recognised
- [Name Reader](Name-Reader): how card names, the hero name and the re-roll count are read (Windows OCR), tooltips, numbers
- [Advice latency](Advice-Latency): how fast the plates appear against the old app in the OBS footage, and how it is measured
- [Overlay](Overlay): screen capture, the recogniser worker, and the always-on-top window
- [Windows App](Windows-App): the packaged app, its overlay, test mode, developing from WSL
- [Development](Development): code layout, scripts, checks

Most of the app's pages started in the [deadlock-optimal-build-finder](https://github.com/Gidntsquia/deadlock-optimal-build-finder/wiki)
wiki, which this repo was split out of. They were rewritten against this repo's code, so the weights, counts
and accuracy figures here are the ones this repo uses.
