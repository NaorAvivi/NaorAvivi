<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Naor Avivi: AI-driven product builder and systems navigator" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://sheshbesh65.vercel.app"><img alt="Play SheshBesh 65" src="https://img.shields.io/badge/Play-SheshBesh_65-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  &nbsp;
  <a href="https://www.roblox.com/games/133251447989178/BLOX-Z-Zombie-Survival"><img alt="Play BLOX-Z on Roblox" src="https://img.shields.io/badge/Play-BLOX--Z_on_Roblox-e2231a?style=for-the-badge&logo=roblox&logoColor=white"></a>
  &nbsp;
  <a href="#wobble-duel-physics-artillery-duel"><img alt="Wobble Duel: awaiting approval on CrazyGames" src="https://img.shields.io/badge/In_review-Wobble_Duel-d29922?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  &nbsp;
  <a href="https://github.com/NaorAvivi/na-studio-editor-releases"><img alt="NA Studio Editor releases" src="https://img.shields.io/badge/Releases-NA_Studio_Editor-30363d?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

## About Me

I'm a Software Engineering student, learning Python and computer science fundamentals. Outside class I build things that run in the real world: a smartwatch app for my own Shabbat, a live online backgammon game, a cartoon physics duel now in review on CrazyGames, a live Roblox zombie-survival game, and a desktop video editor that shipped four releases.

I'm upfront about how I work: **AI tools (mostly Claude) write most of my code.** My job is everything around the code: deciding what to build, designing how the pieces fit, writing specifications precise enough to build from, testing on real devices with real users, and refusing to call something done until it actually works. I'm building my own coding skills in parallel, so I can read, question and fix what the AI produces instead of just trusting it.

## How I Build

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-dark.svg">
  <img alt="Find the problem, design the system, write the spec, direct the build, test in the real world, debug and iterate" src="assets/workflow-light.svg" width="100%">
</picture>

| Step | In practice |
|---|---|
| **Find the problem** | My watch had no way to show Shabbat times without touching a phone |
| **Design the system** | Game logic in the browser; matchmaking and sign-in on a serverless backend |
| **Write the spec** | A 13-part phased spec for Snow Wars: one approved phase at a time, no invented prices |
| **Direct the build** | Rejecting a layout that worked in a test but confused older players |
| **Test in the real world** | Battery-drain test runs on the watch; my father as the first backgammon tester |
| **Debug & iterate** | Turning a dead battery mid-Shabbat into a measured power budget |

**What this gives me:** product intuition, system-level thinking, and a habit of verifying instead of assuming.<br>
**What I'm still building:** fluency in writing and debugging code by hand. See [Currently Learning](#currently-learning).

## Featured Projects

<p align="center">
<a href="#shabbat-app-for-garmin"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-shabbat-dark.svg"><img alt="Shabbat App: Garmin smartwatch, in use" src="assets/card-shabbat-light.svg" width="49%"></picture></a>
<a href="#wobble-duel-physics-artillery-duel"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-wobble-dark.svg"><img alt="Wobble Duel: browser game, awaiting approval on CrazyGames" src="assets/card-wobble-light.svg" width="49%"></picture></a>
<a href="#sheshbesh-65-online-backgammon"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-sheshbesh-dark.svg"><img alt="SheshBesh 65: web and mobile backgammon, live" src="assets/card-sheshbesh-light.svg" width="49%"></picture></a>
<a href="#roblox-games"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-roblox-dark.svg"><img alt="Roblox Games: BLOX-Z live, 2 more in development" src="assets/card-roblox-light.svg" width="49%"></picture></a>
<a href="#local-ai-video-editor-na-studio-editor"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-nastudio-dark.svg"><img alt="NA Studio Editor: offline AI video editor, on hold by decision" src="assets/card-nastudio-light.svg" width="49%"></picture></a>
<a href="#also-built"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-more-dark.svg"><img alt="More builds: video pipeline and trading research" src="assets/card-more-light.svg" width="49%"></picture></a>
</p>

