<div align="center">

# THE ELDER SCROLLS IV: OBLIVION
### ULTIMATE VITA EDITION

*Bringing Cyrodiil to PlayStation Vita.*

[English](README.md) · [Deutsch](docs/languages/DE.md) · [Français](docs/languages/FR.md) · [Italiano](docs/languages/IT.md) · [Español](docs/languages/ES.md)

[Installation](#downloads-and-installation) · [Gameplay](#gameplay-demonstration) · [Features](#development-status) · [Performance](#performance-on-real-hardware) · [FAQ](docs/guides/FAQ.md) · [Roadmap](#roadmap) · [Devlog](#development-log) · [Credits](#credits)

</div>

> [!WARNING]
> **A legally obtained copy of the original 2006 PC game is required.** Use your own game files (e.g. Steam, GOG or a physical PC copy). The port does not include original game data. See the [installation and compatibility guide](INSTALLATION.md) for tested editions.
>
> Do not request or share original game files, pre-converted game data or unauthorized download links. Such issues and comments will be removed. Official port downloads and legitimate game store links are welcome.

<div align="center">

<img src="docs/images/v0.0.1/vita%20menu%20screen%20with%20cover.png" width="780" alt="Oblivion running on the developer's physical PS Vita, p513">

![Platform](https://img.shields.io/badge/Platform-PS_Vita-244b80?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-ARMv7-7d633d?style=flat-square)
![Status](https://img.shields.io/badge/Status-Pre--Alpha-b58b49?style=flat-square)
[![Public release](https://img.shields.io/badge/Public_release-v0.0.3-244b80?style=flat-square)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.3)

[![Download v0.0.3](https://img.shields.io/badge/DOWNLOAD-v0.0.3-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.3)

**v0.0.3 — Unstable Pre-Alpha (p983) · December 20, 2026**

**📢 Latest Development Update — December 30, 2026**

[**End of December devlog: city terrain, forests and the CPU bottleneck**](docs/devlogs/2026-12-30-end-of-december.md)

*Development only · ~25–38 FPS in tested interiors, dialogue and countryside · Crowds and big fights still ~11–20 FPS · Seven real OLED screenshots · Not a public release.*

</div>

> [!IMPORTANT]
> This is a free, unofficial, experimental port of the original 2006 PC game. You must provide your own original game files. Expect crashes, slow loading and variable performance. Save often in multiple slots.

## About

The original *The Elder Scrolls IV: Oblivion* runs natively on PlayStation Vita through an ARMv7 adaptation of its reconstructed engine. **No streaming, remote play, cloud gaming or Windows executable emulation.** The cancelled PSP prototype and Oblivion Remastered are unrelated and unsupported.

This is my first porting project, and I'm fitting it around nursing school. I want to keep Oblivion feeling like Oblivion, not just get it to launch. Still cooking! 🐇

### My long-term goal

**First milestone: a steady 30 FPS in normal gameplay, including crowds and combat. Further goal: a steady 60 FPS at full resolution, if the Vita can handle it.**

The [end of December update](docs/devlogs/2026-12-30-end-of-december.md) has better city terrain, faster forests and a clearer picture of what's holding up crowds and combat, but these are development results. The public pre-alpha is still unstable. I work on this when I can, so there is no promised release date, support schedule or performance guarantee.

## Latest public release — December 20, 2026

**v0.0.3 (p983) — stability update.** This is still an experimental pre-alpha, not a measured FPS improvement.

| What's new | What it means for players |
| --- | --- |
| Long-session memory fixes | Character bodies and collision shapes no longer accumulate in the fixed paths. |
| Kvatch / Oblivion gate | Fixed the observed GPU shutdown, allocation-related crash and near-zero FPS stall; memory pressure can still occur. |
| Windows Preparation Tool 3.1 | Movies are disabled by default; old generated movies are removed from the prepared destination, not the original PC files. |
| Visual and controls fixes | Jail wall noise, Kvatch blue faces, straight-forward analog movement and menu focus addressed. |
| Shaders | 132 programs, including 2 simplified shaders. |

**Physical hardware:** final p983 completed 56 minutes of demanding OLED free play and the automated Kvatch-to-tower route twice without crashing. The Slim completed approximately 60 minutes from a clean install on RC2; final p983 passed its start-up check. No whole-game stability or performance guarantee.

English Steam GOTY Deluxe was the verified reference; GOG GOTY is community-reported and not independently verified. French and Italian installations were previously physically tested with p589; German and Spanish in Vita3K only.

[Full release notes](docs/project/RELEASE-NOTES.md) · [Real hardware screenshots and devlog](docs/devlogs/2026-12-20-v0.0.3-stability-release.md) · [Known issues](docs/guides/KNOWN-ISSUES.md) · [Upgrade and rollback](docs/guides/UPGRADE-AND-ROLLBACK.md)

## Downloads and installation

**New players: start with these two files from the same release.**

| File | Purpose |
| --- | --- |
| [Vita application (.VPK)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk) | Install the game application with VitaShell. |
| [Windows Preparation Tool 3.1 (.ZIP)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Windows-Preparation-Tool-3.1.zip) | Prepare your own original PC game files for Vita. |

[Checksums](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/SHA256SUMS.txt) · [Technical assets](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.3) · [LGPL source and relinking status](LGPL-SOURCES-AND-RELINKING.md). The technical materials are not needed to install the game.

1. Read the [complete installation and compatibility guide](INSTALLATION.md).
2. Back up saves, settings and achievements; prepare your original game data and transfer it as instructed.
3. Install the VPK and check the required shader compiler on your own console.
4. For a fresh install, press Square in the main menu to prepare the 132 shader programs (2 simplified), wait for completion, close the game and relaunch. This restart is recommended, not established as mandatory.

Updating from v0.0.1 or v0.0.2? Back up first and read the [upgrade guide](docs/guides/UPGRADE-AND-ROLLBACK.md). Install over the old VPK; if you used Tool V3 with movies, rerun Tool 3.1 on the same prepared destination (or use the documented manual cleanup).

### Play in your preferred language

The same VPK supports English, French, German, Italian and Spanish. Choose the language in Steam, let it download the original files, then use Preparation Tool 3.1. Do not mix language archives. See [language installation instructions](INSTALLATION.md#installing-oblivion-in-your-preferred-language). Voice availability depends on your original PC files.

### Community installation video

<div align="center">
<a href="https://youtu.be/Qo_b254JDtw"><img src="https://i.ytimg.com/vi/Qo_b254JDtw/hqdefault.jpg" width="600" alt="Independent installation tutorial by ALEX IS A DEAD MAN"></a>
<p><strong><a href="https://youtu.be/Qo_b254JDtw">Watch the community installation tutorial</a></strong></p>
</div>

Thanks to [**ALEX IS A DEAD MAN**](https://www.youtube.com/@ALEX-IS-DEAD-MAN) for this independent guide and for reporting the original preparation-tool issue ([#1](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/1)). ❤️ For current requirements, follow the written installation guide and current release.

## Gameplay demonstration

<div align="center">
<a href="https://youtu.be/78SwY0XnNrE"><img src="https://i.ytimg.com/vi/78SwY0XnNrE/hqdefault.jpg" width="760" alt="38-minute p513 gameplay video recorded on physical Vita"></a>
<p><strong><a href="https://youtu.be/78SwY0XnNrE">Watch 38 minutes of gameplay on physical PS Vita</a></strong></p>
<p><em>p513 · December 13, 2026 · historical hardware milestone</em></p>
</div>

Also watch [24 minutes of real open-world gameplay with commentary](https://www.youtube.com/watch?v=zq_s2DnM7wE) (p366, December 11). These videos show earlier builds, not guaranteed performance in v0.0.3.

## Development status

<table>
<tr>
<td width="50%"><img src="docs/images/v0.0.1/entering%20cyrodill.png" width="100%" alt="Entering Cyrodiil on physical Vita"><br><strong>Explore Cyrodiil</strong><br>Outdoor movement and fast travel demonstrated.</td>
<td width="50%"><img src="docs/images/v0.0.1/goblin%20fight.png" width="100%" alt="Goblin combat on physical Vita"><br><strong>Combat and magic</strong><br>Original combat and spell encounters demonstrated.</td>
</tr>
<tr>
<td width="50%"><img src="docs/images/v0.0.1/orc%20inventory.png" width="100%" alt="Orc inventory on physical Vita"><br><strong>Character progression</strong><br>Character creation, classes and inventory demonstrated.</td>
<td width="50%"><img src="docs/images/v0.0.1/lockpick%20system.png" width="100%" alt="Lockpicking on physical Vita"><br><strong>Original interactions</strong><br>Lockpicking, dialogue and NPC interactions demonstrated.</td>
</tr>
</table>

*Original developer photographs from the p513 hardware milestone, not PC screenshots or AI-generated images.*

| Feature | Current status |
| --- | --- |
| Original tutorial and sewer exit | Completed in a physical Slim test on p513. |
| Open world, fast travel, combat and dialogue | Final p983 passed one 56-minute OLED free-play session and two scripted Kvatch routes; full gameplay and long-session stability remain unverified. |
| Ten official add-ons | Loading/activation demonstrated; full DLC questlines not validated. |
| Saves | Upgrade/rollback on physical hardware checked between v0.0.1 and v0.0.2; v0.0.2 → v0.0.3 checked in emulator only. Save often. |
| Languages | English, French, Italian physically tested with earlier builds; German and Spanish emulator-tested. |
| Achievements | Custom journal available; 481 of 660 definitions have implemented triggers, not all validated. |
| Native system trophies | Experimental, off by default. |
| Hardware | Physical OLED and Slim; PS TV untested. |

## Performance on real hardware

If you're playing the public pre-alpha, expect uneven performance. Some scenes reach around 30 FPS; fights and crowded interiors can be much slower.

**December 30 (internal development):** physical OLED tests (CPU 444 MHz) measured roughly 25–38 FPS in interiors, dialogue and countryside. Forest views are around 30 FPS; city ground textures are fixed. Big fights and the Market District crowd still run around 11–20 FPS, with CPU work now the main bottleneck there. [Read the full devlog and seven real hardware screenshots](docs/devlogs/2026-12-30-end-of-december.md). These improvements are not in v0.0.3.

**December 25 (development build p1300):** The same fixed shop view without visible characters went from about 24 to 58 FPS (42.0 → 17.3 ms per frame) at full Vita resolution, with the FPS cap removed for testing. Normal play is capped at 30 FPS. Nearby characters still bring performance down to around 19–26 FPS in tested scenes, some first-person views go black, and outdoors still uses the old renderer. [Read the Christmas devlog and see the comparison](docs/devlogs/2026-12-25-p1300-native-renderer.md). This is not part of v0.0.3.

Selected p530 physical A/B tests showed up to 39.6% higher FPS with combined optimizations in Rindir's Staffs at 50% internal render scale. The p589 release reports 2.6–6.0 ms frame-time savings from adaptive merged highlights in selected diagnostic scenes at 50% scale. These are scene-specific, not whole-game or native-resolution speedups. Hardware tests use elevated clocks (ARM 444 MHz / GPU 222 MHz).

On December 19, HW-25 testing on a physical OLED measured 7.7–9.0 ms savings from reduced invisible-character updates in the Imperial City Market and 8.3 ms from folded lighting highlights in the four-guard scene. These experimental results are scene-specific. p983 prepares the additional highlight-fold shaders; no equivalent v0.0.2-to-v0.0.3 performance benchmark was conducted. The invisible-character experiment requires normal gameplay validation for v0.0.4. [See the measured results and comparisons](docs/devlogs/2026-12-19-hardware-performance-and-rc5.md).

[Read the December 14 benchmark report, test settings and limitations](docs/technical/BENCHMARK_RESULTS.md).

<details>
<summary><strong>What do FPS, frame times and render scale mean?</strong></summary>

- **FPS:** frames per second. Higher is generally smoother.
- **Frame time:** time to produce a frame. 30 FPS corresponds to roughly 33.3 ms per frame.
- **Frame pacing:** how evenly frames arrive. Large spikes can feel like stutter even if average FPS is good.
- **Render scale:** the resolution of the 3D scene before upscaling. The Vita display is 960×544; a 50% scale is not native-resolution rendering.
- **Vita3K:** useful for checking functionality; emulator FPS is not evidence of physical Vita performance.

</details>

## Screenshots

<div align="center">
<img src="docs/images/v0.0.3/v0.0.3-PSVita-OLED-01-lucien-lachance.png" width="760" alt="Lucien Lachance on real PS Vita OLED running p983">
<p><em>Real PS Vita OLED (PCH-1000), exact v0.0.3 build p983 — built-in screenshot, not an emulator.</em></p>
</div>

[See all 15 v0.0.3 OLED and Slim screenshots](docs/devlogs/2026-12-20-v0.0.3-stability-release.md).

<div align="center">
<img src="docs/images/v0.0.1/my%202%20ps%20vita.png" width="700" alt="The developer's two physical PS Vita consoles">
<p><em>Both physical consoles used in development — OLED and Slim.</em></p>
</div>

<table>
<tr>
<td width="50%"><img src="docs/images/v0.0.1/vita%20ultimate%20menu.png" width="100%" alt="Ultimate Vita Edition main menu"><br>Main menu</td>
<td width="50%"><img src="docs/images/v0.0.1/the%20screen%20livearea.png" width="100%" alt="Vita LiveArea"><br>LiveArea</td>
</tr>
<tr>
<td width="50%"><img src="docs/images/v0.0.1/menu%20loading%20screen.png" width="100%" alt="Loading screen on Vita"><br>Loading screen</td>
<td width="50%"><img src="docs/images/v0.0.1/entering%20cyrodill%20brigde.png" width="100%" alt="Cyrodiil bridge on Vita"><br>Outdoor exploration</td>
</tr>
</table>

[Full photo galleries, earlier gameplay captures and prototype screenshots](docs/project/DEVELOPMENT-HISTORY.md#screenshots) · [Full p513 photo gallery](docs/project/DEVELOPMENT-HISTORY.md#v001--physical-ps-vita-hardware-gallery)

## Technical direction

**What this means for players:** we want to reduce stutter, loading times and crashes while keeping the original game experience intact. The hardest scenes involve many visible characters, complex lighting and transitions between locations.

### Technical stack

![C++](https://img.shields.io/badge/C%2B%2B-Native_engine-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-System_libraries-A8B9CC?style=flat-square&logo=c&logoColor=white)
![ARMv7 and NEON](https://img.shields.io/badge/ARMv7-NEON-7d633d?style=flat-square&logo=arm&logoColor=white)
![VitaSDK](https://img.shields.io/badge/Toolchain-VitaSDK-244b80?style=flat-square)
![Graphics](https://img.shields.io/badge/Graphics-GXM%20%2F%20vitaGL-805ad5?style=flat-square)
![Python](https://img.shields.io/badge/Python-Builds%20%26%20benchmarks-3776AB?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-Windows%20preparation-5391FE?style=flat-square&logo=powershell&logoColor=white)

The native engine adaptation is primarily C++, with C system libraries and an ARMv7 target. Development includes NEON optimization, native GXM rendering with vitaGL support, and Python tooling for builds, benchmarks and diagnostics. The Windows preparation tool uses PowerShell. These are the project's development technologies, not language percentages for this release and documentation repository.

<details>
<summary><strong>Technical details for developers</strong></summary>

The active track adapts the reconstructed original engine from [Viblivion](https://github.com/new-coke/viblivion) and [TES4Decomp](https://github.com/SurDno/tes4decomp-public) to native ARMv7 using vitaGL/GXM, shader translation and persistent shader caching. The earlier v067 native prototype remains a historical milestone. Current engineering directions include CPU/GPU work distribution, render submission, visibility, asset processing, streaming, animation and memory efficiency. New experimental changes require physical hardware validation before performance claims.

See [technical glossary](docs/technical/TECHNICAL-GLOSSARY.md), [benchmarks](docs/technical/BENCHMARK_RESULTS.md) and [development history](docs/project/DEVELOPMENT-HISTORY.md#technical-direction).

</details>

## Roadmap

| Priority | Goal |
| --- | --- |
| Stability | Reliable save/load, combat and cell transitions; reduce long-session memory failures. |
| Performance | Steady 30 FPS first; aim for steady 60 FPS at full resolution if hardware permits. |
| Visual correctness | Preserve lighting, character appearance and effects while improving image quality. |
| Loading and streaming | Reduce pauses during exploration and scene changes. |
| Gameplay | Validate original quests, DLCs, audio, controls and achievement triggers. |
| Presentation | Improve Vita-specific menus, LiveArea and optional trophy integration. |

No promised dates or guarantees. See [historical milestone roadmap](docs/project/DEVELOPMENT-HISTORY.md#roadmap) for the complete development record.

## Frequently asked questions

**Is this the real Oblivion?** Yes, the original 2006 PC game adapted to run natively on Vita.

**Can I play the whole game?** The tutorial and open-world gameplay have been demonstrated; the entire game has not been validated.

**Does it run at 30 FPS?** Some areas reach about 30 FPS, but performance varies. Stable 30 FPS is a goal.

**Is it free?** The port is free and unofficial; you need your own original game files.

[Read all answers and troubleshooting tips](docs/guides/FAQ.md) · [Known issues](docs/guides/KNOWN-ISSUES.md)

## Found a bug or something weird?

[Report a bug or glitch](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml) · [Browse existing reports](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues)

Please include your Vita model, port version, original PC edition and language, what happened, and steps to reproduce. Screenshots, videos and logs can help. Review logs/dumps for private information before sharing; do not upload original game files. Reports are appreciated, but replies or fixes are not guaranteed.

## Development log

- **December 30 — end of December:** [City ground fix, faster forests and character rendering, long-session testing and seven OLED screenshots](docs/devlogs/2026-12-30-end-of-december.md). Internal development, not a new release.
- **December 25 — p1300:** [Native interior renderer, same-view full-resolution hardware comparison, current limitations and OLED screenshots](docs/devlogs/2026-12-25-p1300-native-renderer.md). Internal development, not a new release.
- **December 22 — p1126 / p1143:** [Character rendering, measured dialogue and fight improvements, stability work and 10 real OLED screenshots](docs/devlogs/2026-12-22-p1126-p1143-development-update.md). Internal development, not a new release.
- **December 21 — p1067:** [Hands-on OLED gameplay, measured performance improvements, stability testing and 9 real hardware screenshots](docs/devlogs/2026-12-21-p1067-development-update.md). Internal development, not a new release.
- **December 20 — v0.0.3 / p983:** [Stability release, hardware tests and 15 original OLED/Slim screenshots](docs/devlogs/2026-12-20-v0.0.3-stability-release.md). [Download](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.3).
- **December 19 — HW-25 (p966) and RC5 (p983):** [Measured frame-time savings on real OLED hardware, comparison screenshots and the road to v0.0.3](docs/devlogs/2026-12-19-hardware-performance-and-rc5.md). Internal development, not a new release.
- **December 18 — RC3 hardware testing:** [Crash fixes, real OLED screenshots and the road to v0.0.3](docs/devlogs/2026-12-18-hardware-testing-and-release-candidate.md). Internal development, not a new release.
- **December 17 — STEP288 (p779–p805):** [Tracking down a memory leak on real hardware](docs/devlogs/2026-12-17-step288-memory-and-hardware-testing.md). Internal development, not a new release.
- **December 16 — STEP288 (p747–p754):** [OLED hardware results, analog controls, adaptive rendering and stability work](docs/devlogs/2026-12-16-step288-hardware-progress.md). Internal development, not a new release.
- **December 15 — STEP288 (p610–p620):** [Physical Slim tests, the prison performance finding and native character architecture initiative](docs/devlogs/2026-12-15-step288-character-architecture.md). Internal development, not a new release.
- **December 15 — v0.0.2 / p589:** [release notes](docs/project/RELEASE-NOTES.md#v002-pre-alpha-experimental-unstable) — five languages, preparation tool V3 and hardware-tested improvements.
- **December 14 — STEP286:** [engine progress and real gameplay profiling](docs/devlogs/2026-12-14-step286-engine-progress.md).
- **December 13 — v0.0.1 / p513:** [first public pre-alpha](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.1).
- **December 8 — p205:** [Cyrodiil on PS Vita](docs/devlogs/2026-12-08-p205.md).
- **December 6 — p141:** [Early hardware testing](docs/devlogs/2026-12-06-p141.md).
- **Earlier milestones:** [complete development history, screenshots, benchmark notes and roadmap](docs/project/DEVELOPMENT-HISTORY.md).

The archive preserves the earlier README as it appeared on December 15, 2026. Historical statements describe their original point in development; use this page and current release notes for current status.

## Credits

The Vita adaptation stands on the shoulders of existing community work. Full credit for the upstream engine reconstruction belongs to TES4Decomp and its contributors.

- **Bethesda Game Studios** — the original game.
- **[SurDno / TES4Decomp](https://github.com/SurDno/tes4decomp-public)** and **[new-coke / Viblivion](https://github.com/new-coke/viblivion)** and contributors — engine reconstruction and native port foundations.
- **[VitaSDK](https://vitasdk.org/), [Rinnegatamante / vitaGL](https://github.com/Rinnegatamante/vitaGL), [Vita3K](https://github.com/Vita3K/Vita3K)** — toolchain, rendering and testing.
- **[Jolt Physics](https://github.com/jrouwe/JoltPhysics), Oblivion Android (HHKK0127; original repository currently unavailable), [NVForever](https://github.com/elpepi21/NVForever-NewVitas), [OpenSK-Vita](https://github.com/j-w-i/OpenSK-Vita)** — earlier prototype and technical references.
- **[Patrick Rasmussen](https://github.com/patrickrasmussen1996)** — Vita adaptation, integration, project coordination, hardware testing and releases.
- **Anthropic Claude / Claude Code and OpenAI ChatGPT / Codex** — AI-assisted development.
- **[ALEX IS A DEAD MAN](https://www.youtube.com/@ALEX-IS-DEAD-MAN) ([Filebusiness](https://github.com/Filebusiness))** — community testing, preparation-tool feedback and installation tutorial.
- **PS Vita homebrew and Oblivion communities** — feedback, research and support.

[Full credits and acknowledgements](docs/project/CREDITS.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [LGPL source and relinking materials](LGPL-SOURCES-AND-RELINKING.md)

[Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Disclaimer](DISCLAIMER.md) · [Troubleshooting](docs/guides/TROUBLESHOOTING.md)

Unofficial fan project, not affiliated with Bethesda or PlayStation. Original game assets and trademarks belong to their respective rights holders.

<div align="center">

*The road to Cyrodiil begins in a prison cell.*

**Have fun, enjoy the chaos, and save often. Seriously, save often! ❤️🐇**

</div>
