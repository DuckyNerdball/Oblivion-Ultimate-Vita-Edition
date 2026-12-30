# December 30, 2026 — Oblivion: Ultimate Vita Edition — End of December Devlog

*Internal development · Not a public release · No release date announced*

[Back to project](../../README.md) · [Previous devlog](2026-12-25-p1300-native-renderer.md)

[English](2026-12-30-end-of-december.md) · [Deutsch](2026-12-30-end-of-december-de.md) · [Français](2026-12-30-end-of-december-fr.md) · [Italiano](2026-12-30-end-of-december-it.md) · [Español](2026-12-30-end-of-december-es.md)

## What does this mean for the average player?

- City ground textures are fixed; forests and character rendering are faster.
- Interiors, dialogue and countryside are roughly 25–38 FPS in the tested scenes. Big fights and the Market District crowd are still around 11–20 FPS.
- These improvements are in development, not in the public v0.0.3 (p983) release.

Still not playable at a stable framerate everywhere, but this was one of the most useful weeks so far. The game is looking better in cities and running smoother in forests. Crowds and big fights are still the hard part.

All performance figures below are from my physical PS Vita OLED (PCH-1000), with the CPU at 444 MHz, not an emulator. The hardware is unmodified. The goal is still native 960×544, full visual quality and no overclocking; the measurements are scene-specific, not whole-game averages.

## What improved

- **City ground:** the flat, pale ground in the Imperial City and other walled cities is fixed. Districts now draw the real textured terrain, and to my eye it looks as good as the original.
- **Forests:** trees now shade about 22% less leaf area, with no visible difference in the tested views. Some forest views save up to 3–4 ms per frame; forests are now running around 30 FPS in these tests.
- **Character rendering:** building GPU data for body parts is faster, saving about 1.5–2 ms per frame during tested fights.
- **Stability:** when the graphics-memory budget is exceeded at startup, the game now handles it cleanly instead of crashing.
- **Hardware testing:** I now use the OLED for performance measurements and the Slim for multi-hour stability runs, including hundreds of door transitions in one session, to catch memory leaks and crashes.

## Where it stands (honestly)

The big lesson this week is that the crowded scenes are CPU-limited, not GPU-limited. Making graphics cheaper barely helps there. The next step is to reduce the cost of NPC AI, physics and draw submission, and move suitable work off the main CPU core.

The goal stays the same: stable **30 FPS or better everywhere**, at full native resolution and full quality, without overclocking. Eventually I'd love to go higher if the Vita can handle it. No release date; updates come when they are ready. Still cooking! 🐇

## Screenshots — real OLED hardware

*Seven original 960×544 in-game captures from the physical OLED. The FPS and average frame times below are the readings visible in each screenshot, not sustained performance across an entire area.*

| | |
| --- | --- |
| [![01 — Rindir dialogue close-up — 38.2 FPS (26.17 ms)](../images/2026-12-30-end-of-december/01-closeup-dialogue.png)](../images/2026-12-30-end-of-december/01-closeup-dialogue.png)<br>**01 — Rindir dialogue close-up — 38.2 FPS (26.17 ms)** | [![02 — Rindir's shop interior — 34.3 FPS (29.19 ms)](../images/2026-12-30-end-of-december/02-rindir-interior.png)](../images/2026-12-30-end-of-december/02-rindir-interior.png)<br>**02 — Rindir's shop interior — 34.3 FPS (29.19 ms)** |

| | |
| --- | --- |
| [![03 — Forest view — 31.7 FPS (31.59 ms)](../images/2026-12-30-end-of-december/03-forest.png)](../images/2026-12-30-end-of-december/03-forest.png)<br>**03 — Forest view — 31.7 FPS (31.59 ms)** | [![04 — Countryside — servant's quarters — 32.0 FPS (31.21 ms)](../images/2026-12-30-end-of-december/04-countryside-house.png)](../images/2026-12-30-end-of-december/04-countryside-house.png)<br>**04 — Countryside — servant's quarters — 32.0 FPS (31.21 ms)** |

| | |
| --- | --- |
| [![05 — Open countryside by the lake — 24.8 FPS (40.29 ms)](../images/2026-12-30-end-of-december/05-lake.png)](../images/2026-12-30-end-of-december/05-lake.png)<br>**05 — Open countryside by the lake — 24.8 FPS (40.29 ms)** | [![06 — Imperial City — corrected textured ground — 36.3 FPS (27.58 ms)](../images/2026-12-30-end-of-december/06-imperial-city-ground.png)](../images/2026-12-30-end-of-december/06-imperial-city-ground.png)<br>**06 — Imperial City — corrected textured ground — 36.3 FPS (27.58 ms)** |

[![07 — Market District — crowded NPC scene — 11.2 FPS (89.29 ms)](../images/2026-12-30-end-of-december/07-market-district-crowd.png)](../images/2026-12-30-end-of-december/07-market-district-crowd.png)<br>**07 — Market District — crowded NPC scene — 11.2 FPS (89.29 ms)**

> [!WARNING]
> A legally obtained copy of the original 2006 PC game is required. No original game data is included. Please do not request or share game files, pre-converted data or unauthorized download links.
