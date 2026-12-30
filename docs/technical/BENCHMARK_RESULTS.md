# Physical PS Vita benchmark results

**Language / Sprache / Langue / Lingua / Idioma:** [English](BENCHMARK_RESULTS.md) · [Deutsch](../languages/DE-TECHNICAL.md) · [Français](../languages/FR-TECHNICAL.md) · [Italiano](../languages/IT-TECHNICAL.md) · [Español](../languages/ES-TECHNICAL.md)

> [!NOTE]
> This report preserves the December 14 benchmark results. For later experimental results, see the [December 25 p1300 native-renderer update](../devlogs/2026-12-25-p1300-native-renderer.md) and the [December 30 end-of-month update](../devlogs/2026-12-30-end-of-december.md). For current downloads, see the [project homepage](../../README.md).

## December 14, 2026 — STEP286: native GXM hardware milestone

**Experimental development update, not a new release.** At the time, the public version was [v0.0.1 (p513)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.1). p530 is a private development build with a native GXM draw backend, vitaGL fallback and additional engine optimizations. These measurements are from a real PS Vita OLED, not Vita3K.

### Test configuration

| Setting | Value |
| --- | --- |
| Hardware | Same physical PS Vita OLED |
| CPU / GPU | 444 / 222 MHz |
| Bus / crossbar | 222 / 166 MHz |
| Engine heap | 288 MB |
| Display | 960 × 544 |
| Internal render scale | Fixed 100% or 50% in uncapped comparison segments |
| Performance configuration | VITA_PROFILE=performance; VITA_PHASE_STATS=1; VITA_MEM_EXTERIOR_PURGE_MB=100; VITA_LARGE_POOL_MB=32 |
| Sampling | 160 gameplay frames per stationary segment after 2 seconds of warm-up; loading/menu frames excluded |
| Build identities | p513 e1d8957; p530 473a267; executable and packaged build identity agree |

50% scale means half the linear scene resolution, approximately one quarter of the native pixel count, not half the pixel count. The display/UI resolution is distinct from scene resolution. The tests use experimental performance settings, including disabled shadows and grass, rather than maximum PC graphics settings. Ordinary AI was frozen for the still segments; combat AI was not necessarily disabled. Tests were sequential rather than randomized: battery charge varied, and reported temperatures were approximately 30–31°C. Clock rates remained consistent in the recorded segments.

### Completed sessions

| Suite | Build | Session | Segments completed | Failed save loads |
| --- | --- | ---: | ---: | ---: |
| STEP286 | p530 | 3 | 41/41 | 0 |
| Ceiling286 | p530 | 4 | 33/33 | 0 |
| Ceiling286 | p513 | 5 | 33/33 | 0 |
| Total | | | **107/107** | **0** |

Completion does not establish that every comparison has equivalent workload, that the whole game is stable, or that all graphical output is correct.

### 1. Within-build A/B: STEP286 optimizations disabled vs enabled

| Scene | Scale | Off FPS | On FPS | FPS change | Frame time off → on |
| --- | ---: | ---: | ---: | ---: | ---: |
| Market | 100% | 29.4 | 31.9 | +8.5% | 34.0 → 31.4 ms |
| Market | 50% | 33.6 | 33.8 | +0.6% | 29.7 → 29.6 ms |
| Rindir | 100% | 9.6 | 10.6 | +10.4% | 103.7 → 94.5 ms |
| Rindir | 50% | 21.7 | 30.3 | +39.6% | 46.1 → 33.0 ms |
| Glenroy | 100% | 7.1 | 7.4 | +4.2% | 140.9 → 134.3 ms |
| Glenroy | 50% | 9.8 | 12.2 | +24.5% | 101.8 → 82.1 ms |
| Cyrodiil | 100% | 19.0 | 21.6 | +13.7% | 52.7 → 46.3 ms |
| Cyrodiil | 50% | 27.0 | 29.1 | +7.8% | 37.1 → 34.3 ms |

The STEP286 suite reports 15/15 A/B workload checks as equivalent under its tolerances. Draw counts and triangle counts can vary slightly, including as a result of light clipping. These are combined optimization results within p530, **not** p513-to-p530 speedups or gains attributable solely to GXM.

Selected isolated tests:

| Optimization | Scene / scale | Off FPS | On FPS |
| --- | --- | ---: | ---: |
| Direct GXM | Rindir / 100% | 9.8 | 10.6 |
| Direct GXM | Glenroy / 100% | 7.4 | 7.5 |
| Direct GXM | Glenroy / 50% | 12.4 | 12.4 |
| FaceGen optimizations | Glenroy / 50% | 9.8 | 12.3 |
| Light clipping | Glenroy / 100% | 7.2 | 7.5 |

Native GXM is working on physical hardware, but its isolated gains are modest in these samples. The combined engine changes are important.

### 2. Public p513 vs experimental p530 — uncapped, ordinary AI frozen

