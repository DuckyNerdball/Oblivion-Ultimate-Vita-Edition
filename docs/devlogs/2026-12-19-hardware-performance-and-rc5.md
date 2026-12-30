# December 19, 2026 — Measured performance gains on real Vita hardware and the road to v0.0.3

*Development update — HW-25 (p966) and internal release candidate 5 (p983). The latest public release remains **v0.0.2 (p589)**. This is not a new release.*

[Back to project](../../README.md) · [Previous devlog](2026-12-18-hardware-testing-and-release-candidate.md) · [Technical glossary](../technical/TECHNICAL-GLOSSARY.md) · [Next devlog](2026-12-20-v0.0.3-stability-release.md)

## What does this mean for the average player?

- **What improved:** Tests on a real Vita showed that making the game do less work for characters you cannot see and simplifying how lighting is drawn could make some town scenes and fights smoother. The results applied to particular tests, not the entire game.
- **What still needs work:** Busy shops and large fights were still slow. Several experimental changes were dropped or needed more visual checks.
- **Availability and testing:** The upcoming v0.0.3 was focused on crashes, including the first Oblivion gate. The new speed improvements were not part of a public release yet, and the stability fixes still needed hardware confirmation.

> **REAL PS VITA OLED (PCH-1000) — NOT AN EMULATOR.** Every individual screenshot in this update was captured by the game's own automated test system on my physical OLED Vita (HW-25, build p966). The two comparison panels combine those same hardware captures. The FPS and frame-time counter shows the real hardware reading at the moment of capture, not a whole-test average. The measurements in the tables come from the controlled A/B tests.

## 1. Two optimizations finally passed the hardware test

Last night, several experimental speed-ups were built behind independent on/off switches. Today my Vita spent **2 hours and 15 minutes running 13 automated tests without a crash**.

Each switch was measured in the same scene in the order OFF → ON → ON → OFF, helping reduce the influence of run-to-run variation. To pass, a change had to save at least **5 ms per frame** without a visible change in the tested scene. Normal gameplay validation is still required where relevant.

Lower frame time is better: 30 FPS corresponds to about 33.3 ms per frame.

| Optimization / test scene | OFF → ON (ms/frame) | Saving | Decision |
| --- | ---: | ---: | --- |
| Invisible characters, updated every fourth frame — Imperial City Market | 32.4 → 24.7; 38.3 → 29.3 | 7.7 and 9.0 ms | Passed benchmark; normal play check pending |
| Light highlights folded into the same lighting pass — four guards | 76.4 → 68.1 | 8.3 ms | Passed; 92 fewer draw calls per frame |
| G1 mode 1 — Rindir's Staffs | 88.7 → ~84.6 | ~4.1 ms | Below 5 ms threshold |
| G1 mode 2 — Rindir's Staffs | Slower by 3.7 ms | −3.7 ms | Dropped; flatter bricks |
| G1 mode 1 + simplified per-vertex lighting — Rindir's Staffs | 88.7 → ~78.3 | ~10.4 ms | Visual review pending |
| Distant characters, updated every second frame — Market | — | ~2 ms | Below threshold |

These are separate, scene-specific results, not additive gains or a prediction for every location in the game.

### Imperial City Market — invisible characters

Characters the player cannot see are updated every fourth frame instead of every frame. This saved approximately 8–9 ms in the two measurement pairs. The equivalent frame rates for those measurements went from roughly 30.9 to 40.5 FPS and 26.1 to 34.1 FPS, respectively. They are calculated from the measured frame times, not a guarantee of sustained FPS in gameplay.

The benchmark passed, but I still need to check in ordinary gameplay that NPC movement, behaviour and interactions remain correct.

[![Imperial City Market — HW-25 test view](../images/2026-12-19-hw25/OLED-HW25-07-market-test-view.png)](../images/2026-12-19-hw25/OLED-HW25-07-market-test-view.png)

*Market test view on the OLED.*

A separate experiment reduced the update frequency of distant characters to every second frame. It saved only around 2 ms and did not pass the threshold. This is not the same optimization as the invisible-character test.

| | |
| --- | --- |
| [![Distant-character update — OFF](../images/2026-12-19-hw25/OLED-HW25-08-market-far-characters-OFF.png)](../images/2026-12-19-hw25/OLED-HW25-08-market-far-characters-OFF.png)<br>**Distant-character update — OFF** | [![Distant-character update — ON](../images/2026-12-19-hw25/OLED-HW25-09-market-far-characters-ON.png)](../images/2026-12-19-hw25/OLED-HW25-09-market-far-characters-ON.png)<br>**Distant-character update — ON** |

NPC positions can change between captures; the images illustrate the test, not a pixel-identical comparison.

### Four guards — fewer lighting passes

Instead of drawing light highlights in an additional pass, the experimental path draws them together with the light. The four-guard scene measured 76.4 → 68.1 ms per frame, with **92 fewer draw calls each frame**. I could see no meaningful visual difference in this comparison. It is an encouraging result even though this particular scene is still well below 30 FPS.

[![Four guards — highlight fold OFF versus ON](../images/2026-12-19-hw25/OLED-HW25-COMPARE-guards-off-vs-on.png)](../images/2026-12-19-hw25/OLED-HW25-COMPARE-guards-off-vs-on.png)

| | |
| --- | --- |
| [![Highlight fold — OFF](../images/2026-12-19-hw25/OLED-HW25-01-guards-highlight-fold-OFF.png)](../images/2026-12-19-hw25/OLED-HW25-01-guards-highlight-fold-OFF.png)<br>**Highlight fold — OFF** | [![Highlight fold — ON](../images/2026-12-19-hw25/OLED-HW25-02-guards-highlight-fold-ON.png)](../images/2026-12-19-hw25/OLED-HW25-02-guards-highlight-fold-ON.png)<br>**Highlight fold — ON** |

