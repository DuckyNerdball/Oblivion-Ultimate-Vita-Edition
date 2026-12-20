# Troubleshooting

| What you see | What to do |
|---|---|
| "These files of your own PC game are missing or damaged" | Copy the named files again to `ux0:data/oblivion/Data/`. A cut-off copy counts as damaged |
| "The shader compiler is missing" | Install `libshacccg.suprx`: INSTALLATION.md, step 2 |
| Installation fails in VitaShell | Check free space, and allow unsafe homebrew in the HENkaku settings |
| People, hair or objects look flat or plain, then change | Normal on first sight: their shader is being compiled |
| The same object stays wrong after several restarts | Delete `ux0:data/oblivion/shadercache` once. Every shader is then compiled again |
| Stuck on a loading screen for over five minutes | Close the game. Keep `stall.log` for a report |
| It closes by itself | Start it again and load a save: compiled shaders are kept. Keep `port.log`, `RHI.log` and the newest `psp2core` file |
| An add-on does not start | `port.log` lists every add-on with its state and the missing file |
| Very slow in the first hours | Normal while shaders are compiled. Try "Prepare shaders" in the main menu (Square) |
| Always very slow | Remove your `env.txt` to return to the recommended settings |
| Crashes after adding mods | Remove them. Mods are not supported in this version |

A useful report names the version, your Vita model, the place in the game, what you did, and includes `port.log`.
Read PRIVACY.md before sharing files.
