# December 18, 2026 — A long day on real hardware: crash fixes and the road to v0.0.3

*Development update — internal release candidate 3 (RC3) testing on physical PS Vita. The public release remains **v0.0.2 (p589)**. This is not a new release.*

[Back to project](../../README.md) · [Previous devlog](2026-12-17-step288-memory-and-hardware-testing.md) · [Technical glossary](../technical/TECHNICAL-GLOSSARY.md) · [Next devlog](2026-12-19-hardware-performance-and-rc5.md)

## What does this mean for the average player?

- **What improved:** The next version was being prepared to reduce crashes during long sessions and when starting a new game. Movies were disabled to avoid the reported crash, and one fresh Slim installation lasted about an hour without crashing.
- **What still needs work:** A serious new problem in Kvatch and the first Oblivion gate could still cause major slowdowns and even shut down the Vita.
- **Availability and testing:** At the time, v0.0.3 was being held back until the problem could be fixed and tested on real hardware.

> **REAL PS VITA OLED (PCH-1000) — NOT AN EMULATOR.** All 16 screenshots in this post were captured during normal gameplay on my physical OLED Vita running RC3, using the game's new built-in screenshot feature. They are original 960×544 PNG captures, not photos of the display or PC/emulator screenshots. That's why they can look so clean. The FPS counter in the top-right corner shows the actual frame rate on the console at the moment of capture, not an average or a guaranteed frame rate.

## The short version

Today was a long day of testing on both Vita models. A frustrating crash from the original engine was fixed, the community-reported movie crash was addressed, and a fresh Slim installation survived about an hour of play. Then the OLED main-quest test uncovered a different, serious memory problem at Kvatch and the first Oblivion gate.

**v0.0.3 is not ready for release.** I would rather keep working on the problem than send everyone into Kvatch with blue faces and a crashing console.

| | |
| --- | --- |
| [![Imperial City sewers — Imperial Substructure](../images/2026-12-18-rc3/OLED-RC3-01-imperial-substructure-sewers.png)](../images/2026-12-18-rc3/OLED-RC3-01-imperial-substructure-sewers.png)<br>**01 · Imperial City sewers — Imperial Substructure** | [![Imperial City subterrane — locked door](../images/2026-12-18-rc3/OLED-RC3-02-imperial-subterrane-locked-door.png)](../images/2026-12-18-rc3/OLED-RC3-02-imperial-subterrane-locked-door.png)<br>**02 · Imperial City subterrane — locked door** |
| [![Outside the sewers — Cyrodiil](../images/2026-12-18-rc3/OLED-RC3-03-overworld-after-sewers.png)](../images/2026-12-18-rc3/OLED-RC3-03-overworld-after-sewers.png)<br>**03 · Outside the sewers — Cyrodiil** | [![Imperial City street](../images/2026-12-18-rc3/OLED-RC3-10-imperial-city-street.png)](../images/2026-12-18-rc3/OLED-RC3-10-imperial-city-street.png)<br>**10 · Imperial City street** |


## 1. Almost an hour of rather chaotic free play (OLED)

I spent 58.6 minutes putting the current internal build through theft, killing sprees, several arrests, fast travel, quests, a trip to the Shivering Isles and back. The previous long session had crashed after 39 minutes. This time there were no memory allocation failures during the 58.6-minute session, but it still ended in a crash.

The cause was found and fixed: an original engine bug allowed a guard to retain a pointer to a crime that had already been deleted when the player served their jail time. The freed memory could be reused sooner on the Vita than on a PC, exposing this stale-pointer bug.

This is a specific crash fix, not a claim that every memory problem or long-session crash is solved. The new problem described below is still open.

## 2. Community-reported New Game crash and the PC Data Builder

