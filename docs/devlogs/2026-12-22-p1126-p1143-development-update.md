# December 22, 2026 — Oblivion: Ultimate Vita Edition — Development Update (p1126 / p1143)

*Internal development builds p1126 / p1143 · Not a public release · No release date announced*

[Back to project](../../README.md) · [Previous devlog](2026-12-21-p1067-development-update.md) · [Next devlog](2026-12-25-p1300-native-renderer.md)

[English](2026-12-22-p1126-p1143-development-update.md) · [Deutsch](2026-12-22-p1126-p1143-development-update-de.md) · [Français](2026-12-22-p1126-p1143-development-update-fr.md) · [Italiano](2026-12-22-p1126-p1143-development-update-it.md) · [Español](2026-12-22-p1126-p1143-development-update-es.md)

## What does this mean for the average player?

- **What improved:** Talking to characters improved from about 10 to 24 FPS in a real Vita test, using a lower-resolution image. Certain fights also became smoother by drawing distant characters with less detail.
- **What still needs work:** Outdoors and in the Market, parts of the game are close to 30 FPS. Character creation, crowded interiors, large groups and some loading pauses are still far from where they need to be.
- **Availability and testing:** The OLED completed all 23 test sessions without crashing. A separate save-loading crash fix was still being checked on the Slim. These are development builds, not a new public download.

Today we ran two unattended hardware tests on my physical PS Vita OLED (PCH-1000): 23 test sessions in total, zero crashes on that console. All ten screenshots below were captured automatically by the test harness on development builds p1126 / p1143, not an emulator. The top-right counter shows live FPS / average frame time for each test row. Normal gameplay is capped at 30 FPS; these rows are uncapped for measurement.

## The character bottleneck

We finally found why characters are so expensive: the Vita GPU queues drawing work in a buffer, and characters fill it up, forcing the GPU to render in several rounds. Most of our character speed-ups now come from making that workload lighter.

- **Dialogue:** ~99 → 41 ms average frame time (~10 → 24 FPS) at 60% render resolution. It was just as fast as 50% and looked better, so 60% is the new development default.
- **Actor LOD:** simpler character models at a distance. In the same frozen Imperial Watch fight, average frame time dropped from 57.2 to 47.9 ms (-16%), and the worst frames went from ~119 to 49 ms. Much smoother. The PC preparation tool now builds those models in 17 seconds, byte-for-byte identical to what the Vita would generate, removing that extra work from the console.
- A separate shader change took the fight from 64.5 to 56.5 ms. Next we test both together.

Credit to [OpenSK-Vita (j-w-i)](https://github.com/j-w-i/OpenSK-Vita) for the actor LOD technique.

Some great-looking emulator ideas actually lost performance on hardware (one city test was 22 ms slower), so we dropped them. The real Vita gets the final vote.

## Stability and honest performance

A Slim crashed after 54 minutes: loading a save could accidentally delete a hidden object shared by magic projectiles. The fix passed emulator testing (3/3 runs crashed without it, zero with it). Slim hardware confirmation was still running when I wrote this.

Outdoors and in the Market we're close to 30 FPS (~26–30 ms per frame). Populated interiors at full resolution still take ~64 ms, so the game lowers resolution automatically. Character creation remains painfully slow (~5–6 FPS); turning around in Kvatch can cause loading hitches, and big crowds are far too heavy. The 37-NPC shot? ~1–2 FPS. That's a torture test, not gameplay. 😅

## What's next

Combine LOD and the shader change, start drawing characters directly on the Vita GPU (OpenSK-style) while keeping Oblivion's engine for quests, scripts, AI and saves, move more preparation to the PC, and measure how work is distributed across the Vita's CPU cores.

## Screenshots — real OLED hardware

*The overlay readings are from individual test rows; they may differ from the summarized comparison measurements above.*

| | |
| --- | --- |
| [![01 — Rindir dialogue close-up: full render resolution — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/01-dialogue-full-res-before.png)](../images/2026-12-22-p1126-p1143/01-dialogue-full-res-before.png)<br>**01 — Rindir dialogue close-up: full render resolution** | [![02 — Same dialogue: 60% render resolution — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/02-dialogue-60pct-after.png)](../images/2026-12-22-p1126-p1143/02-dialogue-60pct-after.png)<br>**02 — Same dialogue: 60% render resolution** |

| | |
| --- | --- |
| [![03 — Frozen Imperial Watch fight: actor LOD off — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/03-fight-actor-lod-off.png)](../images/2026-12-22-p1126-p1143/03-fight-actor-lod-off.png)<br>**03 — Frozen Imperial Watch fight: actor LOD off** | [![04 — Same frozen fight: actor LOD on — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/04-fight-actor-lod-on.png)](../images/2026-12-22-p1126-p1143/04-fight-actor-lod-on.png)<br>**04 — Same frozen fight: actor LOD on** |

| | |
| --- | --- |
| [![05 — Rindir's shop with two NPCs — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/05-rindirs-shop.png)](../images/2026-12-22-p1126-p1143/05-rindirs-shop.png)<br>**05 — Rindir's shop with two NPCs** | [![06 — Kvatch refugee camp (Hirtel) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/06-kvatch-camp-hirtel.png)](../images/2026-12-22-p1126-p1143/06-kvatch-camp-hirtel.png)<br>**06 — Kvatch refugee camp (Hirtel)** |

| | |
| --- | --- |
| [![07 — Outdoors near the Imperial City — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/07-outdoors.png)](../images/2026-12-22-p1126-p1143/07-outdoors.png)<br>**07 — Outdoors near the Imperial City** | [![08 — Cheydinhal — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/08-cheydinhal.png)](../images/2026-12-22-p1126-p1143/08-cheydinhal.png)<br>**08 — Cheydinhal** |

| | |
| --- | --- |
| [![09 — Character creation (still ~5–6 FPS) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/09-character-creation.png)](../images/2026-12-22-p1126-p1143/09-character-creation.png)<br>**09 — Character creation (still ~5–6 FPS)** | [![10 — Deliberate 37-NPC stress test (~1–2 FPS, not gameplay) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/10-crowd-stress-test-37-npcs.png)](../images/2026-12-22-p1126-p1143/10-crowd-stress-test-37-npcs.png)<br>**10 — Deliberate 37-NPC stress test (~1–2 FPS, not gameplay)** |

Thanks for the support, feedback and patience. Still cooking! 🐇
