# Known issues, v0.0.2 Pre-Alpha

**Language / Sprache / Langue / Lingua / Idioma:** [English](KNOWN-ISSUES.md) · [Deutsch](docs/languages/DE-KNOWN-ISSUES.md) · [Français](docs/languages/FR-KNOWN-ISSUES.md) · [Italiano](docs/languages/IT-KNOWN-ISSUES.md) · [Español](docs/languages/ES-KNOWN-ISSUES.md)

| Issue | Detail |
|---|---|
| Freeze in a scripted guard fight on the Slim | In the automated test tour on a PS Vita Slim the game stopped drawing right after a theft in the Imperial City Market, during the guard-wait segment (main thread busy; cause unresolved). Not seen on the OLED with the same script, and not when the same theft, arrest, resisting and fight against three guards were played by hand on the Slim. Cause not found. If the picture stops, close the game, load your last save and send `port.log` and `stall.log` |
| Italian: "Prepare shaders" needed one retry | In the Italian installation tested on a real Vita, shader preparation completed after one retry. Press Square in the main menu again: shaders already prepared are kept and it continues where it stopped. Please report it if it does not reach 114 |
| Low frame rate in crowded places | Glenroy dungeon scene (about 1,000 draws): 54-64 ms per frame at 50 % resolution on the Vita. Market with many people walking: 45-54 ms. A fight with guards in a shop: about 50 ms. Fights with several people drop hard |
| Long loading | Loading a save takes 15-45 s; the game reads the same 20 MB of Oblivion.esm each time. Work on it continues |
| Crashes | They will happen. Save often, in several slots |
| People or objects look plain at first | Their shader is still being compiled. "Prepare shaders" (Square, main menu) does part of it in advance |
| Memory on long trips | Many loading doors in a row can still end in a crash. Restart the game now and then |
| Update from v0.0.1 | Keeping saves was checked on a real Vita. Keeping achievement progress, changed settings and compiled shaders was checked only in the emulator. Copy `My Games/Oblivion` and `achievements` to your PC before updating |
| Movies | The original `.bik` movies are not played |
| Mods | Not supported or tested. Plugins that need OBSE `.dll` files cannot work |
| Other languages and editions | English, French and Italian were tested successfully on a real Vita. German and Spanish were tested in the emulator only. GOG and retail editions are not tested |
| PS TV | Not tested |