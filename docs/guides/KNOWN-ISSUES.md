# Known issues, v0.0.3 Pre-Alpha

**Language / Sprache / Langue / Lingua / Idioma:** [English](KNOWN-ISSUES.md) · [Deutsch](../languages/DE-KNOWN-ISSUES.md) · [Français](../languages/FR-KNOWN-ISSUES.md) · [Italiano](../languages/IT-KNOWN-ISSUES.md) · [Español](../languages/ES-KNOWN-ISSUES.md)


| Issue | Detail |
|---|---|
| Low frame rate with many people and in fights | The main open problem. OLED free play: median 19 FPS, slowest tenth 9 FPS; a large fight in the Imperial City Market dropped to 1-2 FPS. On the Slim the frame rate drops whenever many characters are near. Work on character drawing and updates continues in v0.0.4 |
| Long loading screens | Fast travel into busy places can take 35-55 seconds. Loading a save reads the same large plugin data each time. Work on it continues |
| White speckles on some rug edges | Seen on the OLED and the Slim. Cosmetic; the cause is being investigated |
| Very low frame rate in the character creation | While turning or editing the face, until the character is named. Normal again afterwards (about 30 FPS in the prison cell). It has always been like this; work on it is planned for v0.0.4 |
| New Game skips the intro movies | No movie is played in this version (converted movies could crash a New Game with an older build). Movies may return later |
| Left stick angle on the Slim | Holding the left stick straight forward no longer walks diagonally (checked on OLED and Slim; on the Slim the push sits near the snap edge, so the angle gets fine-tuned in v0.0.4). |
| Long sessions | In a 56-minute OLED session, video memory became fragmented after about 30 minutes: some large textures kept a smaller copy for a while. Nothing looked wrong and the game did not crash. Restarting the game now and then still helps |
| Crashes | They can still happen. Save often, in several slots, and send `ux0:data/oblivion/logs/` with a report |
| People or objects look plain at first | Their shader is still being compiled. "Prepare shaders" (Square, main menu) does most of it in advance (132 programs; 2 always use a simplified version) |
| Update from v0.0.2 | Settings, achievement progress and the shader cache are kept (checked in the emulator). Copy `My Games/Oblivion` and `achievements` to your PC before updating |
| Mods | Not supported or tested. Plugins that need OBSE `.dll` files cannot work |
| Other languages and editions | English, French and Italian were tested on a real Vita with v0.0.2; German and Spanish in the emulator only. Steam Game of the Year with the Deluxe add-ons is verified; GOG is reported to work by players, not verified |
| PS TV | Not tested |