## 2. Rindir's Staffs — the difficult bit

Rindir's shop is one of the heaviest indoor scenes we test. It is still around 11 FPS in the original configuration, and the graphics chip is the limiting factor here.

- **G1 mode 1:** draws two extra wall lights in the first pass, saving approximately 4 ms with no apparent visual change. Useful, but just below the acceptance bar.
- **G1 mode 2:** merges even more lights. It was actually slower by 3.7 ms and the bricks looked flatter. This variant has been dropped. More merging does not automatically mean more speed.
- **Mode 1 + simplified per-vertex lights:** saves roughly 10 ms compared with the original, but the brick relief may look a little flatter. I will review the visual trade-off before deciding whether to use it.

[![Rindir's Staffs — original, G1 mode 1 and mode 1 plus vertex lights comparison](../images/2026-12-19-hw25/OLED-HW25-COMPARE-rindir.png)](../images/2026-12-19-hw25/OLED-HW25-COMPARE-rindir.png)

| | |
| --- | --- |
| [![Original rendering](../images/2026-12-19-hw25/OLED-HW25-03-rindir-original.png)](../images/2026-12-19-hw25/OLED-HW25-03-rindir-original.png)<br>**Original rendering** | [![G1 mode 1](../images/2026-12-19-hw25/OLED-HW25-04-rindir-G1-mode1.png)](../images/2026-12-19-hw25/OLED-HW25-04-rindir-G1-mode1.png)<br>**G1 mode 1** |

| | |
| --- | --- |
| [![G1 mode 2 — slower, dropped](../images/2026-12-19-hw25/OLED-HW25-05-rindir-G1-mode2-slower-dropped.png)](../images/2026-12-19-hw25/OLED-HW25-05-rindir-G1-mode2-slower-dropped.png)<br>**G1 mode 2 — slower, dropped** | [![Mode 1 + simplified vertex lighting — visual review pending](../images/2026-12-19-hw25/OLED-HW25-06-rindir-mode1-plus-vertex-lights.png)](../images/2026-12-19-hw25/OLED-HW25-06-rindir-mode1-plus-vertex-lights.png)<br>**Mode 1 + simplified vertex lighting — visual review pending** |

We also captured the shop at 100% render resolution and with adaptive resolution enabled. These captures are illustrative; the scene and NPC positions differ, so this is not a controlled FPS comparison.

| | |
| --- | --- |
| [![100% internal render resolution](../images/2026-12-19-hw25/OLED-HW25-10-rindir-100-percent-resolution.png)](../images/2026-12-19-hw25/OLED-HW25-10-rindir-100-percent-resolution.png)<br>**100% internal render resolution** | [![Adaptive render resolution](../images/2026-12-19-hw25/OLED-HW25-11-rindir-adaptive-resolution.png)](../images/2026-12-19-hw25/OLED-HW25-11-rindir-adaptive-resolution.png)<br>**Adaptive render resolution** |

A combat benchmark also ran today, but the encounter changed as enemies died. It would be misleading to compare those numbers as though the workload were identical. The test will be redesigned.

## 3. What the results mean for 30 FPS

**Measured today:** two independent optimizations surpassed the 5 ms threshold in their selected scenes and passed the visual comparison. They are not yet part of the public release.

**Planned for v0.0.4:** integrate the proven switches after normal gameplay checks. In CPU-limited towns and outdoor areas, these results suggest a realistic route toward steady 30 FPS, rather than establishing that the target has already been reached.

The most demanding interiors and the Oblivion plane are a different problem. They remain GPU-limited and need the larger G1 initiative — a faster way to draw static scenery. An earlier diagnostic hardware test indicated that G1 might theoretically bring the worst tested indoor scene toward 30 FPS. The actual implementation is still weeks of work and that estimate is neither a release timeline nor a promise of performance.

The goal remains a steady 30 FPS during normal gameplay without sacrificing the original experience. No whole-game performance claim is being made.

## 4. v0.0.3 — release candidate 5

Yesterday's [RC3 devlog](2026-12-18-hardware-testing-and-release-candidate.md) described the serious crash on the Kvatch / first Oblivion gate route.

- **RC4:** fixed the console-wide GPU crash observed yesterday; the Vita no longer switched itself off in the follow-up test. However, RC4 crashed elsewhere on that route when the graphics library attempted to copy texture data into memory it had not successfully allocated.
- **RC5 (p983):** checks every allocation site in the graphics library; three additional potential crash paths were found and fixed. RC5 passed forced-allocation-failure tests in the emulator and produced byte-identical builds from a clean source copy.
- **Next:** run RC5 on the physical PS Vita OLED and re-test the affected route. Emulator checks and reproducible builds do not prove that the real-hardware release blocker is gone.

**v0.0.3 will only be released if the hardware validation passes.** The performance experiments above are separate from this stability-focused release candidate.

## 5. Slim analog stick update

A physical PS Vita Slim (PCH-2000) also confirmed that the left-stick fix works on that model: walking straight forward no longer drifts sideways. Additional Slim fine-tuning is planned for v0.0.4.

Thank you again for following the project, testing it and reporting the things that go wrong. Seeing real frame-time savings on the Vita itself is motivating — even if Rindir's bricks are still finding ways to keep me busy. 🐇

*All 13 images are supplied in their original PNG format. No new VPK, builder download or original game data is included in this development update.*
