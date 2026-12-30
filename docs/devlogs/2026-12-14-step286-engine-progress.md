# December 14, 2026 — STEP286: Beyond the first playable release

**Native engine optimization, real gameplay profiling, faster loading and broader language support.**

*Development snapshot: December 14, 2026, evening. Public release: v0.0.1 (p513). Latest physical test: p546, PS Vita OLED. Latest internal development build reported: p569. The newer changes described below are not a public release.*

[Back to README](../../README.md) · [Earlier physical hardware benchmarks (p530)](../technical/BENCHMARK_RESULTS.md) · [Public releases](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases) · [Previous devlog](2026-12-08-p205.md) · [Next devlog](2026-12-15-step288-character-architecture.md)

## What does this mean for the average player?

- **What improved:** Work after the first public release was focused on smoother movement, faster loading and less lag around characters. Some short tests were faster, but a real fight with guards could still slow the game badly.
- **What still needs work:** Support for more game languages, achievements and optional Vita trophies was being developed and tested. These were not all available in the public build yet.
- **Availability and testing:** At the time, v0.0.1 remained the public download. The newer changes were still under development.

Thank you to everyone who has tried the pre-alpha, shared feedback or followed the project. Getting Oblivion running on a Vita was the first milestone. Making it enjoyable to actually play is the next one.

## What is STEP286?

The project adapts the reconstructed original Oblivion engine for native ARMv7 execution on PS Vita. STEP286 is gradually replacing expensive parts of its graphics and CPU workload with hardware-specific implementations, rather than simply reducing graphics settings.

Native GXM drawing is already working on physical hardware, with vitaGL retained for unsupported operations and as a comparison backend. The longer-term aim is to specialize more of the existing engine for the Vita while preserving the original gameplay, quests, NPC behavior, physics and save compatibility.

## What real gameplay taught me

On December 14, p546 completed a 53-segment benchmark session on my physical OLED, with no failed save loads reported. These selected internal A/B measurements compare the combined STEP286 optimizations disabled and enabled **within p546**, not p513 against p569:

| Scene | Internal render scale | Disabled | Enabled |
| --- | ---: | ---: | ---: |
| Market District | 100% | 29.9 FPS | 31.7 FPS |
| Rindir's Staffs | 50% | 33.7 FPS | 37.3 FPS |
| Glenroy encounter | 50% | 10.6 FPS | 13.0 FPS |

These are short controlled diagnostic samples, not normal-play averages. Loading/menu frames are excluded; some draw and triangle counts differ between pairs. They do not measure GXM alone or guarantee these gains elsewhere.

Then I went shopping at Rindir's Staffs on the same Vita, stole something, and attracted the guards. The resulting slowdown was far more revealing than standing still in a benchmark. The renderer's heaviest recorded frame submitted about 845,000 triangles; some individual character updates exceeded 130 ms. Several loading stalls lasted tens of seconds.

That is exactly why ordinary gameplay matters. A good benchmark number is not enough if a few guards can make the game struggle. A new repeatable theft and guard-combat scenario now reproduces a real theft, natural guard arrival and combat in Vita3K; escape and the complete test sequence still require validation.

## Engine changes under development

### Less redundant graphics work

The original lighting path draws some geometry repeatedly for different highlights. p555 experiments with combining highlights from two or three lights into one pass.

| Vita3K test scene | Draws/frame before → after | Triangles/frame before → after |
| --- | ---: | ---: |
| Dungeon | 773 → 718 | 224,191 → 188,327 (−16.0%) |
| Glenroy | 1,108 → 967 | 461,576 → 401,725 (−13.0%) |
| Market | 146 → 146 | 107,806 → 107,806 |

The sampled image comparison differed by at most one intensity step out of 255. The Rindir performance comparison was invalid because an arrest dialogue was open; it is not included. The merge remains opt-in pending physical testing. Reduced geometry is not a measured FPS gain.

Another change (p557/p558) copies moving character geometry once per frame instead of repeatedly copying the same vertices for different passes. All 792 checked copies matched in the emulator and the comparison image was identical. The real gameplay session had copied up to roughly 1.1 MB per frame; the actual hardware saving remains to be measured.

### Smoother NPC processing and crime

