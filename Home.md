# Deadlock Street Brawl Helper wiki

## The mod

- [Mod Install](Mod-Install): the zip, the two ways to install it, how to check it loaded
- [Mod How It Works](Mod-How-It-Works): what is in the vpk, one draft step by step, the re-roll, the build
- [Mod About](Mod-About): what the mod reads, how it was built, whether it's fair
- [Mod What A Script Can Read](Mod-What-A-Script-Can-Read): the HUD reads that work, the ones that don't, what crashed the game
- [Mod Confirmed In Game](Mod-Confirmed-In-Game): what has been seen in a match and what has only been built

## Code notes

- [Code Notes src](Code-Notes-src): why the shipped code in `src/` is the way it is
- [Code Notes scripts](Code-Notes-scripts): the same for the build, report and check scripts
- [Code Notes scripts train](Code-Notes-scripts-train): the same for the data and fitting scripts
- [Code Notes tests](Code-Notes-tests): what each test guards

## Old app

The Electron app that read the draft from the screen and drew an overlay. It lives on the `electron-app` branch.

- [Street Brawl Advisor](Street-Brawl-Advisor): the mode's rules, the app's card scoring function, its re-roll maths
- [Tier List](Tier-List): how the app graded heroes and items S, A, B or C
- [Data Pipeline](Data-Pipeline): what `fetch-data` downloads, the analytics window, rate limits
- [Screen Reader](Screen-Reader): how cards, tiers, labels, portraits and your picks are recognised
- [Name Reader](Name-Reader): how card names, the hero name and the re-roll count are read (Windows OCR), tooltips, numbers
- [Advice Latency](Advice-Latency): how fast the plates appear against the old app in the OBS footage
- [Overlay](Overlay): screen capture, the recogniser worker, the always-on-top window
- [Windows App](Windows-App): the packaged app, its overlay, test mode, developing from WSL
- [Development](Development): the app's code layout, scripts, checks
