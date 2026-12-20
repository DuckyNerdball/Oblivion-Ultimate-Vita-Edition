# Oblivion – Ultimate Vita Edition: installation and compatibility

**Language / Sprache / Langue / Lingua / Idioma:** [English](INSTALLATION.md) · [Deutsch](docs/languages/DE-INSTALLATION.md) · [Français](docs/languages/FR-INSTALLATION.md) · [Italiano](docs/languages/IT-INSTALLATION.md) · [Español](docs/languages/ES-INSTALLATION.md)

**v0.0.3 Unstable Pre-Alpha — p983**

This guide describes v0.0.3 (p983). Check [Releases](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases) for actual download availability. This is the original 2006 PC game, not Remastered or the cancelled PSP prototype.

## Requirements and compatibility

| Edition / platform | Status |
| --- | --- |
| English Steam GOTY Deluxe | Physically tested on Vita Slim and OLED with p513 and p589 |
| English Steam GOTY | Intended compatibility; not independently validated on hardware |
| Base game without add-ons | Intended compatibility |
| GOG GOTY | Reported working by players, not independently verified |
| Retail DVD | Untested |
| French and Italian editions | Physically tested successfully with p589; Italian needed one shader preparation retry |
| German and Spanish editions | Tested in the Vita3K emulator only |
| Remastered, PSP prototype, Windows DLL / OBSE mods | Unsupported |
| PS Vita Slim | p513 and p589 physically tested; RC2 clean install with Tool 3.1 (60 minutes); final p983 start-up checked |
| PS Vita OLED | p513 and p589 clean installs physically tested; final p983 installed over earlier candidates and physically tested |
| PlayStation TV | Untested |

You need a homebrew-enabled Vita (HENkaku/taiHEN), VitaShell, your own legally obtained original PC game files, approximately 6 GB of storage plus room for saves and caches, and the shader compiler extracted from your own console at `ur0:data/libshacccg.suprx`. Windows is needed for the optional preparation tool. Hardware testing used elevated clocks (ARM 444 MHz / GPU 222 MHz); standard-clock performance may differ.

### Verified PC reference installation (p513; p589 used the same edition)

The original PC installation used for the successful p513 tests on physical PS Vita Slim and OLED was:

| Parameter | Tested reference |
| --- | --- |
| Distribution / edition | Steam — Game of the Year Edition (2009), with GOTY Deluxe content |
| Steam AppID | `22330` |
| Steam BuildID | `1510065` |
| Steam branch | Default Public Version (last updated May 9, 2018, as displayed by Steam) |
| Original executable | `Oblivion.exe` |
| File version | `1.2.0.416` |
| Product version | `1.2.0416` |
| Executable size | 7,898,624 bytes |
| Executable language | English (United States) |
| Game language | English (`iLanguage=0`) |
| Official add-ons | All ten installed |

To compare your PC installation, open the game's Properties in Steam and check **Updates** for the Build ID and **Game Versions & Betas** for the selected branch. Under **Installed Files**, select **Browse**, then right-click `Oblivion.exe` in Windows Explorer and open **Properties > Details** to check its file version and language. The **General** tab shows its exact size in bytes.

These identifiers document the tested reference, not a requirement to obtain that exact Steam build or all ten add-ons. Other original PC editions may work, as described in the compatibility table above, but have not all been independently validated. The Windows executable is identified for reference only; the Vita application runs natively and does not execute the Windows executable. Oblivion Remastered is unsupported.

## Prepare and install

### Community installation video

