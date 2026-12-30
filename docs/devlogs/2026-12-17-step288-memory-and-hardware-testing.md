# December 17, 2026 — STEP288: Tracking down a memory leak on real hardware

*Development update — internal builds up to p805, tested on a physical PS Vita OLED. The public release remains v0.0.2 (p589). This is not a new release.*

[Back to project](../../README.md) · [Previous devlog](2026-12-16-step288-hardware-progress.md) · [Technical glossary](../technical/TECHNICAL-GLOSSARY.md) · [Next devlog](2026-12-18-hardware-testing-and-release-candidate.md)

## What does this mean for the average player?

- **What improved:** We found why the game could run out of memory after playing for a while: it was keeping old information it no longer needed. One cause appeared fixed in testing; another involving old character models was still being investigated.
- **What still needs work:** Several prison tests finished without crashing, and a Market experiment looked promising. A different speed-up made characters disappear, so it was rejected.
- **Availability and testing:** Long sessions and crowded areas still needed work. These improvements were not in a new public version yet.

![Imperial City Market District, internal build p805](../images/2026-12-17-step288/01-market-gate-p805.png)

> **Captured on a physical PS Vita OLED — NOT ON AN EMULATOR.** All screenshots in this devlog are original 960×544 PNG captures taken directly on the physical console, not photographs of the display or PC/emulator screenshots. This is why the images look so sharp and clean.

## The short version — for everyone

Today was about one question: why does the game slowly use more and more memory during long sessions?

- **One leak looks fixed:** Collision data for buildings is now released correctly in the internal builds. The count stayed flat in today's OLED test.
- **A second leak was found, and is not fixed yet:** When you leave an area or load a save, some characters' old 3D models stay in memory. We now know *what* is left behind, but not yet *what* is holding on to it.
- **Prison:** Six complete arrest, prison and release cycles ran on the OLED without a crash. This is encouraging, but it is not proof that the crash reported yesterday is solved.
- **Performance:** One experiment, updating unseen characters less often, gave a promising result in the Market District.
- **A false win was caught:** A feature meant to skip characters behind walls also hid characters in plain view. The FPS number looked better, but the picture was wrong, so it stays off.

## Memory: what we know

The building-collision fix (p777) was first measured in the Vita3K emulator. On the physical OLED with p779, the number of collision shapes stayed at 161 across six test cycles.

Total memory still grew in the same test, from 163 MB to 202 MB after cleanup. The emulator does not show this growth, so it has to be investigated on real hardware.

Build p805 added a tracker that names the objects left behind:

| OLED test, p805 | Memory after cleanup |
| --- | ---: |
| Outdoors to dungeon by save load, five rounds | 124 → 175 MB |
| Repeated save loads in the Market | 156 → 167 MB, about 3 MB per load |
| Six real prison cycles | 135 → 148 MB |

In the dungeon test, five old copies of each of the same eight characters were still in memory. The game itself no longer used them, but something else still held a reference. Growth also appeared with the tracker switched off.

**Still unknown:** what holds those references, and why the emulator behaves differently.

## Performance: one promising experiment

![A guard in the Market District, internal build p805](../images/2026-12-17-step288/02-market-guard-p805.png)

Characters outside the player's view still cost a lot of processor time. One experiment updates their skeletons only every fourth frame. Resolution was fixed at 100%, adaptive resolution was off and the frame cap was disabled.

| Market view | Off (two runs) | Every 4th frame |
| --- | ---: | ---: |
| Many characters out of view | 22.6 / 23.3 FPS | 28.8 FPS |
| Second view | 29.1 / 28.6 FPS | 30.2 FPS |
| Third view | 24.6 / 27.5 FPS | 26.0 FPS (inconclusive) |

The number of nearby characters varied between runs, so part of the difference may come from that. The setting is still off by default. One other processor experiment showed no clear gain. Another turned out not to activate at the frame rates in this scene, so it needs a new test.

## The hard scenes are still hard

![Rindir's Staffs, about 6 FPS in this benchmark](../images/2026-12-17-step288/04-rindirs-staffs-p805.png)

This view of Rindir's Staffs ran at about **6 FPS** at 100% resolution with adaptive resolution off. Most of the frame was spent waiting for the graphics chip. The real prison ran at about 20 FPS under the same settings. Normal play can lower the resolution automatically, but we have not yet measured how much that helps here.

## Numbers are not enough

The character-visibility feature raised one scene from 6.1 to 9.3 FPS. Watching the screen showed why: guards' bodies were flickering and disappearing. The visibility check looked in the wrong place, so it reported every character as hidden. A correction works in the emulator but has not been tested on the OLED.

## Better testing

Nine test suites now run from a single start, and the game restarts itself between them. This worked on a physical Vita for the first time today and took about an hour and a half.

![Debug view: the test camera placed against a tree](../images/2026-12-17-step288/08-debug-camera-against-tree-p805.png)

*The blurry surface is a tree trunk: the automated test placed the camera right against it. We are still checking whether the bark texture should look sharper up close.*

## What's next?

1. Find and fix what keeps old character models in memory.
2. Confirm the fix on the OLED.
3. Continue with processor and graphics improvements without lowering visual quality across the board.

The goal is still at least a stable 30 FPS in representative gameplay. We are not there yet. I am developing this alongside nursing school, so I cannot promise a timeline. The current public build remains an unstable pre-alpha.

Thank you for the feedback, testing and encouragement. ❤️🐇

*Technical basis: physical OLED sessions 12–23 with p779 and p805 on December 17, 2026. Screenshots are in-game captures from automated tests. The FPS counter in a screenshot is a momentary reading, not a benchmark average. See [credits](../project/CREDITS.md). No new VPK or game data files are included in this update.*
