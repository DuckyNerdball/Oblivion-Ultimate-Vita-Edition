# Release notes

**Language / Sprache / Langue / Lingua / Idioma:** [English](RELEASE-NOTES.md) · [Deutsch](../languages/DE-RELEASE.md) · [Français](../languages/FR-RELEASE.md) · [Italiano](../languages/IT-RELEASE.md) · [Español](../languages/ES-RELEASE.md)

[Download v0.0.3](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.3) · [Release devlog](../devlogs/2026-12-20-v0.0.3-stability-release.md)

## v0.0.3 Pre-Alpha (experimental, unstable)

Build **p983** (release candidate 5; stability release). Package: `Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk`. Windows preparation tool: version **3.1**.

Same rules as before: unofficial, no game files included, save often in several slots.

### If you used the Windows tool version 3 with movies
v0.0.3 never plays movies, so the converted movies cannot crash it. With an **older** game build, a New Game could crash when the
movies made by tool version 3 were present. If that happens: delete the folder `ux0:data/oblivion/Data/Video` and remove the line
`VITA_MOVIES=1` from `ux0:data/oblivion/env.txt`. Tool version 3.1 does both for you when you run it on the same destination folder
again (it only removes the movies it made itself and never changes your game folder). Movies may return in a later version.

### Windows preparation tool 3.1
- Movies are no longer converted unless you ask for it; movies it made before are removed from the prepared folder (never from your game folder).
- It now comes with `known-files.txt` and compares your files with the known original Steam files. Unknown or different files are only
  reported, never refused, so other releases with small differences still work. Verified: Steam Game of the Year with the Deluxe add-ons.
  GOG Game of the Year: reported to work by players, not verified by the project.

### Shader preparation
"Prepare shaders" now builds 132 programs instead of 114: 18 more for the highlight fold (highlights drawn in the same pass as the
surface, on by default). A first start without a shader cache takes correspondingly longer.

### Fixed
- **GPU crash in the Oblivion gate tower at Kvatch** (seen on the OLED with RC3 after about 40 minutes): when video memory was too
  fragmented for a texture, the texture kept pointing at freed memory and the graphics chip read it. Such a texture is now drawn black
  until it can be loaded, the resolution stops changing for a minute after a failed allocation (every change needed new screen-sized
  buffers), and a failed allocation waits at most 50 ms instead of up to four seconds (the near-0 fps lag before the crash).
  When a large texture still finds no room (seen late in a long session), the game keeps the smaller copy it already has instead of
  crashing (OLED: 56 minutes of play with such moments, no crash, nothing visibly wrong).
- **Rainbow-coloured noise on some walls** (jail, seen with RC3): compressed textures whose memory grew level by level could end up
  half a block off; such memory is now moved to a correct boundary.
- **Crash after serving time in jail** (seen once after about an hour of play, after a failed lockpick in a small jail): a deleted crime
  stayed in a guard's alarm list.
- **Characters' bodies were never freed** after they had made a sound you heard: memory grew during long sessions until the game
  crashed. On a real Vita: 0 bodies left over in the memory test (before: up to 18 per character).
- **Crash when memory ran out for a sound** (a long session in the Cheydinhal Mages Guild); a failed allocation now skips the sound,
  reads the file in small pieces or shows a replacement texture that is reloaded later, instead of crashing.
- **Dialogue topics:** the selection can no longer get stuck on the scroll bar.
- **Left stick held straight forward could walk diagonally** (community report). Holding the left stick straight forward no longer walks diagonally (checked on OLED and Slim; on the Slim the push sits near the snap edge, so the angle gets fine-tuned in v0.0.4).
  OLED: 0 of 111 samples drift (before: 86 of 87); Slim: median drift 0 degrees with the new setting.
- A rare hang when a helper thread could not start; a door crash after a resisted arrest; a damaged read of `Oblivion.esm` now stops
  with a message before anything is saved.
- No movies are played (see above).

### Tested on a real PS Vita
All with release candidates of this version; the build number and its check ("identity agrees") are in every log.

| Test | OLED (this exact build, p983) | Slim (release candidate 2, p934, plus a start-up check on the final build p983) |
|---|---|---|
| Clean installation with the Windows tool 3.1, first start | not tested (installed over the previous candidate) | passed |
| "Prepare shaders": 132 programs, 2 with a simplified stand-in, none without a result | passed | passed (final build p983) |
| New Game reaches the character creation, movies skipped | passed | passed |
| Scripted Kvatch route (camp, Oblivion gate, tower, halls) twice, memory logged | complete, no crash, no failed allocation | not tested |
| Free play | 56 minutes: Market fight, jail and serving time, long fast travels, main quest, Oblivion plane, Leyawiin, jail again; no crash | 60 minutes: New Game, jail twice (served once, broke out once), Shivering Isles, fights, fast travel; no crash, no failed allocation |
| Faces | normal (Kvatch camp) | normal |
| Start-up check on the final build (p983) | (the runs above) | passed: build check agrees, movies switched off, New Game reaches the character creation, own save loaded and played, no failed allocation |

Late in the OLED free play (minutes 32-44) video memory was fragmented: some large textures could not grow and kept their smaller copy;
nothing looked wrong and the game did not crash. Measured frame rate in that session: median 19 FPS, slowest tenth 9, fastest tenth 30.

### Tested only in the emulator (Vita3K)
- Updating over v0.0.2 keeps settings, achievement progress (11 of 11) and the shader cache.
- The 17-door memory test with sound.
- The jail fix's own check (a crime deleted while a guard still lists it): passed.

### Known issues
- **Low frame rate with many people around and in fights** (OLED free play: 1-2 FPS in a large Market fight; the Slim drops too when
  many characters are near). This is the main work for v0.0.4.
- **White speckles on some rug edges** (OLED and Slim). Cosmetic; cause under investigation.
- **Very low frame rate in the character creation** while turning or editing the face, until the character is named; normal again
  afterwards (about 30 FPS in the prison cell). It has always been like this; work on it is planned for v0.0.4.
- **New Game skips the intro movies** (no movie is played in this version).
- **Long loading screens** remain: in an hour of play, the longest waits were 35-55 seconds (fast travel into busy places).
- **Frame rate compared with v0.0.2: not measured.** No scene has been measured on a real Vita with both v0.0.2 (p589) and this
  release's code, so no gain or loss is claimed:

  | Scene (OLED) | v0.0.2 (p589) | v0.0.3 | Change |
  |---|---|---|---|
  | Imperial City Market (shop, theft scene, 50 %) | 34.2-50.9 ms per frame (walk to guards) | not measured | unmeasured |
  | Rindir's Staffs upstairs | 109.1 ms (100 %), 48.6 ms (50 %) | not measured | unmeasured |
  | Dungeon | not measured | not measured | unmeasured |
  | Free play, median | not measured | OLED 19 FPS (slowest tenth 9, fastest tenth 30; 56 min, p983) | unmeasured |

  This is a stability release; it adds no frame-rate work. Free-play numbers depend on where you go and are not comparable between sessions.

Build number: shown as the version (09.83) in the LiveArea's information screen and in `build.txt`.
SHA256 of the package: `8e47546939d8ae88d5a52ec0a09996700c8be7bc2f93c702d5af3493b6e8af39` (same file as the tested release candidate, renamed).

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