[Watch the community installation tutorial on YouTube](https://youtu.be/Qo_b254JDtw).

A huge thank you to [**ALEX IS A DEAD MAN** (@ALEX-IS-DEAD-MAN)](https://www.youtube.com/@ALEX-IS-DEAD-MAN) for taking the time to make such a detailed, professional installation guide for our PS Vita community! Full video credit goes to Alex, the creator of this independent community tutorial. Alex also mentions in his video that he originally reported the Windows preparation tool issue ([GitHub issue #1](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/1)), which helped us identify a missing-drive handling problem. Thank you for the early feedback as well! For current requirements and downloads, please follow this official written guide and the project's GitHub releases.

### Method A — Automatic Windows preparation (recommended, physically tested)

1. Back up existing saves, achievements and configuration.
2. Install the original PC game through Steam. Its typical location is `C:\Program Files (x86)\Steam\steamapps\common\Oblivion`, but libraries can be elsewhere.
3. Download the [VPK](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk) and [Windows Preparation Tool 3.1](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Windows-Preparation-Tool-3.1.zip) from the [v0.0.3 release](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.3). Keep `Prepare Oblivion for PS Vita.cmd`, `prepare.ps1` and `known-files.txt` together. The file check warns about unknown files but does not block preparation. Movies are not converted by default. Run the CMD file and follow its instructions. It prepares your local files; it does not supply the game.
4. In VitaShell, connect by USB or FTP and copy the prepared data folder to the root of ux0. Avoid extra nested folders:

```text
ux0:data/oblivion/
  Data/
    Oblivion.esm
    ... original archives and optional DLC ...
  env.txt
  Oblivion_default.ini
  pc-setup-manifest.json
```

5. Check that the shader compiler exists at the path above. If missing, use an appropriate extraction utility on your own console.
6. Install `Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk` in VitaShell and launch the new application bubble. Verify build p983 in the main menu (version 09.83 in the LiveArea information screen).

Updating from v0.0.1 or v0.0.2? Install the new VPK over the old one. If you used Windows Tool V3 with movies, run Tool 3.1 on the same prepared destination once; otherwise you normally do not need to re-prepare the data. Read [UPGRADE-AND-ROLLBACK.md](docs/guides/UPGRADE-AND-ROLLBACK.md) first.

### Installing Oblivion in your preferred language

**One VPK supports all five languages.** You do not need a different Vita executable, a separate language patch or an additional game download from this project. Windows Preparation Tool 3.1 detects the language of your original installed PC game files.

1. In your Steam Library on PC, right-click the original The Elder Scrolls IV: Oblivion and select **Properties**.
2. In **General**, find the **Language** setting (the location may vary with the Steam client version). Select English, French, German, Italian or Spanish.
3. Allow Steam to finish downloading and updating the original game files. Do not mix archives from different language installations.
4. Download [Windows Preparation Tool 3.1](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Windows-Preparation-Tool-3.1.zip), extract it and run `Prepare Oblivion for PS Vita.cmd` with `prepare.ps1` and `known-files.txt` alongside it. Confirm the detected language before proceeding; use the tool's language selection if necessary.
5. If switching an existing Vita installation to another language, back up your saves, achievements, settings and shader cache. Rename the old `ux0:data/oblivion/` folder as a backup and transfer the newly prepared folder as described in Method A. Do not simply mix the new archives into the old Data folder.
6. Install the same [v0.0.3 VPK](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk) if it is not already installed. Launch the game and check the menu language.
7. For a fresh installation, press Square to prepare shaders, wait until all 132 programs are ready (2 simplified), close and relaunch the game, then try New Game. Enable dialogue and general subtitles in Options if desired.

| Language | Validation |
| --- | --- |
| English | Physical PS Vita OLED and Slim |
| Français (French) | Physical PS Vita Slim; French menus and Emperor dialogue observed |
| Deutsch (German) | Vita3K emulator only |
| Italiano (Italian) | Physical PS Vita Slim; shader preparation required one retry |
| Español (Spanish) | Vita3K emulator only |

Menus, dialogue text and achievement localization depend on the selected language. Voice availability depends on the original PC edition and its archives; not every add-on necessarily has localized audio. The port does not download translations or voice files. Cross-language save migration has not been independently validated, so keep your original backup.

### Method B — Experimental manual installation (without the Windows preparation tool)

> **Experimental / untested on physical hardware with p513, p589 or p983.** The recommended and physically tested method is the Windows preparation tool above. This alternative is a proposed manual procedure, not a confirmed working installation or a promise of compatibility.

The port reads original PC game data natively on the Vita; it does not run the Windows executable. In principle, manually placing the same original data in the expected directories should work. This may be useful if you already have access to your own lawfully obtained original Oblivion PC files on Linux, macOS, Android or another device capable of transferring files to your Vita. It does not provide a way to obtain the game files without owning the game.

1. Back up any existing Oblivion saves, achievements, settings and shader cache. For a clean experiment, rename the existing `ux0:data/oblivion/` folder as a backup rather than deleting it.
2. Locate the original installed PC game's `Data` directory and the `Oblivion_default.ini` file next to the original PC executable. The English Steam GOTY Deluxe installation described above is the best reference for this experiment.
3. Using VitaShell (USB or FTP, depending on your device), create `ux0:data/oblivion/` and copy the **entire original Data directory** into it, preserving its contents and subdirectories. Keep the original BSA archives intact; individual archive extraction is not part of this proposed method.
4. Copy the original `Oblivion_default.ini` into `ux0:data/oblivion/`, alongside the Data directory, not inside it.

```text
ux0:data/oblivion/
  Data/
    Oblivion.esm
    ... original BSA archives, other data and any owned DLC ...
  Oblivion_default.ini
```

5. Check that the shader compiler extracted from your own Vita is present at `ur0:data/libshacccg.suprx`. Install the official v0.0.3 VPK from the project's release page using VitaShell.
6. Follow the **First launch — recommended tested procedure** below: prepare the shaders using Square, wait for preparation to finish, fully close the application, relaunch it and try New Game.
7. If it works, test saving and loading before investing significant time in a playthrough. If it fails, verify the paths and files, keep your logs and use the recommended Windows preparation method when available.

**Important limitations:** The port is expected to generate its runtime configuration, but this manual procedure has not been verified to reproduce all of the Windows tool's output. In particular, the tool also supplies `env.txt` and `pc-setup-manifest.json`; whether omitting these files changes startup, configuration or performance on p513, p589 or p983 has not been independently tested. Do not assume the minimal layout above is equivalent to the prepared installation. Do not replace missing files with unofficial downloads or invent configuration values. No additional game-data archive is supplied by this project.

If you try this method, a [bug report or compatibility report](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml) describing your Vita model, original game edition and language, whether the menu and shader preparation worked, and whether New Game and save/load worked would be welcome. Please identify it as an experimental manual installation. Do not upload original game files.

The Windows preparation tool remains the recommended installation method until manual installation is tested on physical hardware.

## First launch — recommended tested procedure

The game applies Vita-specific performance defaults on first use. The following procedure was successfully tested on physical PS Vita Slim and OLED with p513 and p589:

1. Launch the game and wait for the main menu.
2. Press Square to prepare the 132 shader programs (2 simplified). The menu remains interactive, and some programs, especially near the end, may take longer.
3. Wait until the menu reports 132 of 132 (2 simplified) and the stop prompt disappears.
4. Fully close the game application, then launch it again. The prepared shaders are cached and persist across launches.
5. Choose New Game, or Continue to resume an existing save.

Starting a new game and continuing from saves after this restart have been tested successfully on both Vita models. Starting or continuing immediately after shader preparation in the same application session has not been separately tested. The restart is therefore recommended; it is not established as a technical requirement.

Shader preparation is optional. Pressing Square again during preparation stops it; cached results persist between launches. On the tested p589 Slim, a subsequent preparation reached 114 almost immediately (historical test). On the earlier tested p589 Italian installation, preparation needed one retry: if it stops before the expected 132 programs, press Square again; it continues where it stopped. Additional shaders can still compile during gameplay.

Save frequently in multiple slots.

## What has been tested

**v0.0.3 (p983), December 19, 2026.** On PS Vita OLED with this exact build: shader preparation (132 programs, 2 use a simplified version by design), New Game to the character creation (movies are skipped), a scripted route through the Kvatch camp, the Oblivion gate, the tower and its halls twice without a crash, and 56 minutes of free play (Market fight, jail and serving time, long fast travels, main quest, Oblivion plane, Leyawiin) without a crash. On PS Vita Slim with release candidate 2: clean installation with Windows preparation tool 3.1 and 60 minutes of play from a New Game (jail twice, Shivering Isles, fights, fast travel) without a crash. Updating over v0.0.2 was tested in the emulator only. The final p983 Slim start-up check also passed.

**v0.0.2 (p589), December 15, 2026.** On PS Vita Slim and OLED: clean installation with Windows preparation tool V3, shader preparation (114 of 114), and a scripted test tour through a dungeon, two city houses, the Imperial City Market, a theft, guards, an escape and a fight outside. The OLED completed the tour. On the Slim the automated tour stopped drawing when the guards arrived after the theft; the same theft, arrest dialogue, resisting arrest, fight against three guards and yielding then worked when played by hand. Going from v0.0.2 back to v0.0.1 and up to v0.0.2 again worked on the Slim with the same save. French and Italian installations were also tested successfully; the Italian one needed one shader preparation retry. Keeping achievements and settings during the update was tested in the emulator only.

**v0.0.1 (p513).** A separate clean installation on PS Vita OLED using the released Windows preparation tool, original Steam GOTY Deluxe files and p513 VPK was also successfully tested by the developer on December 13, 2026. This confirms the clean installation and gameplay setup on both Vita models; the full OLED tutorial and long-session stability have not been separately established.

A clean p513 Slim session completed character creation, the original tutorial, magic and combat, Emperor encounters, class selection, sewer exit, custom achievements and fast travel without a crash. All ten official add-ons were detected and activated: Shivering Isles, Knights of the Nine, Horse Armor, The Orrery, Wizard's Tower, Vile Lair, Mehrunes' Razor, Spell Tomes, Thieves Den and Fighter's Stronghold. Their full questlines and the entire game are not validated.

[Watch the latest physical Vita video](https://youtu.be/78SwY0XnNrE).

## Performance and known issues

Expect inconsistent frame rates, slow loading, occasional missing dialogue, graphical simplifications or errors, crashes and possible save problems. NPC-heavy scenes may be particularly slow. Adaptive resolution and reduced graphics settings are enabled by default. Stable 30 FPS is a target, not a guarantee. Custom achievements are not native PSN trophies; not all challenge triggers are implemented or validated.

## Settings
You do not need to edit any file. On its first start the game writes graphics settings made for the Vita: 30 FPS limit,
automatic 3D resolution down to 50 % with sharp menus, and HDR, water reflections, grass, distant land, shadows and
antialiasing off. Change them in the game under Options, Video; your choices are kept.

A quality level can be chosen in the Achievements screen's options. It applies from the next start.

For experts: `ux0:data/oblivion/env.txt` replaces the recommended settings in the package.

| Line | Meaning |
|---|---|
| `VITA_PROFILE=performance` | Recommended. A level chosen in the game comes first |
| `VITA_PROFILE=balanced` | Higher resolution and some grass, slower |
| `VITA_MEM_EXTERIOR_PURGE_MB=100` and `VITA_LARGE_POOL_MB=32` | Recommended memory settings: keep both |

## Saves, updates and troubleshooting

Saves and runtime settings are under `ux0:data/oblivion/My Games/Oblivion/`; achievements are stored separately in the Oblivion data directory. Back up both before updates or clean installs. Install compatible updates over the existing application only after reading release notes. Do not delete the data directory or shader cache routinely. Future save compatibility is not guaranteed.

For a clean install, rename the old Oblivion data folder as a backup and transfer newly prepared files. If the application does not start, check the exact paths, free space and shader compiler. Allow time for loading and shader compilation. If gameplay crashes, restart and try a recent save. If persistent graphics problems occur, keep a backup before rebuilding the shader cache.

### Report a bug or glitch

If you find a graphical glitch, crash, performance problem, gameplay bug, audio issue or installation problem, feel free to [submit a bug report](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml). You can also [browse existing reports](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues) before opening a new one.

**Never used GitHub before? Here's how to report a bug:**

1. Sign in to GitHub (a free GitHub account is required to post).
2. Open the **[Issues tab](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues)** at the top of this repository and check whether someone has already reported the same problem.
3. Click the green **New issue** button and choose **Bug report or glitch**, or [open the report form directly](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml).
4. Enter a short title, select your issue category and Vita model, enter your build number and describe what happened.
5. Optionally drag screenshots or logs into the attachment text box, or paste a video link.
6. Click **Create** (or **Submit new issue**, depending on the interface). Your report will appear publicly under Issues.

If an existing report describes your problem, add your own hardware details and observations in a comment instead of opening a duplicate.

Include your Vita model, port build, game edition and language, location and steps to reproduce if known. Screenshots, videos, port.log, RHI.log, stall.log, cg-fail files and crash dumps are optional. Review logs and dumps for private information before sharing. Do not upload original game files or credentials.

Reports are welcome, but a response, fix or future update is not guaranteed.

## Project terms

Free, unofficial, experimental hobby project; no promised support, fixes, updates or schedule. Not affiliated with Bethesda, Microsoft or Sony. Users must supply their own lawfully obtained game files. Applicable third-party copyright and licence requirements remain in effect. Software is provided without warranties to the extent permitted by law; mandatory rights are not excluded.

Have fun, enjoy the chaos, and save often. Seriously, save often! 🐇