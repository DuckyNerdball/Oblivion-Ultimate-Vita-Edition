# December 25, 2026 — Oblivion: Ultimate Vita Edition — Native Rendering Begins (p1300)

*Internal development build p1300 · Not a public release · No release date announced*

[Back to project](../../README.md) · [Previous devlog](2026-12-22-p1126-p1143-development-update.md) · [Next devlog](2026-12-30-end-of-december.md)

[English](2026-12-25-p1300-native-renderer.md) · [Deutsch](2026-12-25-p1300-native-renderer-de.md) · [Français](2026-12-25-p1300-native-renderer-fr.md) · [Italiano](2026-12-25-p1300-native-renderer-it.md) · [Español](2026-12-25-p1300-native-renderer-es.md)

## What does this mean for the average player?

- **What improved:** The same shop view without visible characters went from about 24 to 58 FPS at full resolution on real hardware.
- **What still needs work:** People nearby still make the game slow down; some first-person views go black, and outdoor areas still need work.
- **Availability:** Development only, not a download. Steady 60 FPS is the goal.

Merry Christmas! 🎄 The Vita's Christmas present: a new way to draw Oblivion's world.

The test harness automatically captured these screenshots during an unattended p1300 run on my physical PS Vita OLED (PCH-1000) on December 25—not an emulator. The top-right counter shows live FPS / average frame time for each test row. Tests are uncapped at native 960×544; normal play remains capped at 30 FPS.

## A new way to draw the world

Instead of using a translation layer for the PC engine's drawing, we're drawing rooms directly on the Vita GPU (GXM). A PC preparation tool merges geometry into the GPU's own format and bakes in lighting beforehand.

In Rindir's Staffs, with the same fixed camera and no people visible, average frame time fell from **42.0 to 17.3 ms (about 24 → 58 FPS)**. GPU waiting time dropped from about 36 ms per frame to under half a millisecond; the CPU main thread, at about 17 ms, is now the limit in that test.

With time running and a moving first-person camera, Rindir's Staffs averaged about 18 ms (~55 FPS), and the Office of Imperial Commerce about 14 ms (~71 FPS).

Oblivion's own engine is still the brain: quests, scripts, AI, saves and menus are unchanged. We're replacing the drawing piece by piece. The PC tool prepared all 1,916 interiors and 91 outdoor cells; hardware validation is next. Pre-built heads reduced head-building time from about 6.5 to 1.2 seconds in the emulator (correctness check only; hardware measurement is underway).

Credit to [OpenSK-Vita (j-w-i)](https://github.com/j-w-i/OpenSK-Vita): v1.1 demonstrated a natively drawn Bethesda world at 60 FPS on Vita and showed the way; its light selection and character shading techniques are adapted here.

## The honest bit

Near an NPC, we're still seeing about 19–26 FPS versus 60–70 without one. Characters use the old renderer; native character rendering has started. Certain first-person angles turn the room black (not exactly the lighting upgrade I wanted 😅). We reproduced it from a save, found two causes, and the fix is in testing. Outdoors remains CPU-limited on the old renderer. Screenshot capture caused some measured hitches; those frames are now excluded.

## What's next

Fix the black-room bug, draw characters directly on GXM, then tackle outdoors. The goal is steady **60 FPS at full resolution**, without big swings—not just a good average.

## Screenshots — real OLED hardware

*00 is a side-by-side comparison assembled from the real hardware captures. Overlay readings are from individual test rows; they may differ from the summarized averages.*

[![00 — Same fixed view, Rindir's Staffs: old vs. native renderer (no people visible) — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/00-before-after-rindir.png)](../images/2026-12-25-p1300/00-before-after-rindir.png)<br>**00 — Same fixed view, Rindir's Staffs: old vs. native renderer (no people visible)**

| | |
| --- | --- |
| [![01 — Old renderer: ~24 FPS (42.0 ms) — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/01-rindir-old-renderer.png)](../images/2026-12-25-p1300/01-rindir-old-renderer.png)<br>**01 — Old renderer: ~24 FPS (42.0 ms)** | [![02 — Native renderer: ~58 FPS (17.3 ms), same view — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/02-rindir-native-renderer.png)](../images/2026-12-25-p1300/02-rindir-native-renderer.png)<br>**02 — Native renderer: ~58 FPS (17.3 ms), same view** |

| | |
| --- | --- |
| [![03 — Rindir's Staffs, native first-person free-camera test, time running — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/03-rindir-first-person-native.png)](../images/2026-12-25-p1300/03-rindir-first-person-native.png)<br>**03 — Rindir's Staffs, native first-person free-camera test, time running** | [![04 — Third person: player and Rindir still use the old renderer — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/04-rindir-third-person-native.png)](../images/2026-12-25-p1300/04-rindir-third-person-native.png)<br>**04 — Third person: player and Rindir still use the old renderer** |

| | |
| --- | --- |
| [![05 — Office of Imperial Commerce, native first person; free-camera average ~71 FPS — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/05-office-imperial-commerce-native.png)](../images/2026-12-25-p1300/05-office-imperial-commerce-native.png)<br>**05 — Office of Imperial Commerce, native first person; free-camera average ~71 FPS** | [![06 — Forced vitaGL route: black room, confirming direct GXM is needed — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/06-bug-black-room-vitagl-route.png)](../images/2026-12-25-p1300/06-bug-black-room-vitagl-route.png)<br>**06 — Forced vitaGL route: black room, confirming direct GXM is needed** |

Thanks for the support and happy holidays, everyone! Still cooking. 🐇