### Shabbat App for Garmin
![Monkey C](https://img.shields.io/badge/Monkey_C-Connect_IQ-000000?style=flat-square&logo=garmin&logoColor=white)
![Hebcal API](https://img.shields.io/badge/API-Hebcal-4B8BBE?style=flat-square)

A watch app for the Garmin Instinct 2X that shows the time, the weekly Torah portion, and candle-lighting and Havdalah times for the next Shabbat or holiday, with no phone needed during Shabbat.

- **Problem:** On Shabbat I don't use my phone, but I still need to know the times.
- **Challenge:** In the first real test, **the watch's battery died in the middle of Shabbat.** A watch app has very little memory, power and network access, so the design had to change, not just the code.
- **What I did:**
  - Ran controlled battery experiments: same watch, fixed settings, measured drain per hour.
  - Made the seconds display optional and redraw only once a minute when it's off.
  - Replaced repeated requests with **one batched request cached for 15 days**.
  - Dropped GPS in favor of a city setting.
  - Added a startup check that warns when the wrist heart-rate sensor is on, since the app can't switch it off itself.
- **Outcome:** The watch now lasts a full Shabbat.

### Wobble Duel: Physics Artillery Duel
![JavaScript](https://img.shields.io/badge/JavaScript-Canvas-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![CrazyGames](https://img.shields.io/badge/platform-CrazyGames-6842FF?style=flat-square)

**Status: awaiting approval on CrazyGames** (submitted December 1, 2026)

<p align="center"><img alt="Wobble Duel gameplay: aim, a flaming axe special, a headshot" src="assets/shot-wobble.gif" width="88%"></p>

A turn-based rooftop throwing duel in the spirit of Bowmasters, built for the CrazyGames web portal in plain HTML/JS with no game engine. Every fighter, weapon and arena is drawn in code in one cartoon style: ink outlines, simple shading, and faces that react when they're hit.

- **Problem:** Make a quick, funny 1v1 game that's fair online and works within a games portal's rules.
- **Challenge:**
  - The throw physics needed wind, knockback, hit zones (headshots) and obstacles.
  - **Both online players must see the identical round**, so obstacles come from a shared seed and every throw is synced through Firestore.
  - The bot shouldn't feel like a robot: it misses its first shot each round, then corrects its aim shot by shot, like a person.
- **Outcome:**
  - 12 fighters with special abilities, a 20-floor tower mode with bosses, online rooms with friend codes, practice mini-games, daily missions and a shop.
  - The shop follows CrazyGames' rules (loot boxes never cost real money).
  - Before submitting I reviewed it against the portal's quality guidelines at their smallest test sizes (800x450 on phones): every window fits without scrolling, a brand-new player lands straight in a match, and a lone player searching online is moved to a bot match instead of waiting forever.

### SheshBesh 65: Online Backgammon
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-Serverless-000000?style=flat-square&logo=vercel&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)

**Status: live** · **[Play it → sheshbesh65.vercel.app](https://sheshbesh65.vercel.app)**

<p align="center"><a href="https://sheshbesh65.vercel.app"><img alt="SheshBesh 65 board" src="assets/shot-sheshbesh.jpg" width="88%"></a></p>

A complete backgammon game for desktop and phone, with a full rule engine, computer opponents and online play.

- **Problem:** Most backgammon apps are cluttered or childish. I wanted a clean, classic-looking board that older players can use comfortably.
- **Challenge:**
  - **Rule engine:** legal moves with combined dice, doubles, hitting, re-entering from the bar, bearing off.
  - **UX:** tap a checker to see every destination, move stacks as a group, undo until the turn ends.
  - **Online:** sign-in (Google, email, Steam through serverless functions), friend tables by link, quick match, and ranked games with Elo ratings.
- **Real-world testing:** My father tested it and couldn't use the sideways-only phone layout or understand a bare number label. I redesigned it so the board works held upright and sideways, with self-explanatory labels.
- **Judgment call:** Play-money coins that can be wagered look legally close to a casino. **I deferred real-money purchases until after a legal check**, instead of shipping them.
- **Known limitation:** Coins and XP are still written by the client, so they aren't cheat-proof until they move to the server.

### Roblox Games
![Luau](https://img.shields.io/badge/Luau-Roblox_Studio-00A2FF?style=flat-square&logo=roblox&logoColor=white)

**BLOX-Z is live** · **[Play it on Roblox →](https://www.roblox.com/games/133251447989178/BLOX-Z-Zombie-Survival)** · the other two games are still in development.

<p align="center"><a href="https://www.roblox.com/games/133251447989178/BLOX-Z-Zombie-Survival"><img alt="BLOX-Z: Zombie Survival on Roblox" src="assets/shot-bloxz.jpg" width="88%"></a></p>

| Game | What it is | Systems I designed and directed | Status |
|---|---|---|---|
| **[BLOX-Z](https://www.roblox.com/games/133251447989178/BLOX-Z-Zombie-Survival)** | Co-op zombie wave survival | Window barricades, wonder weapons, AI teammates that decide when to revive, mobile controls, XP and daily missions, a Season Pass, **purchases that can't be granted twice** | 🟢 **Live** |
| **Lane Crew** | Open-world driving | 9 cars, AI traffic on a lane network, near-miss and stunt combos, day/night and weather, touch controls, a security sweep of every imported script for backdoors | 🛠️ In development |
| **Snow Wars** *(with a teammate)* | Team snowball battle | Capture-the-flag, build and dodge mechanics, 4 maps, skins and a shop; built strictly phase by phase from a written spec and test plan | 🛠️ In development |

For BLOX-Z I also launched a YouTube Shorts series and used the retention data (how many viewers kept watching past the first seconds) to redesign the openings of later videos.

### Local AI Video Editor (NA Studio Editor)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-CUDA-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-video-007808?style=flat-square&logo=ffmpeg&logoColor=white)

A Windows desktop app that turns a raw talking-head clip into a finished short video **fully offline**. It downloads and runs open-source AI models on the user's own GPU.

- **Problem:** Short-form editing is slow and repetitive. Could a free, private, local tool do it?
- **Architecture:**
  - Hebrew speech-to-text, voice cleanup, face tracking and removal of burned-in captions.
  - A local language model (run with llama.cpp) plans the cuts, captions and B-roll.
  - A frame-by-frame quality check **blocks** a render that covers the speaker's face or has frame-timing errors.
- **Shipped:** Four installer releases with signed over-the-air updates and licensing.
- **The decision:** In my tests, the free local model handled only 4 of 13 editing requests correctly, against 12-13 of 13 for paid cloud models. The bottleneck wasn't the engineering, it was the model's judgment. **I put the project on hold on purpose** instead of polishing something that couldn't meet the bar. The code and the full engineering notes are archived.

### Also Built
- **Short-form video pipeline:** An AI-directed editing toolkit (Remotion and FFmpeg) that I used to deliver sample reels to real creators.
- **Trading-bot research (paper trading only):** Turned a simple ETF bot into a test bench with walk-forward validation and statistical significance checks. Honest result: no reliable edge, so it stays a learning project.

## Currently Learning

- **Python:** core syntax, OOP, writing and reading code without AI
- **CS fundamentals:** data structures, algorithms, complexity
- **Exploring:** Unreal Engine 5, for a first-person zombie shooter I've prototyped in the browser

## Tools I Work With

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tools-dark.svg">
  <img alt="Tools: Claude, Python, JavaScript, Luau, Monkey C, Roblox Studio, Garmin Connect IQ, CrazyGames SDK, Vercel, Firebase, FFmpeg, Remotion, PyTorch, llama.cpp, Whisper" src="assets/tools-light.svg" width="100%">
</picture>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img alt="I don't measure my work in lines typed. I measure it in problems solved and products that hold up when real people use them." src="assets/footer-light.svg" width="100%">
</picture>