| Scene | Render scale | p513 FPS | p530 FPS | FPS change |
| --- | ---: | ---: | ---: | ---: |
| Dungeon | 100% | 15.9 | 16.5 | +3.8% |
| Dungeon | 50% | 18.2 | 20.5 | +12.6% |
| Cyrodiil | 100% | 18.6 | 21.7 | +16.7% |
| Cyrodiil | 50% | 26.6 | 31.6 | +18.8% |
| Market | 100% | 29.9 | 31.8 | +6.4% |
| Market | 50% | 35.0 | 35.6 | +1.7% |
| Rindir | 100% | 9.7 | 10.6 | +9.3% |
| Rindir | 50% | 21.5 | 28.6 | +33.0% |

### 3. Public p513 vs experimental p530 — uncapped, AI active

| Scene | Render scale | p513 FPS | p530 FPS | FPS change |
| --- | ---: | ---: | ---: | ---: |
| Dungeon | 100% | 15.9 | 16.5 | +3.8% |
| Dungeon | 50% | 18.3 | 20.8 | +13.7% |
| Cyrodiil | 100% | 15.5 | 19.0 | +22.6% |
| Cyrodiil | 50% | 27.2 | 32.1 | +18.0% |
| Market | 100% | 25.5 | 27.4 | +7.5% |
| Market | 50% | 24.0 | 25.0 | +4.2% |
| Rindir | 100% | 9.7 | 10.6 | +9.3% |
| Rindir | 50% | 21.7 | 28.3 | +30.4% |

Percentages use rounded FPS from the original summaries; they are descriptive single-run measurements, not statistically established speedups. The four locations above have matching recorded camera directions, but geometry counts are not always identical. For example, Rindir at 50% submitted 459 draws / 381,716 triangles on p513 versus 468 draws / 406,883 triangles on p530 in the frozen-AI segment. Market at 50% matched at 147 draws / 109,516 triangles. Outdoor 100% had five excluded quest-menu frames on p530. Outdoor runs also include substantial frame-time spikes. These limitations matter when interpreting the results.

### 4. Glenroy — excluded from cross-build speedup claims

| Uncapped 50% scale | p513 | p530 |
| --- | ---: | ---: |
| FPS | 33.0 | 13.9 |
| Draws/frame | 187 | 1,059 |
| Triangles/frame | 62,832 | 404,606 |
| Camera direction (rounded) | 0.06, 1.00, -0.04 | -0.03, 1.00, -0.04 |

The workloads differ substantially. The underlying reason has not been established. These results cannot establish either a regression or an improvement at equivalent workload. Future tests should verify camera, visibility, actor/quest state and scene workload before comparing builds.

### 5. Frame-time and bottleneck observations

| Example | Measurement |
| --- | --- |
| Rindir p530, frozen AI, 100% → 50% | 94.5 → 34.9 ms/frame; GPU back-pressure 82.9 → 0.4 ms/frame |
| Market p530, 50%, frozen → active AI | 28.1 → 39.9 ms/frame |
| Market p530, 50%, frozen AI | 35.6 FPS; 40 FPS would require 25 ms/frame |
| Outdoor p530, active AI, 50% | 32.1 average FPS, but 1% low 8.7 FPS |
| Rindir p530, STEP286 50% off → on | 1% low 19.5 → 26.8 FPS |

GPU back-pressure measures CPU waiting in GXM scene calls, not total GPU execution time. Lower resolution substantially helps Rindir, but remaining CPU-side costs still matter. Market indicates a significant AI/engine cost. Stable performance requires improving frame-time consistency, not only average FPS.

The ceiling suite also exercised 30, 40 and 60 FPS caps. A selected Market 40 FPS segment reached 37.1 FPS on p530 versus 37.9 on p513; this is not evidence that p530 achieves stable 40 FPS or that it is faster in every segment. No 50–60 FPS hardware milestone is claimed here.

### 6. Observations and next work

During the p530 OLED session I observed smoother-looking gameplay and a sharp image at full render scale, with visible changes when the benchmark switched resolution. Music played continuously but had slight audible crackling; its cause is unknown. Loading remains slow in some transitions. Long-session stability, ordinary gameplay, save compatibility and Slim validation for the new build still need further testing.

Development priorities include draw preparation, redundant state elimination, point lighting, NPC processing, physics, animation, safe CPU/GPU overlap, loading and audio quality. The primary target remains stable 30 FPS, with 40 FPS and eventually 50–60 FPS in lighter scenes as ambitions, not promises.

### Evidence and limitations

Compiled from the developer's three hardware-session summaries and accompanying logs dated December 14, 2026. Raw diagnostic logs and original game assets are not published here. The report is preliminary and not independently replicated. No emulator FPS is included. Later development builds are not represented in these measurements.

The project is an unofficial hobby experiment, built on existing community work; see [credits](../project/CREDITS.md) and [third-party notices](../../THIRD_PARTY_NOTICES.md). No new VPK, release date or commitment to future updates is announced by this report.
