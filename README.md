<div align="center">

# Hi, I'm Naor 👋

**AI-driven product builder · Software Engineering student (13th grade, Practical Engineer track)**

I turn real problems into working products by owning the architecture, the specs and the testing,<br>
and directing AI coding tools to do most of the typing, while I learn to write that code myself.

[![Play SheshBesh 65](https://img.shields.io/badge/▶_Play-SheshBesh_65-2ea44f?style=for-the-badge)](https://sheshbesh65.vercel.app)
[![NA Studio releases](https://img.shields.io/badge/Releases-NA_Studio_Editor-3776AB?style=for-the-badge&logo=github)](https://github.com/NaorAvivi/na-studio-editor-releases)

</div>

---

## 🧭 About Me

I'm a Software Engineering student, learning Python and computer science fundamentals. Outside class I build things that run in the real world: a smartwatch app for my own Shabbat, a live online backgammon game, a physics duel game for a public games portal, published Roblox games, and a desktop video editor that shipped four releases.

I'm upfront about how I work: **AI tools (mostly Claude) write most of my code.** My job is everything around the code: deciding what to build, designing how the pieces fit, writing specifications precise enough to build from, testing on real devices with real users, and refusing to call something done until it actually works. I'm building my own coding skills in parallel, so I can read, question and fix what the AI produces instead of just trusting it.

---

## ⚙️ How I Build (AI-Driven Engineering)

| Step | What I do | Example from my projects |
|---|---|---|
| **1. Find the problem** | Start from a real need, not a tech demo | My watch had no way to show Shabbat times without touching a phone |
| **2. Design the system** | Split it into parts, choose the stack, decide what runs where | Game logic in the browser, matchmaking and sign-in on a serverless backend |
| **3. Write the spec** | Detailed, testable specs and phase-by-phase prompts, with rules the AI must not break | A 13-part phased spec for Snow Wars: one approved phase at a time, no invented prices |
| **4. Direct the build** | Guide the AI one phase at a time, review the output, push back when it's wrong | Rejecting a feature that worked in a test but confused older players |
| **5. Test in the real world** | Real hardware, real users, edge cases, measurements | Battery-drain test runs on the watch; my father as the first backgammon tester |
| **6. Debug and iterate** | Reproduce, measure, fix the cause, re-test | Turning a dead battery mid-Shabbat into a measured power budget |

**What this gives me:** product intuition, system-level thinking, and a habit of verifying instead of assuming.<br>
**What I'm still building:** fluency in writing and debugging code by hand. See [Currently Learning](#-currently-learning).

---

## 🚀 Featured Projects

### ⌚ Shabbat App for Garmin
![Monkey C](https://img.shields.io/badge/Monkey_C-Connect_IQ-000000?style=flat&logo=garmin&logoColor=white)
![Hebcal API](https://img.shields.io/badge/API-Hebcal-4B8BBE?style=flat)
![Status](https://img.shields.io/badge/status-in_daily_use-2ea44f?style=flat)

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

---

### 🎯 Wobble Duel: Physics Artillery Duel
![JavaScript](https://img.shields.io/badge/JavaScript-Canvas-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat&logo=firebase&logoColor=black)
![CrazyGames](https://img.shields.io/badge/platform-CrazyGames-6842FF?style=flat)
![Status](https://img.shields.io/badge/status-CrazyGames_submission_in_progress-orange?style=flat)

A turn-based rooftop throwing duel in the spirit of Bowmasters, built for the CrazyGames web portal in plain HTML/JS with no game engine.

- **Problem:** Make a quick, funny 1v1 game that's fair online and works within a games portal's rules.
- **Challenge:**
  - The throw physics needed wind, knockback, hit zones (headshots) and obstacles.
  - **Both online players must see the identical round**, so obstacles come from a shared seed and every throw is synced through Firestore.
  - The bot shouldn't feel like a robot: it misses its first shot each round, then corrects its aim shot by shot, like a person.
- **Outcome:**
  - 12 fighters with special abilities, a 20-floor tower mode with bosses, online rooms with friend codes, practice mini-games, daily missions and a shop.
  - The shop follows CrazyGames' rules (loot boxes never cost real money).

---

### 🎲 SheshBesh 65: Online Backgammon
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-Serverless-000000?style=flat&logo=vercel&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=flat&logo=firebase&logoColor=black)
![Status](https://img.shields.io/badge/status-live-2ea44f?style=flat)

**[Play it → sheshbesh65.vercel.app](https://sheshbesh65.vercel.app)** · also submitted to CrazyGames

A complete backgammon game for desktop and phone, with a full rule engine, computer opponents and online play.

- **Problem:** Most backgammon apps are cluttered or childish. I wanted a clean, classic-looking board that older players can use comfortably.
- **Challenge:**
  - **Rule engine:** legal moves with combined dice, doubles, hitting, re-entering from the bar, bearing off.
  - **UX:** tap a checker to see every destination, move stacks as a group, undo until the turn ends.
  - **Online:** sign-in (Google, email, Steam through serverless functions), friend tables by link, quick match, and ranked games with Elo ratings.
- **Real-world testing:** My father tested it and couldn't use the sideways-only phone layout or understand a bare number label. I redesigned it so the board works held upright and sideways, with self-explanatory labels.
- **Judgment call:** Play-money coins that can be wagered look legally close to a casino. **I deferred real-money purchases until after a legal check**, instead of shipping them.
- **Known limitation:** Coins and XP are still written by the client, so they aren't cheat-proof until they move to the server.

---

### 🎮 Roblox Games (3 titles)
![Luau](https://img.shields.io/badge/Luau-Roblox_Studio-00A2FF?style=flat&logo=roblox&logoColor=white)

| Game | What it is | Systems I designed and directed | Status |
|---|---|---|---|
| **BLOX-Z** | Co-op zombie wave survival | Window barricades, wonder weapons, AI teammates that decide when to revive, mobile controls, XP and daily missions, a Season Pass, **purchases that can't be granted twice** | Published |
| **Lane Crew** | Open-world driving | 9 cars, AI traffic on a lane network, near-miss and stunt combos, day/night and weather, touch controls, a security sweep of every imported script for backdoors | Published |
| **Snow Wars** *(with a teammate)* | Team snowball battle | Capture-the-flag, build and dodge mechanics, 4 maps, skins and a shop; built strictly phase by phase from a written spec and test plan | Private test build |

For BLOX-Z I also launched a YouTube Shorts series and used the retention data (how many viewers kept watching past the first seconds) to redesign the openings of later videos.

---

### 🎬 Local AI Video Editor (NA Studio Editor)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-CUDA-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-video-007808?style=flat&logo=ffmpeg&logoColor=white)
![Status](https://img.shields.io/badge/status-on_hold_(deliberate)-lightgrey?style=flat)

A Windows desktop app that turns a raw talking-head clip into a finished short video **fully offline**. It downloads and runs open-source AI models on the user's own GPU.

- **Problem:** Short-form editing is slow and repetitive. Could a free, private, local tool do it?
- **Architecture:**
  - Hebrew speech-to-text, voice cleanup, face tracking and removal of burned-in captions.
  - A local language model (run with llama.cpp) plans the cuts, captions and B-roll.
  - A frame-by-frame quality check **blocks** a render that covers the speaker's face or has frame-timing errors.
- **Shipped:** Four installer releases with signed over-the-air updates and licensing.
- **The decision:** In my tests, the free local model handled only 4 of 13 editing requests correctly, against 12-13 of 13 for paid cloud models. The bottleneck wasn't the engineering, it was the model's judgment. **I put the project on hold on purpose** instead of polishing something that couldn't meet the bar. The code and the full engineering notes are archived.

---

### 🧪 Also Built
- **Short-form video pipeline:** An AI-directed editing toolkit (Remotion and FFmpeg) that I used to deliver sample reels to real creators.
- **Trading-bot research (paper trading only):** Turned a simple ETF bot into a test bench with walk-forward validation and statistical significance checks. Honest result: no reliable edge, so it stays a learning project.

---

## 📚 Currently Learning

- **Python:** core syntax, OOP, writing and reading code without AI
- **CS fundamentals:** data structures, algorithms, complexity
- **Exploring:** Unreal Engine 5, for a first-person zombie shooter I've prototyped in the browser

---

## 🛠️ Tools I Work With

![Claude](https://img.shields.io/badge/Claude-AI_pair_engineer-D97757?style=flat&logo=anthropic&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Luau](https://img.shields.io/badge/Luau-00A2FF?style=flat&logo=roblox&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat&logo=ffmpeg&logoColor=white)

---

<div align="center">

*I don't measure my work in lines typed. I measure it in problems solved and products that hold up when real people use them.*

</div>
