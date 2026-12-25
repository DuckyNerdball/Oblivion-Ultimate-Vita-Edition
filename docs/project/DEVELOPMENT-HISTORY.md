> [!NOTE]
> **Historical snapshot — December 15, 2026.** The text and release references below describe the project at that date. For current downloads and installation instructions, return to the [project homepage](../../README.md) or [all releases](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases).

<div align="center">

# THE ELDER SCROLLS IV: OBLIVION
### ULTIMATE VITA EDITION

*Bringing Cyrodiil to PlayStation Vita.*

![Platform](https://img.shields.io/badge/Platform-PS_Vita-244b80?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-ARMv7-7d633d?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Pre--Alpha-b58b49?style=for-the-badge)
![Hardware milestone](https://img.shields.io/badge/Hardware_milestone-p589-39734d?style=for-the-badge)
[![Public release](https://img.shields.io/badge/Public_release-v0.0.2-244b80?style=for-the-badge)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.2)

[![Historical release v0.0.2](https://img.shields.io/badge/HISTORICAL_RELEASE-v0.0.2-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.2)

**v0.0.2 — Unstable Pre-Alpha (p589) · December 15, 2026 (historical)**

*Original PC game files required. Read the [installation guide](../../INSTALLATION.md) before downloading.*

[All releases](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases)

[Gameplay video](#gameplay-demonstration) · [About](#about) · [Development status](#development-status) · [Screenshots](#screenshots) · [Devlog](#development-log) · [Benchmarks](../technical/BENCHMARK_RESULTS.md) · [Roadmap](#roadmap) · [Credits](#credits) · [Report a bug](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml)

</div>

---

## Latest public release — December 15, 2026

### Play in your preferred language

The same v0.0.2 VPK supports **English, French, German, Italian and Spanish**. Select your preferred language in the original game's Steam Properties, let Steam finish downloading the language files, then run Windows Preparation Tool V3. It detects the installed language automatically.

English, French and Italian have been tested on physical Vita hardware; German and Spanish have been tested in Vita3K. Italian shader preparation required one retry. Voice availability depends on the original PC game files.

**[Step-by-step multilingual installation guide](../../INSTALLATION.md#installing-oblivion-in-your-preferred-language)** — includes instructions for changing the language of an existing installation without deleting your backups.

**v0.0.2 Pre-Alpha (p589) — OUT NOW! 🐇**

The new candidate brings adaptive merged lighting highlights, native GXM improvements, buffered plugin reads, memory safeguards, Windows Preparation Tool V3 and five-language support. The Achievement Journal has 660 definitions, 481 with implemented triggers; native system trophies remain experimental and off by default.

Physical OLED and Slim clean installs passed, including persistent shader preparation. French and Italian installations were tested on physical hardware (Italian required one shader-preparation retry); German and Spanish were tested in Vita3K only. The OLED scripted tour finished all 31 segments, but did not validate actual arrest/combat. The Slim scripted tour froze after theft; a subsequent manual theft, arrest, fight with three guards and surrender completed without reproducing the freeze. Save compatibility was checked on hardware in both upgrade and rollback directions; settings and achievement migration were checked in the emulator only.

At 50% render scale, adaptive merged highlights reduced measured frame times by 2.6–6.0 ms in selected diagnostic scenes. These are scene-specific observations, not a whole-game speedup or a visual-equivalence certification. Crowded scenes and visible characters remain major performance challenges.

Read the [release notes](RELEASE-NOTES.md), [known issues](../guides/KNOWN-ISSUES.md), [upgrade and rollback guide](../guides/UPGRADE-AND-ROLLBACK.md) and [LGPL source and relinking guide](../../LGPL-SOURCES-AND-RELINKING.md). [Download v0.0.2](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.2). The previous v0.0.1 remains available for rollback.

## Development update — December 14, 2026 (evening)

**STEP286 — from running Oblivion to making real gameplay smoother. 🐇**

p546 completed a 53-segment physical OLED benchmark without failed save loads. Ordinary gameplay at Rindir's Staffs exposed much heavier rendering and NPC costs, especially during guard combat. The latest internal work through p569 targets redundant lighting passes, repeated character geometry copies, NPC update spikes, crime-alarm processing, file access and unnecessary water simulation.

Five-language support (English, German, French, Spanish and Italian) is in development alongside an expanded Achievement Journal: 660 definitions, 481 with implemented triggers, many still awaiting individual validation. Optional native Vita trophies remain experimental.

**[Read the new development log — what changed, why it matters and what still needs testing](../devlogs/2026-12-14-step286-engine-progress.md).** At the time of this historical update, p555–p569 improvements had not yet been performance-validated on physical Vita and v0.0.1 was the public release.

## Earlier development update — December 14, 2026

**STEP286 — native GXM running on physical PS Vita OLED! 🐇**

Today's experimental p530 and public p513 hardware tests completed 107/107 benchmark segments across three sessions, with no failed save loads reported. Selected p530 A/B tests show up to 39.6% higher FPS with the combined STEP286 optimizations enabled (Rindir's Staffs, 50% internal render scale). This is not a whole-game improvement or a gain from GXM alone. The separate p513-to-p530 ceiling comparison also shows promising scene-specific gains; Glenroy is excluded from speedup claims because its workloads differ substantially.

**[Read the physical hardware benchmark report](../technical/BENCHMARK_RESULTS.md)** for FPS, frame times, settings, limitations and the next optimization priorities. p530 was a private experimental build; v0.0.1 was the public release at the time.

## Previous public release — December 13, 2026

**p513 — v0.0.1 is OUT NOW! Clean installations successfully tested on physical PS Vita Slim and OLED. 🐇**

<div align="center">
  <a href="https://youtu.be/78SwY0XnNrE"><img src="https://i.ytimg.com/vi/78SwY0XnNrE/hqdefault.jpg" width="850" alt="Latest p513 physical PS Vita video"></a>
  <p><strong><a href="https://youtu.be/78SwY0XnNrE">▶ Watch the new 38-minute video</a></strong></p>
  <p><em>p513 · December 13, 2026 · Physical PS Vita · Native ARMv7</em></p>
</div>

After roughly two weeks of development, I completed the original tutorial on a clean PS Vita Slim installation without a crash, including the Orc character creation, electric staff encounter, Emperor's scripted fights, class selection, sewer exit and fast travel in Cyrodiil. All ten official add-ons were activated. Dawn Patrol and Free at Last achievements unlocked.

Optional shader preparation completed all 114 programs on real hardware; after restarting, the cached programs were available almost immediately. Character models and the Emperor's hair rendered correctly. The separate Vita3K regression suite completed 33/33 segments without failed loads or engine allocation failures. Emulator results are not physical FPS measurements.

**v0.0.1 — Unstable Pre-Alpha (p513):** [Public release and downloads](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.1).

**OLED validation — December 13, 2026:** I also performed a clean installation on my physical PS Vita OLED using the Windows preparation tool, my original Steam GOTY Deluxe files and the released p513 VPK. Installation and gameplay worked successfully, as on the Slim. The complete tutorial milestone above refers to the Slim session; no separate OLED performance benchmark or full tutorial completion is claimed.

**Recommended first-launch procedure (tested on both Slim and OLED):** Press Square in the main menu, wait for shader preparation to finish, fully close and relaunch the game, then select New Game or Continue. Both New Game and loading existing saves worked after restarting. Playing immediately after shader preparation without restarting has not been separately tested. See the [installation guide](../../INSTALLATION.md).

- [Installation and compatibility guide](../../INSTALLATION.md)
- [Latest video](https://youtu.be/78SwY0XnNrE)

Expect inconsistent FPS, slow loading, occasional missing dialogue audio, graphical defects and possible crashes or save issues. The entire game and DLC questlines have not been validated. Save often, in multiple slots.

This is my personal hobby project alongside nursing school. Feedback is welcome, but there is no promise of support, fixes, future updates or a schedule. The next planned technical experiment is STEP286: a separate Direct GXM rendering backend, preserving vitaGL as a reference.

**Have fun, enjoy the chaos, and save often. Seriously, save often!**

### 🐛 Found a bug or something weird?

[![Report a bug or glitch](https://img.shields.io/badge/Report_a_bug_or_glitch-GitHub_Issues-b58b49?style=for-the-badge)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml)

Graphical glitches, crashes, slowdowns, audio problems, installation issues and gameplay bugs are all welcome — even the funny ones lol.

- [Report a bug or glitch](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml)
- [Browse existing reports](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues)

**Never used GitHub before? Here's how to report a bug:**

1. Sign in to GitHub (a free GitHub account is required to post).
2. Open the **[Issues tab](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues)** at the top of this repository and check whether someone has already reported the same problem.
3. Click the green **New issue** button and choose **Bug report or glitch**, or [open the report form directly](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml).
4. Enter a short title, select your issue category and Vita model, enter your build number and describe what happened.
5. Optionally drag screenshots or logs into the attachment text box, or paste a video link.
6. Click **Create** (or **Submit new issue**, depending on the interface). Your report will appear publicly under Issues.

If an existing report describes your problem, add your own hardware details and observations in a comment instead of opening a duplicate.

Please include your Vita model, port build, original PC game edition and what happened. Screenshots, videos and relevant logs are particularly useful. Review logs and crash dumps for private information before sharing, and do not upload original game files.

This is still my personal hobby project. Reports are appreciated, but replies, fixes and future updates are not guaranteed. Thanks for trying it! ❤️🐇

### v0.0.1 — Physical PS Vita hardware gallery

Original photographs from the developer, showing the p513 milestone on physical hardware.

<table>
  <tr>
    <td width="50%"><img src="../images/v0.0.1/vita%20menu%20screen%20with%20cover.png" width="100%" alt="Oblivion on physical PS Vita"><br><em>Oblivion on physical PS Vita</em></td>
    <td width="50%"><img src="../images/v0.0.1/my%202%20ps%20vita.png" width="100%" alt="Both PS Vita consoles"><br><em>Both PS Vita consoles</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="../images/v0.0.1/vita%20ultimate%20menu.png" width="100%" alt="Ultimate Vita Edition main menu"><br><em>Ultimate Vita Edition main menu</em></td>
    <td width="50%"><img src="../images/v0.0.1/the%20screen%20livearea.png" width="100%" alt="LiveArea"><br><em>LiveArea</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="../images/v0.0.1/live%20area%20bagground.png" width="100%" alt="LiveArea background"><br><em>LiveArea background</em></td>
    <td width="50%"><img src="../images/v0.0.1/live%20area%20bagground%20-%20Copy.png" width="100%" alt="LiveArea — additional photograph"><br><em>LiveArea — additional photograph</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="../images/v0.0.1/menu%20loading%20screen.png" width="100%" alt="Loading screen"><br><em>Loading screen</em></td>
    <td width="50%"><img src="../images/v0.0.1/goblin%20fight.png" width="100%" alt="Goblin combat"><br><em>Goblin combat</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="../images/v0.0.1/goblin%20fight%20-%20Copy.png" width="100%" alt="Goblin combat — additional photograph"><br><em>Goblin combat — additional photograph</em></td>
    <td width="50%"><img src="../images/v0.0.1/lockpick%20system.png" width="100%" alt="Lockpicking"><br><em>Lockpicking</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="../images/v0.0.1/lockpick%20system%20-%20Copy.png" width="100%" alt="Lockpicking — additional photograph"><br><em>Lockpicking — additional photograph</em></td>
    <td width="50%"><img src="../images/v0.0.1/orc%20inventory.png" width="100%" alt="Orc inventory"><br><em>Orc inventory</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="../images/v0.0.1/entering%20cyrodill.png" width="100%" alt="Entering Cyrodiil"><br><em>Entering Cyrodiil</em></td>
    <td width="50%"><img src="../images/v0.0.1/entering%20cyrodill%20brigde.png" width="100%" alt="Cyrodiil bridge"><br><em>Cyrodiil bridge</em></td>
  </tr>
</table>

## Previous development update — December 11, 2026

**24 minutes of real open-world gameplay on PS Vita — still cooking! 🐇**

<div align="center">
  <a href="https://www.youtube.com/watch?v=zq_s2DnM7wE"><img src="https://i.ytimg.com/vi/zq_s2DnM7wE/hqdefault.jpg?v=20261213" width="850" alt="Real photograph of Oblivion Ultimate Vita Edition build p446 on a physical PS Vita OLED"></a>
  <p><strong><a href="https://www.youtube.com/watch?v=zq_s2DnM7wE">▶ Watch the new 24-minute gameplay video with live commentary</a></strong></p>
  <p><em>p366 · December 11, 2026 · Physical PS Vita · Native ARMv7 · Pre-alpha</em></p>
  <p><sub>The updated thumbnail is a genuine photograph of build p446 running on my physical PS Vita OLED, not AI-generated artwork. The video itself shows the earlier p366 build recorded directly on physical PS Vita hardware.</sub></p>
</div>

This time I finally had a proper phone stand and could play with both hands while explaining the port, its features and the development process. Rather than another scripted benchmark, this is ordinary gameplay.

The session includes Imperial City exploration, arrest and prison escape, combat with guards, NPC interactions, save loading, entering and leaving Rindir's Staffs, and fast travel to Frostcrag Spire and Cheydinhal. I observed around 30 FPS for much of my visit to Frostcrag Spire. Performance still varies considerably by location, camera direction and activity.

This is the original 2006 Oblivion running natively on the handheld, not remote play, cloud streaming or the cancelled PSP game.

### Physical hardware progress — STEP281–283

Dedicated rendering and dynamic buffer snapshots have now been tested together on physical hardware. Selected workload-matched results from p358 (session 51):

| Scene | Immediate rendering | Render thread + buffer copy | Frame-time reduction |
| --- | ---: | ---: | ---: |
| Dungeon02 | 13.5 FPS (74.3 ms) | 23.0 FPS (43.4 ms) | 42% |
| Glenroy encounter | 7.4 FPS (134.8 ms) | 11.6 FPS (86.4 ms) | 36% |

These measurements used 50% internal scene scale, ARM 444 MHz and GPU 222 MHz. They are scene-specific, not whole-game or native-resolution performance. Session 51 subsequently crashed during a cell transition.

**p366 — historical hardware-tested milestone**

| Physical hardware test | Result |
| --- | --- |
| Memory stress (session 52) | 17/17 real door transitions completed, no failed save loads or crash |
| Shader-stall regression (session 54) | 5/5 door transitions and measurement segments completed while deliberately compiling a problematic shader |
| Previously crashing exterior transition | Completed in both sessions 52 and 54; still takes roughly 46–47 seconds |
| Ordinary gameplay (session 55) | Nearly 24 minutes of exploration, combat, save loading and fast travel; ended in a memory-related crash |

Recent engine changes include dedicated render-thread scheduling, dynamic buffer copying, background NPC budgeting, faster archive decompression with libdeflate, early texture uploads during loading, and improved memory reclamation during cell transitions. Shader-worker priority and affinity changes allowed gameplay to continue during the deliberately triggered long-running shader compilation; the shader itself remains unresolved.

### STEP284 — in active development

The extended gameplay session exposed a FaceGen allocation failure at the heap limit, as well as intermittent flashing colours during physics interactions in Rindir's Staffs. These are now specific regression targets rather than hypothetical issues.

Development builds through **p371** include work on:

- An Xbox 360-inspired runtime memory budget, emergency allocation reserve and safer FaceGen loading.
- A smaller FaceGen morph-data cache, while retaining higher-resolution character and face textures.
- CPU/GPU-aware adaptive resolution and bilinear scene upscaling.
- Degraded-rendering fallback shaders for compatible geometry when original shaders fail.
- Support for previously missing signed V8U8 texture uploads.
- Render-core reservation and improved thread scheduling.

These newer changes are **not yet validated on physical Vita**. Visual corruption has also been observed in a Vita3K regression, and its exact cause is still being investigated. Further geometry, draw submission, GPU state management, high-level NPC processing, multicore and loading optimizations are underway.

The target is stable 30 FPS first-person gameplay with improved image quality, not merely higher benchmark scores at the lowest possible resolution. There is still no public playable release or announced release date.

## Previous development update — December 10, 2026

**Engine optimization and multicore rendering — still cooking! 🐇**

Development is currently focused on making Oblivion more playable on real PS Vita hardware. At this milestone, hardware-tested build **p338** completed all 21 benchmark segments with no failed save loads in session 47.

A dedicated rendering thread has delivered promising improvements in selected, workload-matched tests:

| Physical PS Vita — p338 | Immediate rendering | Dedicated render thread |
| --- | ---: | ---: |
| Dungeon02 | 13.4 FPS | 20.6 FPS (+54%) |
| Glenroy | 7.3 FPS | 9.6 FPS (+32%) |

Dungeon02 recorded approximately 35% lower frame time. Tests used 50% internal rendering scale, ARM 444 MHz and GPU 222 MHz. Market District and stationary outdoor first-person tests showed no meaningful improvement from the render thread, so these gains are not representative of the whole game.

The next development iteration is still in progress, focusing on improved multicore utilization, reduced buffer synchronization and redundant graphics commands, background NPC processing, faster loading and archive decompression, and memory management. New optimizations are not yet performance-validated on physical Vita.

The primary goal remains stable 30 FPS first-person gameplay on physical PS Vita while preserving the original Oblivion experience.

This historical update focused on internal engine work. Earlier physical hardware gameplay videos remain available:

- [p205 — 16-minute gameplay demonstration](https://youtu.be/1tHxiUh2XLw)
- [p141 — four-minute gameplay demonstration](https://youtu.be/2H7E8WosEIA)

## Previous development update — December 9, 2026

**All ten official DLCs, an in-game Achievement Journal and exclusive Ultimate Vita Edition challenges!**

The latest development candidate, **p265**, is now running on my physical PS Vita. This is a big step towards making Ultimate Vita Edition more than a straightforward port of the original game.

### What's new in p265

| Feature | Current status |
| --- | --- |
| Official DLC | All ten add-ons loaded in Vita3K; DLC quest notifications observed on physical Vita |
| Installed Content | New in-game pause-menu entry, confirmed on physical Vita |
| Achievement Journal | Accessible from the main menu and in-game pause menu; pause-menu entry confirmed on hardware |
| Achievement catalog | 361 definitions, with many gameplay triggers still under development |
| Achievement tracking | Up to three tracked challenges, optional HUD tracker; interface needs refinement |
| Achievement rewards | Optional items and small permanent character bonuses; persistence and usability still being validated |
| Projectile magic | Flare, frost and shock hit a target in the new Vita3K test; hardware validation pending |
| LiveArea | New application icon confirmed on physical Vita; background and launch presentation still unfinished |

### A new reason to explore Cyrodiil

The planned achievement catalog includes:

- **50 original Oblivion achievements**
- **10 original Shivering Isles achievements**
- **300 exclusive Ultimate Vita Edition challenges** — 170 Bronze, 100 Silver and 30 Gold
- **1 Platinum: Keeping the Gates Open**

The exclusive challenges cover combat, magic, exploration, stealth, trading, crafting and some deliberately silly activities. Think stealing a vase during a specific evening time window, fighting in the Arena without armor or eating an unreasonable amount of cheese.

The journal is designed to show progress, track selected challenges and preview optional rewards. Rewards range from ordinary supplies, scrolls and humorous items to carefully limited bonuses such as +5 Magicka at a major milestone. The intent is to preserve Oblivion's original balance.

**Work in progress:** only 41 of the 300 exclusive challenges currently have implemented tracking rules, some of which are approximate. Nine of the ten Shivering Isles achievement requirements still need implementation or verification. The full catalog and Platinum are not yet obtainable. The journal's appearance, tracking and reward claiming are being refined. Native Vita trophies remain a separate feasibility goal.

### All official DLCs

Shivering Isles, Knights of the Nine, Horse Armor, The Orrery, Wizard's Tower, Thieves Den, Vile Lair, Mehrunes' Razor, Spell Tomes and Fighter's Stronghold are recognized in the current development configuration. Individual DLC gameplay and save compatibility still require extensive testing.

### Physical Vita performance and stability

The preceding **p253** hardware benchmark (session 34) completed all 28 measurement segments without an observed crash. Nine short segments did not meet the minimum frame-count requirement.

| Physical PS Vita — p253 | Average FPS |
| --- | ---: |
| Imperial Sewers, stationary | 29.5 |
| Imperial Sewers, water simulation every two frames | 30.0 |
| Cyrodiil exterior, stationary | 26.4 |
| Cyrodiil exterior, walking | 17.9 |
| Cyrodiil arrival | 24.2 |
| Dungeon02, standard lighting | 8.1 |
| Dungeon02, experimental specular disabled | 16.0 |

ARM 444 MHz / GPU 222 MHz; most scenes used 50% internal rendering scale. Differences in scene workload prevent treating the Dungeon02 results as a controlled speedup. These are scene-specific measurements, not whole-game or native-resolution FPS.

p265 has passed a manual physical Vita gameplay check. Its controlled hardware benchmark is currently pending results. Performance feels broadly similar so far, and longer loading times are being investigated. Major engine optimization remains a priority, particularly draw submission, batching, loading, multicore scheduling and ARM NEON. Multicore and NEON optimization work is not yet implemented in p265.

The existing media below remains labeled with its original build. New footage will be shared when available. No public release date has been announced.

### Previous benchmark milestone — p229 (December 8, 2026)

**30 FPS in the Imperial Sewers and 27 FPS outdoors on physical PS Vita!**

Build **p229** was our hardware-validated development baseline. All 16 segments of the controlled benchmark completed, with no observed crashes during the session.

| Physical PS Vita benchmark | Average FPS |
| --- | ---: |
| Imperial Sewers (four stationary water tests) | 30.0 |
| Cyrodiil exterior, stationary | 27.0 |
| Cyrodiil exterior, walking | 18.0 |
| Cyrodiil arrival | 23.6 |
| Dungeon02, standard lighting | 9.3 |
| Dungeon02, experimental specular disabled | 14.3 |
| Mythic Dawn encounter | 8.5 |

These are measured results from session 32 on physical hardware (ARM 444 MHz, GPU 222 MHz), not emulator FPS. Most segments ran at 50% internal rendering scale with a 30 FPS cap. They do not represent native-resolution or whole-game performance.

Asynchronous logging improved the stationary exterior A/B result from 21.9 to 27.0 FPS, while the experimental specular-disabled Dungeon02 test reduced draw calls from 831 to 290. The new packed shader cache also works on hardware.

I have additionally explored Imperial City in an earlier p215 hardware session, including shops, NPC interactions, combat, crime and imprisonment. Several gameplay issues remain under investigation.

## Gameplay demonstration

**Latest video: [p513 — 38-minute physical Vita demonstration](https://youtu.be/78SwY0XnNrE).** See the December 13 update above. The p366 video remains available in the December 11 update.

### Previous gameplay video — p205

<div align="center">
  <a href="https://youtu.be/1tHxiUh2XLw"><img src="https://i.ytimg.com/vi/1tHxiUh2XLw/hqdefault.jpg?v=20261213" width="850" alt="Real photograph of build p446 on physical PS Vita OLED"></a>
  <p><sub>The updated thumbnail is a genuine photograph of build p446 on my physical PS Vita OLED. The video shows earlier p205 native gameplay recorded on physical hardware.</sub></p>
  <p><strong><a href="https://youtu.be/1tHxiUh2XLw">▶ Watch the 16-minute p205 gameplay video</a></strong></p>
  <p><em>p205 · December 8, 2026 · Live commentary · Pre-alpha</em></p>
</div>

I saw around 15–20 FPS in some interiors and up to 24 FPS outside. Heavy scripted fights and spells can still cause severe slowdowns and temporary gray screens. Performance is what I'm working on now. The camera framing isn't perfect in some sections, but the outdoor gameplay is clearer towards the end.

### Previous gameplay video — p141

<div align="center">
  <a href="https://youtu.be/2H7E8WosEIA"><img src="https://i.ytimg.com/vi/2H7E8WosEIA/hqdefault.jpg?v=20261213" width="640" alt="Real photograph of build p446 on physical PS Vita OLED"></a>
  <p><sub>The updated thumbnail is a genuine photograph of build p446 on my physical PS Vita OLED. The video shows earlier p141 gameplay recorded directly on physical hardware.</sub></p>
  <p><strong><a href="https://youtu.be/2H7E8WosEIA">▶ Watch the four-minute physical PS Vita gameplay demonstration on YouTube</a></strong></p>
  <p><em>p141 · PS Vita OLED · December 6, 2026 · Experimental pre-alpha</em></p>
</div>

Recorded directly from physical hardware, demonstrating an earlier build of the native ARMv7 port rather than emulation or remote play. Rendering defects, variable performance and Save/Load instability were unresolved in this historical milestone.

[Read the accompanying hardware development log](../devlogs/2026-12-06-p141.md).

## About

Oblivion – Ultimate Vita Edition is an unofficial fan project aiming to bring the original 2006 release of *The Elder Scrolls IV: Oblivion* to the PlayStation Vita through a native ARMv7 engine implementation.

The goal is to preserve the original game experience while adapting its engine, rendering, audio and memory management to the Vita's hardware.

This is my first game porting project, which I work on alongside nursing school. Development is ongoing, and there is no release date yet.

## Development status

**Current public hardware-tested build: p589 (v0.0.2). English clean installations on OLED and Slim, French and Italian installations on physical Vita, German and Spanish in Vita3K. Manual guard combat and save compatibility tested; see the release notes for limitations.**

**Pre-alpha — not yet a complete playable game.**

The reconstructed original Oblivion engine now runs natively on physical PS Vita. The historical hardware-validated baseline, **p229**, builds on the p205 breakthrough of reaching Cyrodiil through the sewer exit. Controlled hardware tests now demonstrate 30 FPS in the stationary sewer scene and 27 FPS in a stationary exterior scene. Texture corruption has been substantially resolved in tested scenes. Loading an existing exterior save has also worked on my Vita. p366 further demonstrates fast travel between distant locations, combat, crime and imprisonment, and repeatable shop transitions. Sustained memory safety, graphical correctness, stable performance, spell effects and reliable save/load remain priorities.

### Physical hardware milestones

| Build | Result |
| --- | --- |
| v067 (earlier native prototype) | Character creation, prison movement and approximately 31–40 FPS in a limited scene |
| p133 (reconstructed engine) | Existing save loaded in under 30 seconds; original NPC voices demonstrated |
| p141 (reconstructed engine) | New Game, improved perceived input responsiveness, scripted prison sequence; approximately 2.7–22.7 FPS in photographed scenes |
| p190 | Major texture corruption fix validated on physical hardware |
| p205 | Sewer exit and outdoor movement, combat and magic demonstrated; approximately 14–15 FPS in photographed exterior scenes |
| p215 | Extended Imperial City gameplay, including NPC interaction, crime and imprisonment; gameplay defects remain |
| p229 | 16/16 hardware benchmark segments completed; 30 FPS in stationary sewer tests, 27 FPS stationary exterior, 18 FPS exterior walking |
| p243 | 16/16 hardware benchmark segments completed; controller and gameplay regression testing |
| p253 | 28/28 segments completed, no observed crash; nine short measurement segments |
| p265 | Manual hardware gameplay confirmed; DLC quest notifications, Achievements and Installed Content pause-menu entries |
| p338 | 21 hardware benchmark segments completed; dedicated rendering thread improved Dungeon02 from 13.4 to 20.6 FPS and Glenroy from 7.3 to 9.6 FPS in matched tests |
| p351 | 43/43 hardware benchmark segments; render thread + buffer copy improved selected scenes; manual gameplay exposed severe shader-related stalls |
| p358 | Matched Dungeon02 and Glenroy gains with render thread + buffer copy; cell-transition crash exposed memory exhaustion |
| p366 | 17/17 memory-stress transitions and 5/5 shader-stall transitions completed; nearly 24 minutes of real open-world gameplay, ending in a FaceGen memory-related crash |

The earlier prototype and reconstructed engine are different implementations, and these results are not controlled comparisons. The p141 test recorded ARM 444 MHz and GPU 222 MHz, with no explicit performance profile enabled. Four-core access was previously demonstrated with CapUnlocker; full utilization is not yet established.

### Current progress

- [x] Reconstructed engine startup and interactive gameplay on physical PS Vita
- [x] Character creation and FaceGen
- [x] Original prison geometry and textures; major corruption issue resolved in tested scenes
- [x] Grounded player movement and collision
- [x] Original music and NPC voice playback
- [x] HUD, menus and scripted prison dialogue
- [x] Loading an existing Cyrodiil save on physical hardware
- [x] Fast travel to Frostcrag Spire and Cheydinhal demonstrated on physical hardware
- [x] Repeated authentic interior/exterior door transitions demonstrated on physical hardware
- [ ] Reliable Save/Load across interiors and exteriors
- [ ] Sustained gameplay without memory-related crashes
- [ ] Correct environmental and character lighting/materials
- [ ] Stable performance in NPC-heavy scenes
- [x] Tutorial route through sewer exit and outdoor combat demonstrated on physical hardware
- [x] Controlled stationary sewer benchmark at 30 FPS on physical hardware
- [ ] Stable 30 FPS throughout the tutorial
- [ ] Full exterior world streaming

Several implemented systems are still partial. Emulator results and physical hardware results are tracked separately.

## Screenshots

*The photos below document earlier milestones. For the latest footage, watch the [p513 video](https://youtu.be/78SwY0XnNrE).*

### Physical PS Vita — p205 · December 8, 2026

I finally got to walk around Cyrodiil on my own Vita! These are five real photos from that hardware test, not AI artwork or emulator captures. The fog and reduced rendering detail are part of the current experimental build. There's still a lot of work to do on performance, but getting outside and being able to explore, jump and fight enemies is a huge step forward for me.

<div align="center">
  <img src="../screenshots/IMG_0144.jpeg" width="850" alt="Cyrodiil shoreline running on a physical PS Vita OLED">
  <p><em>Cyrodiil on my Vita — p205, December 8, 2026</em></p>
</div>

<table>
  <tr>
    <td width="50%"><img src="../screenshots/IMG_0145.jpeg" width="100%" alt="p205 outdoor gameplay photograph"><br><em>Exploring the shoreline</em></td>
    <td width="50%"><img src="../screenshots/IMG_0146.jpeg" width="100%" alt="p205 physical Vita outdoor gameplay photograph"><br><em>Outdoor gameplay</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="../screenshots/IMG_0147.jpeg" width="100%" alt="p205 physical Vita vegetation and terrain"><br><em>Exploring Cyrodiil</em></td>
    <td width="50%"><img src="../screenshots/IMG_0148.jpeg" width="100%" alt="p205 physical Vita outdoor rendering"><br><em>Exterior rendering test</em></td>
  </tr>
</table>

[Read the p205 development update](../devlogs/2026-12-08-p205.md).

### Physical PS Vita — p141 · December 6, 2026

Photographs from the real PS Vita OLED hardware test, not Vita3K. These show experimental gameplay, including unresolved rendering defects. FPS overlays are scene-specific observations, not a whole-game benchmark.

<div align="center">
  <img src="../screenshots/physical-vita-05.jpg" width="850" alt="p141 physical PS Vita gameplay photograph 5">
  <p><em>Imperial Prison — p141 · physical hardware</em></p>
</div>

<table>
  <tr>
    <td width="50%"><img src="../screenshots/physical-vita-01.jpg" width="100%" alt="p141 physical PS Vita test photograph 1"><br><em>Hardware test · 01</em></td>
    <td width="50%"><img src="../screenshots/physical-vita-02.jpg" width="100%" alt="p141 physical PS Vita test photograph 2"><br><em>Hardware test · 02</em></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="../screenshots/physical-vita-03.jpg" width="100%" alt="p141 physical PS Vita test photograph 3"><br><em>Hardware test · 03</em></td>
    <td width="50%"><img src="../screenshots/physical-vita-04.jpg" width="100%" alt="p141 physical PS Vita test photograph 4"><br><em>Hardware test · 04</em></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="../screenshots/physical-vita-06.jpg" width="100%" alt="p141 physical PS Vita test photograph 6"><br><em>Hardware test · 06</em></td>
    <td width="50%"><img src="../screenshots/physical-vita-07.jpg" width="100%" alt="p141 physical PS Vita test photograph 7"><br><em>Hardware test · 07</em></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="../screenshots/physical-vita-08.jpg" width="100%" alt="p141 physical PS Vita test photograph 8"><br><em>Hardware test · 08</em></td>
    <td width="50%"><img src="../screenshots/physical-vita-09.jpg" width="100%" alt="p141 physical PS Vita test photograph 9"><br><em>Hardware test · 09</em></td>
  </tr>
</table>

[Read the full p141 hardware development log](../devlogs/2026-12-06-p141.md).

### Historical prototype — Vita3K

Development captures from **Vita3K (PC emulator)**, collected December 5, 2026. Window titles are retained for transparency. Displayed emulator FPS must not be interpreted as physical Vita performance.

<div align="center">
  <img src="../screenshots/main-menu-v068.webp" width="850" alt="Oblivion main menu in v068 on Vita3K">
  <p><em>Main menu — v068 · Vita3K</em></p>
</div>

<table>
  <tr>
    <td width="50%"><img src="../screenshots/facegen-v068.webp" width="100%" alt="FaceGen slider stress test"><br><strong>FaceGen slider stress test</strong><br><em>v068 · Vita3K</em></td>
    <td width="50%"><img src="../screenshots/prison-gate-v066.webp" width="100%" alt="Gate interaction and Redguard dialogue"><br><strong>Gate interaction and Redguard dialogue</strong><br><em>v066 · Vita3K</em></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="../screenshots/character-menu-v066.webp" width="100%" alt="Character attributes and menu tabs"><br><strong>Character attributes and menu tabs</strong><br><em>v066 · Vita3K</em></td>
    <td width="50%"><img src="../screenshots/prison-dialogue-smoke-test.webp" width="100%" alt="Breton dialogue and HUD"><br><strong>Breton dialogue and HUD</strong><br><em>Smoke test · Vita3K</em></td>
  </tr>
</table>

The exaggerated FaceGen preview demonstrates slider deformation at an extreme setting. These are work-in-progress captures, not final visuals. v068 is shown in these historical emulator captures; v067 was the earlier prototype hardware milestone.

## Development log

- **14 December 2026 — p546–p569 / STEP286 (evening):** [engine optimization, real gameplay profiling, loading, five-language development and achievements](../devlogs/2026-12-14-step286-engine-progress.md). Physical p546 measurements are distinguished from newer experimental changes.

- **14 December 2026 — p530 / STEP286:** [physical OLED benchmark results](../technical/BENCHMARK_RESULTS.md), native GXM validated and preliminary performance comparisons with p513.

- **13 December 2026 — p513 / STEP285-R:** [38-minute video](https://youtu.be/78SwY0XnNrE), clean Slim tutorial completed, shader cache persistence demonstrated, public pre-alpha released and clean OLED installation successfully tested.

- **11 December 2026 — p366 / STEP284:** [24-minute real gameplay video](https://www.youtube.com/watch?v=zq_s2DnM7wE), repeated-door memory stress and shader-stall regressions; new work on sustained memory safety, FaceGen, rendering quality and engine optimization.

- **10 December 2026 — p338:** physical hardware benchmark, dedicated render-thread gains in selected scenes, and ongoing engine optimization. See the latest development update above.

- **9 December 2026 — p265:** official DLC activation, Achievement Journal and optional rewards, new pause-menu entries, LiveArea icon and improved projectile-magic tests. See the latest development update above.
- **9 December 2026 — p253:** 28-segment physical hardware benchmark completed without an observed crash; further rendering and gameplay diagnostics.

- **8 December 2026 — p229:** hardware benchmark milestone (16/16 segments), asynchronous logging, packed shader cache and experimental lighting optimization. See the latest development update above.

- [8 December 2026 — p205: Cyrodiil on physical PS Vita](../devlogs/2026-12-08-p205.md): outdoor gameplay breakthrough and performance roadmap.

- [6 December 2026 — p141 physical hardware milestone](../devlogs/2026-12-06-p141.md): gameplay, detailed FPS observations, Save/Load crashes and rendering issues.

## Technical direction

The earlier native prototype used VitaSDK, vitaGL/GXM, C++, Rust-based asset processing and Jolt Physics. That working v067 baseline is preserved.

The active development track adapts the reconstructed original Oblivion engine from [Viblivion](https://github.com/new-coke/viblivion) and [TES4Decomp](https://github.com/SurDno/tes4decomp-public) to native ARMv7, using a Vita-specific vitaGL/GXM graphics backend, shader translation and persistent shader caching. Original PC game data is used locally.

Independent optimization work includes vertex/index processing, memory copies, GPU buffer management, native GXM profiling and optional fourth-core support. Candidate improvements require validation before being treated as physical hardware gains.

## Roadmap

| Milestone | Status |
| --- | --- |
| Native hardware proof of concept | Achieved (v067) |
| Loading stability and hardware profiling | In development |
| Reconstructed engine running on physical hardware | Achieved (p133/p141; experimental) |
| Original audio and scripted dialogue | Demonstrated; further validation needed |
| Save/Load and rendering correctness | In development |
| Complete Imperial Prison sequence | Route demonstrated on hardware; further regression testing needed |
| Playable tutorial through the sewer exit | Route demonstrated; performance and stability work ongoing |
| First exterior gameplay in Cyrodiil | Demonstrated (p205) |
| Improved analog movement and menu controls | Emulator-tested analog changes; hardware validation and menu fixes pending |
| Official DLC support | All ten add-ons loaded in Vita3K; quest notifications observed on hardware; full gameplay validation pending |
| Ultimate Vita Edition achievements | Development catalogue: 660 definitions, 481 implemented triggers, 179 pending; individual validation ongoing (not yet released) |
| Achievement Journal and rewards | Pause-menu access confirmed on hardware; progress, tracking, claiming and persistence refinement ongoing |
| Native Vita trophies | Experimental 110-definition pack; optional plugin integration, physical validation and multiple-set feasibility pending |
| Professional LiveArea and startup presentation | Icon confirmed on hardware; background, splash and music unfinished |
| Open-world gameplay and fast travel | Demonstrated on p366; sustained memory safety and broader world streaming remain under development |
| Visual quality | Higher-resolution face textures, adaptive resolution, upscaling and shader fallback in development; hardware validation pending |
| Engine performance and loading | Dedicated render thread and buffer-copy gains demonstrated; geometry, GPU state, multicore, NEON, AI and loading optimization ongoing |
| Five-language support | English, German, French, Spanish and Italian development fixtures; emulator regression and physical validation pending; not yet released |
| Full original game | Long-term goal |

Following the planned unstable proof-of-concept preview, the first playable alpha milestone is intended to cover the original opening, character creation, Imperial Prison and the tutorial through the sewer exit into Cyrodiil. This is a target, not a release commitment.

## Downloads and installation

The p589 unstable pre-alpha is publicly available from [GitHub Releases](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.2). Read the [installation and compatibility guide](../../INSTALLATION.md) before installing. English Steam GOTY Deluxe was tested on both Vita models; French and Italian installations were tested on physical Vita, German and Spanish in Vita3K. Original game files are required. [Previous release v0.0.1](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.1) remains available.

### Community installation video

[![Watch the community installation tutorial on YouTube](https://i.ytimg.com/vi/Qo_b254JDtw/hqdefault.jpg)](https://youtu.be/Qo_b254JDtw)

**[Watch the community installation guide on YouTube](https://youtu.be/Qo_b254JDtw)**

A huge thank you to [**ALEX IS A DEAD MAN** (@ALEX-IS-DEAD-MAN)](https://www.youtube.com/@ALEX-IS-DEAD-MAN) for taking the time to make such a detailed, professional installation guide for our PS Vita community! Full video credit goes to Alex, the creator of this independent community tutorial. Alex also mentions in his video that he originally reported the Windows preparation tool issue ([GitHub issue #1](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/1)), which helped us identify a missing-drive handling problem. Thank you for the early feedback as well! For current requirements and downloads, please refer to our [official installation guide](../../INSTALLATION.md) and GitHub releases.

## Credits

This Vita adaptation stands on the shoulders of existing community work. All credit for the upstream Oblivion decompilation belongs to TES4Decomp and its contributors.

- **Bethesda Game Studios** — the original *The Elder Scrolls IV: Oblivion*.
- **[SurDno / TES4Decomp](https://github.com/SurDno/tes4decomp-public)** and contributors — original engine reconstruction and decompilation.
- **[new-coke / Viblivion](https://github.com/new-coke/viblivion)** and contributors — modern native engine port and major foundation for the Vita adaptation.
- **[VitaSDK](https://vitasdk.org/), [Rinnegatamante / vitaGL](https://github.com/Rinnegatamante/vitaGL), and [Vita3K](https://github.com/Vita3K/Vita3K)** and contributors — toolchain, rendering, debugging and testing infrastructure.
- **[Jorrit Rouwe / Jolt Physics](https://github.com/jrouwe/JoltPhysics)** — physics library used in the earlier prototype.
- **Oblivion Android (HHKK0127; original repository currently unavailable), [NVForever](https://github.com/elpepi21/NVForever-NewVitas), and [j-w-i / OpenSK-Vita](https://github.com/j-w-i/OpenSK-Vita)** — technical references and inspiration, including Vita-native rendering research.
- **[Patrick Rasmussen](https://github.com/patrickrasmussen1996)** — Vita adaptation, project coordination, integration, hardware testing and release management.
- **Anthropic Claude / Claude Code and OpenAI ChatGPT / Codex** — AI-assisted development.
- **[ALEX IS A DEAD MAN](https://www.youtube.com/@ALEX-IS-DEAD-MAN) ([Filebusiness](https://github.com/Filebusiness))** — early community tester, original [Windows Preparation Tool bug reporter](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/1), confirmation of the V2 fix, and creator of the [community installation tutorial](https://youtu.be/Qo_b254JDtw).
- **The PS Vita homebrew and Oblivion communities** — research, feedback, testing and bug reports.

**[Full credits and acknowledgements](CREDITS.md)** · **[Third-party notices and preliminary licensing review](../../THIRD_PARTY_NOTICES.md)**

Thank you to everyone whose work made this experiment possible. If an attribution is missing or inaccurate, please let me know through GitHub Issues. ❤️🐇

This is an unofficial fan project, not an official Bethesda or PlayStation release. Original game assets and trademarks belong to their respective rights holders.

---

<div align="center">

*The road to Cyrodiil begins in a prison cell.*

</div>
