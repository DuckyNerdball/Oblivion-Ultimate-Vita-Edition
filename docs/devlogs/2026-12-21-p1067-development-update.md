# December 21, 2026 — Oblivion: Ultimate Vita Edition — Development Update (p1067)

*Internal development build p1067 · Not a public release · No release date announced*

[Back to project](../../README.md) · [Previous devlog](2026-12-20-v0.0.3-stability-release.md) · [Next devlog](2026-12-22-p1126-p1143-development-update.md)

[English](2026-12-21-p1067-development-update.md) · [Deutsch](2026-12-21-p1067-development-update-de.md) · [Français](2026-12-21-p1067-development-update-fr.md) · [Italiano](2026-12-21-p1067-development-update-it.md) · [Español](2026-12-21-p1067-development-update-es.md)

## What does this mean for the average player?

- **What improved:** In this development build, doors loaded faster in a Market test, outdoor walking had fewer severe pauses, and a missed physical-controller bug was corrected.
- **What still needs work:** A real OLED play session felt smoother in places, but still averaged about 24 frames per second. Shops, dialogue, fights and horses could still slow the game down.
- **Availability and testing:** Longer automated tests were encouraging, not proof of complete stability. This was an internal preview, not a new public download.

Today I finally got some proper hands-on time with the new development build: about 26 minutes playing in the Market, visiting shops, chatting with NPCs, fighting the Imperial Watch, fast travelling, visiting the stables and stealing a horse. No crash, door loading feels very fast, and the controls feel clean.

All nine screenshots below are from my physical PS Vita OLED (PCH-1000), running p1067. No emulator screenshots. The little counter in the top-right is live FPS. The game is capped at 30 FPS for even frame pacing on the Vita's 60 Hz screen.

## What's improved

Funny enough, automated testing missed a pretty serious input bug: physical buttons and sticks were being ignored in recent development builds. Automated inputs take a different path, so actually picking up the Vita caught it. It's fixed, and a new automated menu check stops the test queue if it happens again. Neither v0.0.2 nor v0.0.3 had this bug.

Here are today's scene-specific measurements, validated on the OLED before enabling the new development defaults:

- Rindir's shop (fixed test scene): 115 → 96 ms per frame (19 ms saved).
- Market, standing still: 33 → 27 ms per frame (~30 → 37 FPS uncapped).
- Market door load: 5.3 → 2.5 seconds, thanks to PC-side texture pre-conversion by the preparation tool.
- Worst outdoor walking frames: ~107 → 36 ms, with ambient sounds now loading in the background.

A physical PS Vita Slim also survived a 2-hour 57-minute automated stress run (loads, doors and fights), with no crash or memory growth after the first hour. Another 23 automated OLED sessions ran without crashing.

In the emulator, 184/185 quest checkpoints across the main quest, guilds, Shivering Isles and Knights of the Nine are reachable and save/load successfully. Those checkpoints were reached using console commands, not played through.

## Where performance actually stands

My play session averaged about 24 FPS and spent around 44% of the time at the 30 FPS cap. Dynamic resolution frequently dropped below full resolution to help maintain FPS.

Characters are still expensive to draw: dialogue close-ups can hit ~12 FPS, while horse groups or guard fights can hit ~8–13 FPS. After entering a new area, FPS starts low and climbs towards 30 within 1–2 minutes.

Some smaller bugs remain: horses only walk (no galloping yet), one shop rug edge glows too brightly, and the map cursor blinks over fast-travel markers.

## What's next

Make characters cheaper to render — dialogue, crowds, horses and character creation — and spend those savings on sharper visuals rather than more blur. The goal is 30 FPS at or near full resolution. Nightly hardware stress tests continue.

## Screenshots — real OLED hardware

[![Imperial City Market — NPC dialogue with subtitles — physical PS Vita OLED, p1067](../images/2026-12-21-p1067/01-market-dialogue.png)](../images/2026-12-21-p1067/01-market-dialogue.png)

*Imperial City Market — NPC dialogue with subtitles*

| | |
| --- | --- |
| [![Khajiit dialogue close-up — one of the heavier scenes — physical PS Vita OLED, p1067](../images/2026-12-21-p1067/02-dialogue-closeup-khajiit.png)](../images/2026-12-21-p1067/02-dialogue-closeup-khajiit.png)<br>**Khajiit dialogue close-up — one of the heavier scenes** | [![Fighting the Imperial Watch — physical PS Vita OLED, p1067](../images/2026-12-21-p1067/03-market-fight-guards.png)](../images/2026-12-21-p1067/03-market-fight-guards.png)<br>**Fighting the Imperial Watch** |

| | |
| --- | --- |
| [![Market street at night — physical PS Vita OLED, p1067](../images/2026-12-21-p1067/04-market-street.png)](../images/2026-12-21-p1067/04-market-street.png)<br>**Market street at night** | [![Rindir's shop — physical PS Vita OLED, p1067](../images/2026-12-21-p1067/05-rindir-shop.png)](../images/2026-12-21-p1067/05-rindir-shop.png)<br>**Rindir's shop** |

| | |
| --- | --- |
| [![Shop interior with candles — physical PS Vita OLED, p1067](../images/2026-12-21-p1067/06-shop-candles.png)](../images/2026-12-21-p1067/06-shop-candles.png)<br>**Shop interior with candles** | [![A stolen horse at the Imperial City gate — physical PS Vita OLED, p1067](../images/2026-12-21-p1067/07-horse-imperial-city-gate.png)](../images/2026-12-21-p1067/07-horse-imperial-city-gate.png)<br>**A stolen horse at the Imperial City gate** |

| | |
| --- | --- |
| [![Taking the horse for a ride — physical PS Vita OLED, p1067](../images/2026-12-21-p1067/08-horse-riding.png)](../images/2026-12-21-p1067/08-horse-riding.png)<br>**Taking the horse for a ride** | [![Imperial bridge — physical PS Vita OLED, p1067](../images/2026-12-21-p1067/09-imperial-bridge.png)](../images/2026-12-21-p1067/09-imperial-bridge.png)<br>**Imperial bridge** |

Thanks for all the support, feedback and patience. Still cooking! 🐇