Players reported that the game could crash when starting a new game with movies produced by PC Data Builder V3. The reports on Reddit and [GitHub issue #3](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/3) helped identify the problem.

The changes prepared for v0.0.3 are:

- The game no longer attempts to play movies, regardless of what is in the video folder.
- Data Builder 3.1 no longer converts movies and cleans up old generated movies in the Vita output.
- The builder never deletes or modifies your original PC game files.

Movie playback is disabled for now; this is a stability fix, not restored video playback. Thank you to the people who reported and tested the issue. Community feedback really does help.

## 3. Fresh installation on the Slim (PCH-2000)

Using Data Builder 3.1, I tested a fresh installation on my physical PS Vita Slim: starting a new game, jail, Shivering Isles and fast travel.

| Test | Result |
| --- | --- |
| Play time | About one hour |
| Crashes during this session | None |
| Battery at start and end | 70% → 56% |

That is an encouraging individual test, not a battery-life benchmark or proof of general stability.

## 4. RC3 on the OLED: what passed and what didn't

The main-quest test on the OLED passed the checks it was intended to cover:

- No movie-related New Game crash.
- Jail and release worked.
- The shader preparation message now accurately reports what was prepared: **"132 of 132, 2 simplified"**.

Two smaller visual glitches appeared during the test: white speckles along a rug edge in Rindir's Staffs, and rainbow-like noise on the jail cell wall during my first imprisonment. The jail cell glitch was gone after release. These remain visual issues to investigate.

| | |
| --- | --- |
| [![Rindir's Staffs — white speckles along rug edge](../images/2026-12-18-rc3/OLED-RC3-04-rindirs-staffs-rug-edge-speckles.png)](../images/2026-12-18-rc3/OLED-RC3-04-rindirs-staffs-rug-edge-speckles.png)<br>**04 · Rindir's Staffs — white speckles along rug edge** | [![Rindir's Staffs — second view of rug edge](../images/2026-12-18-rc3/OLED-RC3-05-rindirs-staffs-rug-edge-speckles-2.png)](../images/2026-12-18-rc3/OLED-RC3-05-rindirs-staffs-rug-edge-speckles-2.png)<br>**05 · Rindir's Staffs — second view of rug edge** |


| | |
| --- | --- |
| [![Jail cell — rainbow noise on wall](../images/2026-12-18-rc3/OLED-RC3-06-jail-cell-wall-noise.png)](../images/2026-12-18-rc3/OLED-RC3-06-jail-cell-wall-noise.png)<br>**06 · Jail cell — rainbow noise on wall** | [![Jail cell — wall noise, second view](../images/2026-12-18-rc3/OLED-RC3-07-jail-cell-wall-noise-2.png)](../images/2026-12-18-rc3/OLED-RC3-07-jail-cell-wall-noise-2.png)<br>**07 · Jail cell — wall noise, second view** |
| [![Jail cell — wall noise, third view](../images/2026-12-18-rc3/OLED-RC3-08-jail-cell-wall-noise-3.png)](../images/2026-12-18-rc3/OLED-RC3-08-jail-cell-wall-noise-3.png)<br>**08 · Jail cell — wall noise, third view** | [![Jail cell — wall noise, fourth view](../images/2026-12-18-rc3/OLED-RC3-09-jail-cell-wall-noise-4.png)](../images/2026-12-18-rc3/OLED-RC3-09-jail-cell-wall-noise-4.png)<br>**09 · Jail cell — wall noise, fourth view** |


### The release blocker: memory fragmentation in Kvatch and the Oblivion plane

After about 40 minutes of main-quest gameplay, the OLED exposed a new problem. There was still around 90 MB of free memory in total, but the largest free contiguous block was only about 1 MB. The graphics system needed contiguous allocations of 1.4–4 MB.

In other words, the total amount of free memory was not enough to tell us whether the graphics system could allocate what it needed. There were many small free pieces, but no single piece large enough.

The observed sequence was:

1. Characters in Kvatch developed blue faces just after the game freed face data to make room.
2. In the first Oblivion plane, frame rates dropped close to zero during Dremora combat, with very heavy lag.
3. A GPU crash eventually switched the entire Vita off.

| | |
| --- | --- |
| [![Kvatch — Hirtel's blue face](../images/2026-12-18-rc3/OLED-RC3-11-kvatch-blue-face-hirtel.png)](../images/2026-12-18-rc3/OLED-RC3-11-kvatch-blue-face-hirtel.png)<br>**11 · Kvatch — Hirtel's blue face** | [![Kvatch — Hirtel, second view](../images/2026-12-18-rc3/OLED-RC3-12-kvatch-blue-face-hirtel-2.png)](../images/2026-12-18-rc3/OLED-RC3-12-kvatch-blue-face-hirtel-2.png)<br>**12 · Kvatch — Hirtel, second view** |
| [![Kvatch — Batul's blue face](../images/2026-12-18-rc3/OLED-RC3-13-kvatch-blue-face-batul.png)](../images/2026-12-18-rc3/OLED-RC3-13-kvatch-blue-face-batul.png)<br>**13 · Kvatch — Batul's blue face** | [![Kvatch — Batul, dialogue view](../images/2026-12-18-rc3/OLED-RC3-14-kvatch-blue-face-batul-2.png)](../images/2026-12-18-rc3/OLED-RC3-14-kvatch-blue-face-batul-2.png)<br>**14 · Kvatch — Batul, dialogue view** |
| [![Kvatch — Batul, another dialogue view](../images/2026-12-18-rc3/OLED-RC3-15-kvatch-blue-face-batul-3.png)](../images/2026-12-18-rc3/OLED-RC3-15-kvatch-blue-face-batul-3.png)<br>**15 · Kvatch — Batul, another dialogue view** | [![Oblivion plane — 8.5 FPS at capture](../images/2026-12-18-rc3/OLED-RC3-16-oblivion-plane.png)](../images/2026-12-18-rc3/OLED-RC3-16-oblivion-plane.png)<br>**16 · Oblivion plane — 8.5 FPS at capture** |


The last screenshot shows **8.5 FPS** at the moment it was captured; the near-zero frame rate was observed during the fight. These are not representative averages.

**What we know:** where and when this failure occurred in the OLED test, the size of the free blocks versus the required allocations, and the sequence of visible problems. This points to fragmentation as the cause of the allocation pressure.

**What remains to be done:** fix the fragmentation and validate that the same quest sequence can be completed reliably on real hardware. Like the earlier long-session crash, it is memory-related, but a stale pointer and fragmented memory are different failure modes. We have not demonstrated that this is fixed.

Because the problem occurs on the main quest itself roughly an hour into this test, it is too important to ship knowingly. **v0.0.3 will not be released until this is fixed.** One successful Slim session does not cancel out the OLED failure.

## 5. Beyond v0.0.3: where performance work is heading

The current profiling indicates that characters (NPCs) are the biggest frame-rate bottleneck in normal play. Each character costs about 1 ms per frame on the Vita, even when off-screen. That adds up quickly in crowds and large battles.

Two areas of work have started:

- **Vita-specific character processing:** faster handling of the parts of the engine that update and render characters.
- **G1:** an experimental faster path for drawing static scenery. One hardware test indicated potential savings of up to about 60 ms per frame in the worst indoor scene tested.

The G1 figure is specific to that diagnostic scene, not a measured improvement across the game or a promise of future FPS. The character cost is an approximate profiling observation. Neither initiative has yet demonstrated its intended gains throughout normal gameplay.

The long-term goal remains **a steady 30 FPS on real Vita hardware**, while preserving the original experience as much as possible. It is a goal, not a guaranteed result. For now, the priority is fixing the main-quest crash and validating stability before releasing anything new.

Still cooking — and apparently still getting arrested. 🐇

Thank you for following the project, reporting bugs and testing it on your own hardware. ❤️

*All screenshots are original in-game captures from RC3 on a physical PS Vita OLED (PCH-1000). No new VPK, builder download, or game data is included in this development update.*
