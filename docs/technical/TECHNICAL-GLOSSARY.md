# Technical glossary — what it means for players

**Language / Sprache / Langue / Lingua / Idioma:** [English](TECHNICAL-GLOSSARY.md) · [Deutsch](../languages/DE-TECHNICAL.md) · [Français](../languages/FR-TECHNICAL.md) · [Italiano](../languages/IT-TECHNICAL.md) · [Español](../languages/ES-TECHNICAL.md)

[Home](../../README.md) · [Physical benchmarks](BENCHMARK_RESULTS.md) · [Development archive](../project/DEVELOPMENT-HISTORY.md)

These explanations describe technologies and engineering directions, not a claim that every optimization is already released. See the [p1300 development update](../devlogs/2026-12-25-p1300-native-renderer.md) for the December 25 interior-rendering experiment, and the [end of December devlog](../devlogs/2026-12-30-end-of-december.md) for the latest CPU and terrain work.

| Term | Plain-language explanation | Technical meaning |
| --- | --- | --- |
| Native ARMv7 | Runs directly on the Vita rather than streaming from a PC. | Engine code compiled for the Vita CPU architecture. |
| GXM | Communicates directly with Vita graphics hardware. | Vita GPU API; the port also uses vitaGL where appropriate. |
| Native renderer | Draws the rooms directly on the Vita's graphics chip instead of translating PC graphics instructions. | In p1300, interior geometry is prepared on PC in GPU-native format. |
| Baked lighting | Some lighting work is done before the game starts, so the Vita has less to calculate. | Lighting data is prepared offline for the native interior renderer. |
| CPU bottleneck | The main processor is now the part that holds up the next frame. | In the p1300 fixed-view test, CPU main-thread work was the limiting factor. |
| Uncapped benchmark | Removes the FPS limit temporarily to measure available speed. | Test conditions differ from normal play, which is capped at 30 FPS. |
| Draw call | A request to draw an object or part of it. | CPU submission of graphics commands and associated state. |
| Lighting-pass merging | Avoids drawing the same surfaces repeatedly where possible. | Combines compatible passes; must preserve visual output and may trade CPU work for GPU work. |
| GPU skinning | Lets the graphics chip help animate character meshes. | Bone-weighted vertex transforms performed by GPU; an engineering direction, not a confirmed public feature. |
| NEON / SIMD | Handles several calculations together. | Vector instructions on the ARM CPU. |
| Render thread | Gives graphics preparation and submission a dedicated worker. | Separates engine work from render command execution. |
| CPU/GPU overlap | Keeps processor and graphics chip working concurrently where possible. | Reduces idle time and synchronization overhead. |
| Asset compilation | Prepares game resources ahead of time. | Offline conversion or packing of owned assets into runtime-friendly formats; a development direction. |
| Streaming | Loads parts of the world as they are needed. | Asynchronous I/O, resource scheduling and memory lifetime management. |
| FaceGen | Character faces and facial changes. | Mesh, texture and morph-data generation and caching. |
| Shader | A small graphics program controlling appearance. | Vertex/fragment programs used for geometry, lighting and materials. |
| Persistent shader cache | Reuses previously prepared graphics programs. | Stores compiled programs across launches. |
| Frame pacing | Makes motion feel more even. | Distribution of frame times; p95/p99 show slow-tail behavior. |
| 1% lows | Indicates performance in the slowest portion of a test. | A frame-time-derived measure; exact methodology is defined in each benchmark. |
| Adaptive resolution | Reduces 3D detail temporarily to help performance. | Changes internal scene scale in response to performance. |
| LOD | Distant objects use simpler representations. | Level of detail, controlling complexity by distance or screen size. |
| A/B benchmark | Compares the same scene with a setting off and on. | Controlled workload comparison; repeatability and visual equivalence matter. |
| Vita3K | PC emulator used to test Vita software. | Useful for functional checks; does not establish physical FPS. |
| Pre-alpha | Early experimental version. | Features and stability are incomplete; no complete-playthrough guarantee. |

## How to read future development updates

Each major change should explain **what changed**, **what it means for players**, **what was measured**, and **what remains unverified**. Physical tests and emulator tests are separate. A faster scene does not prove a faster whole game. A completed script does not automatically validate every gameplay action.