Some periodic distant-NPC updates were taking hundreds of milliseconds. An existing time-budgeted update path spreads the work over multiple frames. Earlier hardware tests in sessions 48 and 51 improved the slowest 5% of frame times from 116.7 to 91.2 ms and 114.4 to 94.8 ms respectively. The development build now enables this approach by default; the integrated version needs testing.

Profiling also identified an expensive crime-alarm operation: one witness update spent 105 ms in the alarm code in Vita3K. The old code computes complete paths just to determine whether a route exists. p568 experiments with a cheaper reachability check and reuse of results. An old-versus-new comparison is running to verify equivalent behavior. The intention is not to disable AI, remove guards or make crime easier.

### Faster file access

The main game file uses about 34 MB of data, but frequent seeks discard the C library's 64 KB read buffer. Analysis of recorded access patterns estimates roughly 137 MB of underlying reads. The estimate is not a measured byte count from the storage device.

A standalone direct-read test on the Vita took 6.2 seconds, compared with about 10–11.5 seconds of disk reads in actual previous startups. The new in-engine direct-read path loads the same amount of data without errors in emulator comparisons. The next physical test will measure the real startup and loading impact; a standalone I/O test does not establish a whole-game loading speedup.

### Water that isn't visible

The engine can calculate open-water waves even when no water is visible, including areas of the Market District. On p546, frames with wave simulation had a median 7.7 ms spent starting/ending rendering passes, compared with 0.3 ms without it. Part of that difference may be GPU waiting.

p569 introduces a visibility-based check to avoid unnecessary wave simulation. Rain ripples are unchanged. Water below the ground may still be considered visible. This change is built but not yet validated, and the full 7.4 ms difference should not be treated as a predicted saving.

Further priorities include draw preparation, material and shader state caching, culling, animation and skinning, ARM NEON, multicore scheduling, memory efficiency and asset streaming. These are development targets, not promises of a particular frame rate.

## One port, five languages

The development version is being tested with original English, German, French, Spanish and Italian game data. The goal is **one VPK** and a preparation tool that identifies the user's installed edition from its content.

The work includes localized menus, fonts and accented characters, longer labels, DLC voice lookup and translated achievement/reward text. Spanish and French emulator tests exposed layout issues that are being corrected; voice coverage and the full five-language regression are still pending. The port is not adding new voice dubs where the original edition did not provide them.

The public p513 installation requirements have not changed. Broader language compatibility is not yet a released feature.

## Achievements, rewards and optional Vita trophies

The internal Achievement Journal is also expanding. The latest internal audit reports **660 catalogue definitions, 481 with implemented unlock triggers**, up from 407 implemented triggers earlier today. The remaining 179 are pending, and many implemented triggers still need individual validation. These are development figures, not a claim that every achievement can already be earned.

New challenges include Onion Breath, Night Owl and Moonlit Ruins. Tourist and Door to Madness now have distinct objectives, with entry to the Shivering Isles and defeating the Gatekeeper respectively tested in the emulator. The plan includes meaningful rewards and optional cosmetic unlockables while keeping the default Classic experience intact.

A separate experimental native trophy pack contains 110 definitions, with optional NoTrpDrm integration and an internal journal fallback. System trophy registration and unlock behavior still require physical validation. Additional trophy sets are a research question, not a confirmed feature. There is no planned PSN synchronization or firmware-limit patching.

## What's next?

A 35-section rehearsal of the next hardware suite completed in Vita3K with no failed memory allocations reported. The expanded 38-section version adds the water comparison and still needs its own rehearsal. Further theft, image-comparison, achievement, localization and trophy tests are in progress.

The first priority remains stable 30 FPS in representative real gameplay on physical hardware, followed by higher frame rates wherever feasible. 40–60 FPS is a long-term ambition, not an announced performance result. Emulator correctness tests and real Vita performance measurements are deliberately kept separate.

**No new VPK, release date or compatibility guarantee is being announced here.** The current public download remains v0.0.1 (p513). This is still my personal hobby project alongside nursing school. Thanks for being part of the journey, and remember to save often. 🐇

*Technical basis: internal p546 physical OLED session 6 benchmark summary and session 7 gameplay logs; earlier physical NPC-budget A/B measurements; internal STEP286 emulator and development reports through p569, as of December 14, 2026. Raw private logs and game assets are not included in this update.*
