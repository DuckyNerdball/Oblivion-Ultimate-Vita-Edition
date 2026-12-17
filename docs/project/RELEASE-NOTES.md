# Release notes

**Language / Sprache / Langue / Lingua / Idioma:** [English](RELEASE-NOTES.md) · [Deutsch](../languages/DE-RELEASE.md) · [Français](../languages/FR-RELEASE.md) · [Italiano](../languages/IT-RELEASE.md) · [Español](../languages/ES-RELEASE.md)

## v0.0.2 Pre-Alpha (experimental, unstable)

Build **p589**. Package: `Oblivion-Ultimate-Vita-Edition-v0.0.2.vpk`. Windows preparation tool: version 3.

Same rules as v0.0.1: unofficial, no game files included, save often in several slots.

### Tested on a real PS Vita
All on 2026-12-15 with this exact package (the build number and its check, "identity agrees", are in every log).

| Test | Slim | OLED |
|---|---|---|
| Clean installation with Windows tool version 3, file check, first start | passed | passed |
| "Prepare shaders": 114 of 114 programs, none failed | passed | passed |
| Scripted test tour (31 parts: dungeon, Glenroy dungeon scene, Rindir's Staffs, Market, theft, guards, escape, fight outside) | stopped in part 26 of 31 (see below) | **complete (script only; arrest/combat not validated)** |
| By hand: theft, arrest dialogue, resisting arrest, fight against three guards, yielding | passed | not tested |
| From v0.0.2 back to v0.0.1 and up to v0.0.2 again, same save still works | passed | not tested |

**The Slim's scripted tour stopped** right after the scripted theft in the Market shop, during the guard-wait segment. The game kept
working on the main thread but drew no new picture for more than five minutes; no memory allocation failure or outstanding shader compilation was reported. The
OLED went through the same script to the end, and the same situation played by hand on the Slim (theft, arrest, resisting,
three guards, yielding) did not freeze. The cause is not found yet. If the game stops drawing in a fight with guards, close it
and load your last save, and please send `port.log` and `stall.log`.

French and Italian installations were also tested successfully on a real Vita. The Italian one needed one retry of
"Prepare shaders" (see [KNOWN-ISSUES.md](../guides/KNOWN-ISSUES.md)).

### Extended physical hardware validation — December 15, 2026

All observations below concern p589, unless explicitly noted.

| Test | Result |
|---|---|
| English, clean install on OLED and Slim | Tool V3 preparation, first launch and New Game tested on both |
| Shader cache on both models | 114 prepared programs; after closing and reopening the application, repeat preparation was nearly immediate |
| French, clean install on Slim | Tool V3 automatic language detection, localized menus, New Game and French Emperor dialogue observed |
| Italian, clean install on Slim | Tool V3 automatic language detection, shader preparation initially failed, completed on retry; subsequent launch reused the cache and gameplay was reached |
| Parallel benchmark | Same p589 build and benchmark configuration on OLED and Slim; 31 registered segments completed on OLED, Slim stopped during guard-wait segment |
| Manual gameplay on Slim | Theft, NPC reaction, arrest dialogue, resistance, combat against three guards and surrender completed; no sustained freeze observed in this session |
| Save compatibility | Same save loaded following installation of public p513 over p589 and then p589 over p513 |
| Official add-ons | Engine logs report all ten official add-ons loaded in the English test installation; full questlines not tested |

The Slim benchmark registered a bounty of 2 gold before the sustained stall. The OLED scripted theft did not generate a bounty, and its scripted arrest and combat were not validated despite completion of the tour. The precise cause of the Slim stall remains unresolved. The manual test does not establish that the issue is exclusive to the automated harness.

During manual gameplay with reduced render distance and a raised frame cap, the developer observed substantial FPS improvements when looking away from visible characters, including during guard combat. Performance fell when NPCs entered view, and remained around 17 FPS in one observed post-surrender scene. This suggests a significant visibility-dependent character-rendering cost, but does not isolate skinning, shading, geometry submission or animation as the sole cause. These are exploratory observations, not controlled A/B performance measurements.

Hardware testing used elevated clocks (ARM 444 MHz, GPU 222 MHz). The automated performance tests used diagnostic render scales and settings; their results do not guarantee sustained 30 FPS or equivalent performance at standard clocks. Whole-game completion, long-session stability, every achievement trigger and all DLC questlines remain unverified.

### Tested only in the emulator (Vita3K)
- Updating over v0.0.1 keeps settings, achievement progress and the shader cache (settings file identical, 11 of 11
  achievements kept, saves load). On a real Vita only the save was checked so far.
- German and Spanish game files: start, menus, achievement texts.
- The 17-door memory test.

### Faster
Measured on a real PS Vita with scripted scenes. Every row compares two builds or two settings in selected diagnostic scenes; merged-highlight comparisons changed draw/triangle counts and require visual validation; your frame
rate depends on the place, the number of people and the resolution.

| Scene | Compared | before | after |
|---|---|---|---|
| Small dungeon, 50 % resolution (OLED) | v0.0.1 (p513) against p530 | 18.2 FPS | 20.5 FPS |
| Outdoors, 50 % (OLED) | v0.0.1 (p513) against p530 | 26.6 FPS | 31.6 FPS |
| Imperial City Market, 100 % (OLED) | v0.0.1 (p513) against p530 | 29.9 FPS | 31.8 FPS |
| Rindir's Staffs upstairs, 100 % (OLED) | p546, native graphics path off / on | 80.3 ms | 72.6 ms |
| Market, 50 % (OLED) | p580, water waves every frame / only when visible | 29.2 ms (1 % low 20 FPS) | 28.1 ms (1 % low 29 FPS) |
| Market, 50 % (OLED) | p580, script formulas as text / in one step | 29.2 ms (1 % low 20 FPS) | 28.1 ms (1 % low 31 FPS) |
| Glenroy test scene, 50 % | **v0.0.2**, merged highlights off / automatic | Slim 68.7 ms, OLED 57.8 ms | Slim 63.9 ms, OLED 54.4 ms |
| Rindir test fixture, 50 % | **v0.0.2**, merged highlights off / automatic | Slim 64.1 ms, OLED 51.2 ms | Slim 58.1 ms, OLED 48.6 ms |

- Native graphics path (GXM) for most draws; the old path remains as a fallback.
- Light passes are clipped to the light's screen area and skipped when out of reach; the same picture.
- Faces that do not move and unchanged expressions are not computed again.
- Water waves are only computed while near water is visible.
- Script formulas are read in one step instead of as text.
- A call for help looks up routes once per area instead of once per person.
- Highlights of up to three lights are drawn in one pass **only while the graphics chip has room**. The game decides this by
  itself twice a second. On the Vita with v0.0.2 this saved 2.6-6.0 ms per frame at 50 % resolution, and where the graphics
  chip was the limit it stayed as fast as without merging (always merging would have cost up to 12 ms there).
- Plugin files are read through a 64 KB buffer: 4.35 s instead of 5.66 s for the same reads on the Vita's memory card.

### More stable
- A memory block freed twice is recognised and left alone instead of damaging memory; it is reported in the log.
- Memory checks found no damage in the test sessions; no failed allocations in the hardware sessions.

### Achievements and languages
- 481 achievements with a working trigger (of 660 planned), texts in English, German, French, Spanish and Italian; migration of existing progress was verified in Vita3K, not independently on physical hardware.
- Optional native trophies stay **off** unless switched on; nothing is written to the system's trophy list by default.
- Localized editions: add-on voices, wider menus and buttons for longer words. On a real Vita English, French and Italian
  were tested successfully (Italian needed one retry of "Prepare shaders"); German and Spanish are tested in the emulator only.

### Credits
- The community installation video by ALEX IS A DEAD MAN is now in the credits (main menu and [CREDITS.md](CREDITS.md)).

### Not changed
- Saves keep the original format. Existing compatible shader-cache entries can be reused; additional programs may still need compilation (see [UPGRADE-AND-ROLLBACK.md](../guides/UPGRADE-AND-ROLLBACK.md)).

Build number: shown as the version (05.89) in the LiveArea's information screen and in `build.txt`.
SHA256 of the package: `2cbfcbcd0408124884c62bece4c354ba5d2f77531e5b99aa09b6bbdffcd88ba8`.