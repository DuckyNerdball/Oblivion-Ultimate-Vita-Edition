# December 15, 2026 — STEP288: The next frontier is character rendering

**From a playable native port to a progressively specialized Vita engine.**

*Evening development snapshot. Public release: v0.0.2 (p589). Latest physical test: p610 on PS Vita Slim. Latest confirmed internal build in this report: p620. The following development work is not a new release.*

[English](2026-12-15-step288-character-architecture.md) · [Deutsch](2026-12-15-step288-character-architecture-de.md) · [Français](2026-12-15-step288-character-architecture-fr.md) · [Italiano](2026-12-15-step288-character-architecture-it.md) · [Español](2026-12-15-step288-character-architecture-es.md)

[Back to project](../../README.md) · [Previous devlog](2026-12-14-step286-engine-progress.md) · [Public release notes](../project/RELEASE-NOTES.md) · [Technical glossary](../technical/TECHNICAL-GLOSSARY.md) · [Next devlog](2026-12-16-step288-hardware-progress.md)

## What does this mean for the average player?

- **What improved:** Version v0.0.2 added support for five game languages and a new PC preparation tool. Some areas could already feel smooth on a real Vita.
- **What still needs work:** Fighting guards or meeting several characters could still make the game much slower. Internal combat tests were encouraging, but the earlier crash and freezing problems were not proven fixed.
- **Availability and testing:** Work started on a faster way to draw characters without changing the original quests, combat or game world. This new work was not a public update yet.

Today v0.0.2 went public with Preparation Tool V3, five-language support and previously tested engine improvements. Thank you to everyone following the project, trying the pre-alpha and reporting problems. I am still working on this alongside nursing school. Tonight, an accidental trip to prison became one of our most useful performance investigations. 🐇

## The short version — what we actually learned

- Parts of Cyrodiil are already playable at or near the 30 FPS cap on real Vita hardware, including movement, not just standing still.
- Characters and combat are major remaining bottlenecks. In the same prison interior, performance dropped from around 30 FPS to about 13–15 FPS when two guards engaged the player.
- An internal build survived repeated real combat and door transitions on the Slim. The original freeze/crash investigations remain open.
- Benchmarks now check whether the player actually moves, turns, changes location or attacks.
- The next architectural initiative is an experimental Vita-native character renderer, alongside the existing renderer as a fallback. It is an engineering goal, not an implemented performance breakthrough yet.

<div align="center">
<img src="../images/v0.0.1/goblin%20fight.png" width="650" alt="Historical physical Vita combat photograph">
<p><em>Earlier p513 hardware photograph — illustrative, not a capture of today's prison test.</em></p>
</div>

## Physical hardware: three p610 Slim sessions (HW-7)

Following an earlier p600 crash on a shop exit, p610 corrects a test that attempted to activate a door belonging to another interior. It also retains the interior just left during a memory cleanup instead of immediately releasing it. The original p589 sustained freeze and the subsequent p600 native crash are distinct incidents.

| Session | Observed outcome | Interpretation |
| --- | --- | --- |
| 7 — natural arrest | Correct office clerk and exit door; no crash; bounty remained zero, no combat | Useful transition test, invalid as a post-combat crash reproduction |
| 8 — forced arrest, new cleanup | Three combat/exit cycles; 87 attacks, four kills; no crash or sustained freeze | Positive hardware stability evidence; manual Circle input needed during an unexpected exterior dialogue |
| 9 — forced arrest, old cleanup | 42 attacks, two kills, one successful exit; no crash; unexpected imprisonment stopped the suite | Partial comparison only; old cleanup also survived one transition |

All runs used the internal p610 build with the performance profile, adaptive rendering, 30 FPS cap and ARM 444 MHz / GPU 222 MHz. Session 8 reached the scripted completion message and normal exit, although the exported summary retained an INCOMPLETE header.

The p610 cleanup was confirmed active in session 7: 162 MB to 155 MB heap use, zero buffered interiors released, retaining the departed interior. Session 9 confirmed the old behavior: 177 MB to 160 MB, one buffered interior released. The cause of the earlier crash is **not established**; the corrected door path, cleanup and combat conditions all matter. No claim of a resolved crash or freeze.

### Actual combat, not idle benchmark scores

| Round | Attacks | Kills | FPS | Draws/frame | Triangles/frame |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 27 | 2 | 22.3 | 236 | 235,420 |
| 2 | 25 | 1 | 18.9 | 368 | 352,010 |
| 3 | 35 | 1 | 16.0 | 418 | 496,109 |

The three session 8 combat samples used adaptive scales around 50–70%. Existing bodies remained in the room and workload/camera angle changed, so the rounds are not controlled optimization comparisons. Rising geometry and draw counts motivate further work on living and dead characters, without removing them from the world.

