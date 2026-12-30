# December 16, 2026 — STEP288: Better controls, smarter rendering and real hardware testing

*Development update — internal builds up to p754; physical hardware results from p747. The public release remains v0.0.2 (p589). This is not a new release.*

[Back to project](../../README.md) · [Previous devlog](2026-12-15-step288-character-architecture.md) · [Technical glossary](../technical/TECHNICAL-GLOSSARY.md) · [Next devlog](2026-12-17-step288-memory-and-hardware-testing.md)

## What does this mean for the average player?

- **What improved:** Walking straight forward with the left stick worked correctly in the OLED test. Two known startup crash causes were also addressed in the internal builds.
- **What still needs work:** Some graphics changes improved certain scenes, but not every change made the game faster. Crowds and fights still slowed it down, and a longer prison session ended in a crash.
- **Availability and testing:** These were development tests, not a new download. At the time, v0.0.2 remained the public version.

## The short version — for everyone

Today was mostly about making the port more reliable, finding out what actually slows it down on a real Vita, and addressing feedback from players.

- **Analog controls:** A community report described the character unexpectedly walking diagonally while the left stick was held forward. The correction passed our OLED hardware test, while deliberate diagonal movement still works.
- **Stability:** Two startup-crash causes were investigated and corrected in the internal builds. We also added protection against incomplete game-data reads so the game can stop safely rather than continuing with missing records.
- **Graphics:** Some new rendering techniques dramatically reduce the work sent to the GPU. However, fewer draw calls do not automatically mean more FPS. Testing showed which techniques help and which should remain experimental.
- **Real gameplay:** Exploration, fast travel, music, saving, combat, arrest and prison gameplay all ran during a manual OLED session. Serving the prison sentence eventually caused a crash; the logs point toward a memory-allocation issue that is still being investigated.

The OLED is now my primary development and testing device. Slim compatibility remains part of the project, with its remaining checks deferred until a later validation phase.

## Technical progress

### Stability and data integrity

A p726 Slim startup crash was traced to background I/O threads using synchronization primitives without the necessary pthread initialization. The first correction exposed undersized pthread stacks; p740 addresses both issues by using proper pthreads with checked stack configuration and 64 KiB helper stacks.

The p747 build also adds bounded read retries and detection of incomplete master-file loading. Fault-injection tests in Vita3K demonstrated recovery from a simulated transient failure and a safe stop before save loading if the data remained incomplete. A physical OLED smoke test completed all five segments, loaded the expected 89,558 base-game forms and exited normally. Recovery from an actual card-read fault on hardware is not yet demonstrated.

### Rendering — 41 controlled A/B test segments

The p747 OLED folding/batching suite completed 41 segments and 12,300 measured frames without crashing. The following are selected fixed-camera samples, not whole-game averages. Resolution was fixed within each comparison and the frame cap disabled for measurement.

| Scene | Render scale | Baseline FPS | Combined candidate FPS |
| --- | ---: | ---: | ---: |
| Glenroy | 100% | 15.1 | 14.4 |
| Glenroy | 50% | 19.9 | 24.1 |
| Dungeon02 | 100% | 19.9 | 17.8 |
| Dungeon02 | 50% | 25.3 | 30.3 |
| Rindir | 50% | 27.7 | 30.2 |

In Glenroy, the combined folding and batching candidate reduced submitted draws from **805 to 360 per frame (55.3%)**. At full render scale the GPU could still become slower. The highlight fold alone improved frame times across the tested views, including at 100% scale. This is why the next experiment separates that optimization from techniques that are beneficial mainly when CPU submission limits the frame.

New adaptive policy candidates through p754 are being tested. An experimental character-occlusion path is also under development to avoid unnecessary drawing and animation behind walls; visual correctness and performance require physical hardware validation. These are not new default settings. Shader preparation and fallback appearance remain part of the validation.

### Analog input — hardware evidence

In the filtered straight-forward samples, the old behavior produced unintended sideways movement flags in 86 of 87 samples. With the 8° directional snap, this fell to **0 of 111 samples**. Intentional diagonal inputs were preserved in the automatic test. The complete 30-segment suite passed on OLED; the Slim confirmation remains pending.

### Longer sessions and memory

A near-18-minute manual gameplay session with the normal performance profile ended while leaving prison after serving time. A 512 KiB allocation failed despite roughly 77.5 MiB of aggregate free heap space, suggesting fragmentation or another allocation constraint. The dump requires further analysis before assigning a definitive root cause. Some abnormal materials and nearby tree LOD appearance were also reported.

NPC-heavy combat remains around 15–20 FPS in observed Market gameplay; much of the prison session was near 30 FPS with adaptive resolution. These observations are not proof of sustained 30 FPS at native scene resolution.

## What's next?

- Validate the new adaptive rendering policy and character visibility work on the OLED, including moving gameplay.
- Investigate prolonged-session memory pressure, asset loading and the prison transition crash.
- Continue modular Vita-oriented engine improvements alongside smaller measured optimizations, preserving gameplay and visual quality.
- Keep unvalidated rendering experiments disabled until the performance and visual evidence supports them.

My long-term goal is still to finish the port and achieve at least a stable 30 FPS during representative gameplay, including demanding scenes. I am developing this alongside nursing school, so I cannot promise a timeline or guaranteed support. The current public build remains an unstable pre-alpha.

Thank you for the feedback, testing and encouragement. The aim is not just to make Oblivion boot on Vita, but to make it genuinely enjoyable to play. ❤️🐇

*Technical basis: internal p726–p754 development reports; physical p747 OLED sessions 7–9 and manual gameplay logs on December 16, 2026. Vita3K results establish functionality only, not hardware performance. See [credits](../project/CREDITS.md). No new VPK or game assets are included in this update.*
