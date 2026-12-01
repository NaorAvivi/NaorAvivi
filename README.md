<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Naor Avivi: software engineering student building games, web apps and a smartwatch app" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://sheshbesh65.vercel.app"><img alt="Play SheshBesh 65" src="assets/btn-sheshbesh.svg" height="34"></a>
  &nbsp;
  <a href="https://www.roblox.com/games/133251447989178/BLOX-Z-Zombie-Survival"><img alt="Play BLOX-Z on Roblox" src="assets/btn-bloxz.svg" height="34"></a>
  &nbsp;
  <a href="#wobble-duel"><img alt="Wobble Duel: in review on CrazyGames" src="assets/btn-wobble.svg" height="34"></a>
</p>

## About Me

I'm a Software Engineering student. Outside class I build things that real people use: a watch app I wear every Shabbat, an online backgammon game, a live Roblox game, and a browser game now in review on CrazyGames.

**How I work:** AI coding assistants (mostly Claude) write most of my code, and I say so openly. My part is choosing what to build, designing how it fits together, testing it on real devices and with real users, and not calling it done until it works. In parallel I'm learning to write and debug code myself ([what I'm learning now](#now)).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-dark.svg">
  <img alt="Find the problem, design the system, write the spec, direct the build, test in the real world, debug and iterate" src="assets/workflow-light.svg" width="100%">
</picture>

## Projects

<p align="center">
<a href="#shabbat-app-for-garmin"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-shabbat-dark.svg"><img alt="Shabbat App: Garmin smartwatch, in use" src="assets/card-shabbat-light.svg" width="49%"></picture></a>
<a href="#wobble-duel"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-wobble-dark.svg"><img alt="Wobble Duel: browser game, awaiting approval on CrazyGames" src="assets/card-wobble-light.svg" width="49%"></picture></a>
<a href="#sheshbesh-65"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-sheshbesh-dark.svg"><img alt="SheshBesh 65: web and mobile backgammon, live" src="assets/card-sheshbesh-light.svg" width="49%"></picture></a>
<a href="#roblox-games"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-roblox-dark.svg"><img alt="Roblox Games: BLOX-Z live, 2 more in development" src="assets/card-roblox-light.svg" width="49%"></picture></a>
<a href="#na-studio-editor"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-nastudio-dark.svg"><img alt="NA Studio Editor: offline AI video editor, on hold by decision" src="assets/card-nastudio-light.svg" width="49%"></picture></a>
<a href="#also-built"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-more-dark.svg"><img alt="More builds: video pipeline and trading research" src="assets/card-more-light.svg" width="49%"></picture></a>
</p>

### Shabbat App for Garmin
<img src="assets/pill-inuse.svg" height="24" alt="In use"> &nbsp; Monkey C · Garmin Connect IQ · Hebcal API

A watch app for the Garmin Instinct 2X that I wear every Shabbat. It shows the time, the weekly Torah portion, and when Shabbat or a holiday starts and ends, with no phone.

<p align="center"><a href="https://github.com/NaorAvivi/shabbat-watch-garmin"><img alt="Illustration of the Shabbat screen on the watch" src="assets/shot-shabbat.svg" width="260"></a></p>

- **Hardest part:** my watch can't turn off step counting. It took a long stretch of research and experiments to find a way around it.
- **The battery died in the middle of the first Shabbat.** It emptied about 30% in roughly 12 hours. I traced it to the whole screen being redrawn every second. Now only the seconds are repainted (the dashed box), and the app uses **8-10% for the whole Shabbat**.
- One calendar request fetches two weeks of data, so the watch works through a multi-day holiday with no phone.

**[Write-up and code excerpts →](https://github.com/NaorAvivi/shabbat-watch-garmin)**

### Wobble Duel
<img src="assets/pill-review.svg" height="24" alt="In review"> &nbsp; JavaScript · Canvas 2D (no engine) · Firebase · CrazyGames SDK

A turn-based cartoon throwing duel, submitted to CrazyGames on December 1, 2026. Everything is drawn in code: 12 fighters, 12 weapons and 4 arenas.

<p align="center"><img alt="Wobble Duel gameplay: aim, a flaming axe special, a headshot" src="assets/shot-wobble.gif" width="80%"></p>

- **Both online players must see the same round:** obstacles come from a shared seed and every throw is synced through Firestore.
- The bot misses its first shot each round and corrects shot by shot, so it plays like a person.
- Before submitting I checked it against the portal's requirements down to an 800x450 phone screen.

### SheshBesh 65
<img src="assets/pill-live.svg" height="24" alt="Live"> &nbsp; JavaScript · Vercel serverless · Firebase Auth and Firestore

Backgammon for desktop and phone: a full rule engine, computer opponents, and online play with sign-in, friend tables and ranked games (Elo).

<p align="center"><a href="https://sheshbesh65.vercel.app"><img alt="SheshBesh 65 board" src="assets/shot-sheshbesh.jpg" width="80%"></a></p>

- **Tested with real players:** my father couldn't use the sideways-only phone layout, so I redesigned the board to work held either way.
- **Deliberate choice:** wagering play-money coins looks legally close to a casino, so I held back real-money purchases until a legal check.
- **Known limitation:** coins and XP are still written by the client, so they aren't cheat-proof yet.

**[Play it →](https://sheshbesh65.vercel.app)**

### Roblox Games
<img src="assets/pill-live.svg" height="24" alt="Live"> &nbsp; Luau · Roblox Studio

<p align="center"><a href="https://www.roblox.com/games/133251447989178/BLOX-Z-Zombie-Survival"><img alt="BLOX-Z: Zombie Survival on Roblox" src="assets/shot-bloxz.jpg" width="80%"></a></p>

| Game | What it is | Status |
|---|---|---|
| **[BLOX-Z](https://www.roblox.com/games/133251447989178/BLOX-Z-Zombie-Survival)** | Co-op zombie wave survival with AI teammates, mobile controls, a Season Pass, and purchases that can't be granted twice | <img src="assets/pill-live.svg" height="20" alt="Live"> |
| **Lane Crew** | Open-world driving with AI traffic, stunt combos and weather | <img src="assets/pill-dev.svg" height="20" alt="In development"> |
| **Snow Wars** *(with a teammate)* | Team snowball battle, built phase by phase from a written spec | <img src="assets/pill-dev.svg" height="20" alt="In development"> |

**[Play BLOX-Z →](https://www.roblox.com/games/133251447989178/BLOX-Z-Zombie-Survival)**

### NA Studio Editor
<img src="assets/pill-hold.svg" height="24" alt="On hold"> &nbsp; Python · PyTorch · FFmpeg · llama.cpp · Whisper

A Windows app that edits a raw talking-head clip into a short video **fully offline**, on the user's own GPU. It shipped four installer releases with signed updates.
- **Why it's on hold:** in my tests the free local model handled 4 of 13 editing requests correctly, against 12-13 of 13 for paid cloud models. The limit was the model, not the engineering, so I stopped instead of polishing it.

### Also Built
- **Short-form video pipeline** (Remotion, FFmpeg): an AI-directed editing toolkit I used to make sample reels for real creators.
- **Trading-bot research** (paper trading only): walk-forward validation and significance checks. Honest result: no reliable edge.

## Now

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/now-dark.svg">
  <img alt="Currently learning Python, CS fundamentals and Unreal Engine 5. Stack I've shipped with: JavaScript, Python, Luau, Monkey C, Firebase, Vercel, FFmpeg, Canvas 2D, Roblox Studio, Connect IQ" src="assets/now-light.svg" width="100%">
</picture>
