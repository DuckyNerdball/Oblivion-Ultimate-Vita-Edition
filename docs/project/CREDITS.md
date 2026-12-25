# Credits and acknowledgements

**Language / Sprache / Langue / Lingua / Idioma:** [English](CREDITS.md) · [Deutsch](../languages/DE-CREDITS.md) · [Français](../languages/FR-CREDITS.md) · [Italiano](../languages/IT-CREDITS.md) · [Español](../languages/ES-CREDITS.md)

Oblivion – Ultimate Vita Edition is an independent, experimental PlayStation Vita adaptation of the original 2006 game. It builds on years of work by other developers. The Vita port is not a from-scratch reconstruction of Oblivion, and the original engine reconstruction is not my work.

## Original game and engine reconstruction

- **Bethesda Game Studios** — the original *The Elder Scrolls IV: Oblivion*, its world, gameplay, engine and assets.
- **[SurDno](https://github.com/SurDno) and the [TES4Decomp contributors](https://github.com/SurDno/tes4decomp-public/graphs/contributors)** — reconstruction and decompilation of the original Oblivion engine. All credit for that upstream decompilation belongs to TES4Decomp and its contributors.
- **[new-coke](https://github.com/new-coke) and the [Viblivion contributors](https://github.com/new-coke/viblivion/graphs/contributors)** — the modern native engine port for Windows, Linux, macOS and Nintendo Switch, which provides a major foundation for this Vita adaptation.

## PlayStation Vita tools and technology

- **[VitaSDK](https://vitasdk.org/)** and its contributors — the native Vita toolchain, libraries and development infrastructure.
- **[Rinnegatamante](https://github.com/Rinnegatamante) and [vitaGL contributors](https://github.com/Rinnegatamante/vitaGL/graphs/contributors)** — hardware-accelerated OpenGL support over SceGxm, a key part of the current Vita rendering backend.
- **[Vita3K](https://github.com/Vita3K/Vita3K)** and its contributors — emulator-based development, debugging and regression testing, alongside physical Vita testing.
- **[Jorrit Rouwe and Jolt Physics contributors](https://github.com/jrouwe/JoltPhysics)** — physics library used in the earlier native prototype; this acknowledgement does not imply that Jolt is the physics backend of the released reconstructed-engine build.

## Technical references and inspiration

- **HHKK0127 / Oblivion Android (original repository currently unavailable)** — engine development reference.
- **[elpepi21 / NVForever](https://github.com/elpepi21/NVForever-NewVitas)** and the Fallout: New Vegas Vita development community — platform research and inspiration.
- **[j-w-i / OpenSK-Vita](https://github.com/j-w-i/OpenSK-Vita)** — inspiration and technical reference for native Vita rendering and Direct GXM experimentation. Listed as a reference for p513, not as a claim that OpenSK-Vita code is included in that build. Its 1.1 release demonstrated a natively drawn Bethesda world at 60 FPS on Vita and helped guide later work; light selection and character shading techniques are adapted from it in the [p1300 development effort](../devlogs/2026-12-25-p1300-native-renderer.md).

## Oblivion – Ultimate Vita Edition

- **[Patrick Rasmussen](https://github.com/patrickrasmussen1996)** — project initiative, Vita-specific adaptation and development coordination, integration, hardware testing on PS Vita OLED and Slim, packaging, documentation and release management.
- **Anthropic Claude / Claude Code** and **OpenAI ChatGPT / Codex** — AI-assisted development, debugging, optimization, analysis and documentation. AI assistance does not replace attribution to upstream human developers.
- **[ALEX IS A DEAD MAN](https://www.youtube.com/@ALEX-IS-DEAD-MAN) ([Filebusiness](https://github.com/Filebusiness))** — early community tester, original [Windows Preparation Tool bug reporter](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/1), confirmation of the V2 fix, and creator of the [community installation tutorial](https://youtu.be/Qo_b254JDtw).
- **PS Vita homebrew and Oblivion communities** — years of platform research, tools, feedback, testing, bug reports and encouragement.
- **[Community issue reporters](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues)** — thank you for taking the time to test and share reproducible issues.

## Additional p589 credits and dependency details


Developed by **Patrick**. v0.0.2 Pre-Alpha, experimental / unstable.

The same credits are in the game: main menu, Credits. The label after each title says how the work relates to this port. A name here does not mean that the person worked on, approved or endorses it.

## Project Development

- Project lead, PS Vita port, design and hardware testing (direct): Patrick

## Upstream Development

- [TES4Decomp](https://github.com/SurDno/tes4decomp-public), the reconstruction of Oblivion's engine source this port is built on (code in this port): SurDno
- [Viblivion](https://github.com/new-coke/viblivion), the native 64-bit port this port is based on (code in this port): new-coke, gnarlyman, EchoEclipseWolf, RevengeRip, Mike Schon

## Nintendo Switch Development

- [Viblivion for Nintendo Switch](https://github.com/new-coke/viblivion), its ARM and handheld work came before this port (code in this port): new-coke and the Viblivion contributors
- [libnx](https://github.com/switchbrew/libnx), Switch homebrew library, used by Viblivion (inspiration): yellows8, fincs, SciresM, WinterMute, plutooo

## Engine Research

- [Oblivion Script Extender (OBSE)](https://github.com/llde/xOBSE), its script functions are built into this port (code in this port): ianpatt, behippo, scruggsywuggsy the ferret, ShadeMe
- [xOBSE](https://github.com/llde/xOBSE), its community continuation, and the version built in (code in this port): llde and the xOBSE contributors
- [NifTools nifxml](https://github.com/niftools/nifxml), documentation of the Gamebryo file format (community infrastructure): amorilia, hexabits, throttlekitty, Candoran2, Alphax, neomonkeus, ttl269, bobtedbob, ousnius, aperture-it and contributors
- [xEdit (TES4Edit)](https://github.com/TES5Edit/TES5Edit), plugin format knowledge and tools (community infrastructure): ElminsterAU, robertgk2017, zilav, Sharlikran, Hugues92, jbostrus, fireundubh, VlitS, sheson, s9w and contributors

## Android Development

Studied. None of their code is in this port.

- Oblivion Android (technical research): HHKK0127 (original repository currently unavailable)
- [Oblivion Android (recompiled)](https://github.com/ttom795/Oblivion_Android) (technical research): Toby Tomkinson

## PlayStation Vita Homebrew

- [VitaSDK toolchain](https://github.com/vitasdk/vita-toolchain) (code in this port): Princess-of-Sleeping, frangarcj, xyzz, yifanlu, dmchurch, DaveeFTW, d3m3vilurr, isage, 173210, bythos14, xerpi, devnoname120, FtZPetruska, olebeck, MrNetrix, scribam and contributors
- [VitaSDK headers](https://github.com/vitasdk/vita-headers) (code in this port): Princess-of-Sleeping, d3m3vilurr, xerpi, TheOfficialFloW, Rinnegatamante, devnoname120, xyzz, frangarcj, bythos14, LiEnby, yifanlu, DaveeFTW, isage, scribam, zetanumbers, joel16, CreepNT, Electric1447, yne, endrift and contributors
- [VitaSDK build scripts](https://github.com/vitasdk/buildscripts) (code in this port): see ACKNOWLEDGEMENTS.md
- [VitaSDK package manager](https://github.com/vitasdk/vdpm) (code in this port): see ACKNOWLEDGEMENTS.md
- [HENkaku](https://github.com/henkaku/henkaku), opened the Vita to homebrew (community infrastructure): yifanlu, xyzz, TheOfficialFloW, DaveeFTW, WanderMax, coestergaard, ProximaV, Wassburgare, devnoname120, d3m3vilurr, 2dook, codestation
- [taiHEN](https://github.com/yifanlu/taiHEN), plugin framework (code in this port): yifanlu, DaveeFTW, xerpi, frangarcj, d3m3vilurr, TheOfficialFloW, hyln9
- [VitaShell](https://github.com/TheOfficialFloW/VitaShell), file manager and installer (community infrastructure): TheOfficialFloW, fox-john, littlebalup, azumukupoe, xy2i, HeavyDPT, 1upus, BigBoot, Darkmet98, Sora3100, xerpi, Umineko1993 and contributors
- [CapUnlocker](https://github.com/GrapheneCt/CapUnlocker), opens the fourth CPU core (optional) (community infrastructure): GrapheneCt
- [PSVshell](https://github.com/Electry/PSVshell), clock and performance display (community infrastructure): Electry, AuroraWright

## Emulator Development

- [Vita3K](https://github.com/Vita3K/Vita3K), most testing of this port ran on it (development tool): Zangetsu38, pent0, Macdu, sunho, VelocityRa, petmac, xerpi, bookmist, EXtremeExploit, nishinji, scribam, Rinnegatamante, frangarcj, Croden1999, Dicot0721, IllusionMan1212, hobyst, saturnsky, imWatchful, KhoraLee, totlmstr, BreDoyliesSea, NevesHenry, HuanJiCanShang and contributors

## Graphics and Shader Research

- [vitaGL](https://github.com/Rinnegatamante/vitaGL), OpenGL for the Vita (code in this port): Rinnegatamante, edgarlugo, TheOfficialFloW, bythos14, ShroomKing, v-atamanenko, usineur, ZenoArrows, scribam, fgsfdsfgs, elliencode, sinister-kid, devnoname120, nikarh, Fancy2209, Fewnity, frangarcj, Electric1447, MrProcastinator, NDRWhun, Nevak, rrhyacinth, georgewaraw, ywnico
- [vitaShaRK](https://github.com/Rinnegatamante/vitaShaRK), shader compilation on the Vita (code in this port): Rinnegatamante, bythos14, TheOfficialFloW
- [SceShaccCgExt](https://github.com/bythos14/SceShaccCgExt), shader compiler extension (code in this port): bythos14, scribam
- [DXVK](https://github.com/doitsujin/dxvk), parts of the shader translation are ported from it (code in this port): doitsujin, misyltoad, K0bin, WinterSnowfall, Blisto91, DadSchoorse, AlpyneDreams, rbernon, cjacek, pchome and contributors

## Technical Tools and Libraries

- [zlib](https://github.com/madler/zlib) (code in this port): Jean-loup Gailly, Mark Adler
- [libdeflate](https://github.com/ebiggers/libdeflate), fast decompression (code in this port): ebiggers and contributors
- [meshoptimizer](https://github.com/zeux/meshoptimizer), geometry optimisation (code in this port): zeux and contributors
- [minimp3](https://github.com/lieff/minimp3), music decoding (code in this port): lieff and contributors
- [math-neon](https://github.com/Rinnegatamante/math-neon), ARM NEON mathematics (code in this port): Lachlan Tychsen-Smith, Rinnegatamante, Dennisman219
- Mersenne Twister (code in this port): Makoto Matsumoto, Takuji Nishimura
- [DejaVu fonts](https://github.com/dejavu-fonts/dejavu-fonts) (code in this port): the DejaVu and Bitstream Vera authors
- [LLVM and Clang](https://github.com/llvm/llvm-project), compiler (development tool): the LLVM contributors

## Artificial Intelligence Assistance

Technical research, debugging, implementation support and project planning. Neither company sponsors or endorses this project.

- Anthropic (development assistance): Claude and Claude Code
- OpenAI (development assistance): ChatGPT and Codex

## Community Inspiration

Projects that show what the Vita can do. None of their code is in this port.

- [NVForever](https://github.com/LootJunkieAzza/NVForever) (inspiration): LootJunkieAzza, spooknik, jojokengly, h9x000, MrWomp, mfangless, TiredPoison, alecpizz
- New Vitas (inspiration): elpepi21
- [GTA: San Andreas for Vita](https://github.com/TheOfficialFloW/gtasa_vita) (inspiration): TheOfficialFloW, Rinnegatamante, aap

## Special Thanks

- Bethesda Game Studios, for The Elder Scrolls IV: Oblivion (community)
- [Community installation video](https://youtu.be/Qo_b254JDtw), a detailed installation guide for the PS Vita community, and the first report of the Windows tool's missing-drive problem (community): ALEX IS A DEAD MAN
- The PlayStation Vita homebrew community (community)
- The Oblivion modding community (community)
- Everyone who tests, documents and reports (community)

---

To everyone who has spent countless hours researching, developing, documenting and preserving video game technology: thank you. Projects like this would not exist without your work.

The Elder Scrolls IV: Oblivion is a trademark and copyright of Bethesda Softworks LLC, a ZeniMax Media company. This is an unofficial, free and non-commercial fan project, not affiliated with or endorsed by Bethesda, ZeniMax or Sony. It contains no game assets. A name in these credits does not mean that the person worked on, approved or endorses this port.

## Attribution and licensing

This is a living acknowledgement list, not a complete source or dependency audit. Links to upstream contributor histories are included to recognize contributors beyond the named maintainers. Listing a project as a reference does not imply that it supplied code to the released binary, endorsed this project or granted redistribution permission.

Attribution does not replace compliance with copyright, licensing, notice or source-distribution obligations. The local source tree, exact dependency versions and release contents still require a detailed licensing review. See [THIRD-PARTY-NOTICES.md](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.2/THIRD-PARTY-NOTICES.md) for the current review status.

If an attribution is missing or inaccurate, please [open an issue](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new) with the relevant project, contributor or source reference.

Thank you to everyone whose work made this experiment possible. ❤️🐇