## The unexpected prison benchmark

In session 9 the automated dialogue handler accidentally selected imprisonment. The player reached The Bastion, cell 0002C17C. The new cross-cell safety check stopped the script instead of activating the shop door from jail.

I then tried the lockpicking system manually. The cell had been running at the 30 FPS cap; after a failed lockpick attempt two guards engaged me and performance dropped to roughly 13–15 FPS. The game was closed manually, not by a crash.

At the same observed 70% render scale, the logs show a large increase in character work. One combat RHI window (120 frames) recorded:

| Metric | Physical Slim, p610 |
| --- | ---: |
| Frame time | 72.7 ms (13.8 FPS) |
| Render thread busy time | 62.7 ms/frame |
| Draw calls | 503/frame |
| Native GXM draws (developer analysis) | 471/frame |
| Bone-palette uploads | roughly 79/frame in combat |

The render thread occupies most of this measured frame interval. AI is also more expensive during combat; the render thread's busy time is not a pure GPU execution timer and overlapping CPU/GPU timings must not simply be added together. The prison observation is a real hardware finding, not a fixed-camera A/B experiment. At 30 FPS the entire frame budget is only 33.3 ms.

**For players:** a small room can be fast until enemies become active. Instead of making the room uglier or deleting guards, the aim is to make the same characters substantially cheaper to animate and draw.

## Engineering: fewer passes, better tests

Early STEP288 counters identify about 44 extra draw submissions and roughly 57–78k submitted triangles for a close guard in a controlled dungeon scene in Vita3K. Repeated ambient/diffuse, specular and texture passes redraw the same geometry. An experimental AD3 + texture pass fold is implemented, but vertex-colour differences remain unresolved. It stays disabled by default; reduced work in the emulator is not a physical FPS result.

The p615/p616 benchmark harness now records movement distance, camera turning, cell changes and attacks, with minimum-activity assertions. The p616 emulator validation correctly rejected a deliberately idle segment and passed walking, camera turning and a door transition. Short and extended gameplay suites are being built; the extended p617 test still has a loop-15 failure under investigation.

p620 compiles with explicit arrest policies (stop, resist or pay) and cell assertions. The generic dialogue handler must not blindly select arrest options. Validation of the new policy, including localized dialogue, remains necessary.

## The architectural initiative: a native character subsystem

Instead of replacing the entire engine at once, the new track is to replace measured bottlenecks one subsystem at a time. The existing engine remains the reference and fallback; functioning gameplay code need not be rewritten merely because it is old.

The first candidate is a separate, opt-in character rendering path designed around native GXM. Research includes direct reuse and adaptation of relevant OpenSK-Vita implementations, with attribution to upstream contributors, alongside new Oblivion-specific work. No completed OpenSK subsystem integration is claimed here.

<details>
<summary><strong>Technical engineering objectives</strong></summary>

- GPU-ready persistent geometry, material/state caches and reusable render packets; minimize redundant submission and copying.
- GPU skinning and bone-palette reuse across compatible passes; consolidate materials and lighting while preserving visual correctness.
- Offline asset preparation on the PC where beneficial, including character geometry and materials; retain FaceGen, hair, equipment and morph behavior.
- Earlier visibility rejection, efficient settled ragdolls, NEON/SIMD and safe multicore character work; profile AI, animation and physics separately.
- Controlled jail-cell tests with 0, 1, 2, 4 and 8 characters, fixed camera, lighting and actor state, measured against the original renderer.
- Compare draw counts, frame times, memory, CPU/GPU overlap and image correctness. Vita3K checks functionality; physical Vita decides performance.

</details>

If this modular strategy proves successful, similar specialization can be applied to world rendering, lighting, streaming, memory and other measured bottlenecks. The goal is the original Oblivion experience running on a much more Vita-oriented architecture, not a different game. Original quests, Radiant AI, combat, physics, dialogue, saves, audio, ten DLCs and five languages remain requirements.

## What comes next?

Sustained 30 FPS in representative gameplay is the first target; 40 and 50–60 FPS where physically achievable are longer-term ambitions, not promises. Native 960×544 scene rendering and original visual quality are goals, not established results. Continue smaller measured optimizations alongside architectural prototypes, retain fallbacks and keep unvalidated features off.

**The public download remains v0.0.2 (p589). No new VPK, release date or guaranteed speedup is announced.** Thanks again for the support — and apparently even going to jail is useful for engine development. ❤️🐇

*Technical basis: internal p600 crash investigation; physical p610 Slim sessions 7–9 (Harness, port, RHI and summary logs); internal STEP288 reports through p620 on December 15, 2026. Private raw logs, game assets and development builds are not published in this update.*
