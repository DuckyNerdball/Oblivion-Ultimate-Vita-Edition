# Updating from v0.0.2 (p589) or v0.0.1 (p513) and going back

**Language / Sprache / Langue / Lingua / Idioma:** [English](UPGRADE-AND-ROLLBACK.md) · [Deutsch](../languages/DE-UPGRADE.md) · [Français](../languages/FR-UPGRADE.md) · [Italiano](../languages/IT-UPGRADE.md) · [Español](../languages/ES-UPGRADE.md)


## Before you start
Copy these two folders to your PC. Nothing below deletes them, but a copy costs nothing:
- `ux0:data/oblivion/My Games/Oblivion/` (saves and settings)
- `ux0:data/oblivion/achievements/` (achievement progress)

## Updating from v0.0.2 or v0.0.1
1. Install `Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk` in VitaShell **over** the old one. Do not delete the bubble first.
2. Start the game. The LiveArea's information screen shows version 09.83.
3. If you used Windows tool version 3 with movies: run tool 3.1 on the same destination folder once, or delete `ux0:data/oblivion/Data/Video`
   and the line `VITA_MOVIES=1` in `ux0:data/oblivion/env.txt` (v0.0.3 plays no movies; see the release notes).

Normally, you do not need to run the Windows tool again for an update, and your `Data` folder stays as it is. The movie cleanup in step 3 is the exception.

| Kept | Where | Checked |
|---|---|---|
| Game data (`Data`) | `ux0:data/oblivion/Data/` | real Vita |
| Saves | `ux0:data/oblivion/My Games/Oblivion/Saves/` | real Vita (Slim, v0.0.1 to v0.0.2): the same save worked after the update; v0.0.2 to v0.0.3: emulator only |
| Your own settings | `ux0:data/oblivion/My Games/Oblivion/Oblivion.ini` | emulator only (file unchanged after the update) |
| Achievements and their progress | `ux0:data/oblivion/achievements/` | emulator only (11 of 11 unlocked achievements kept) |
| Compiled shaders | `ux0:data/oblivion/shadercache/` | emulator only (shaders compiled by v0.0.2 are reused; "Prepare shaders" adds the 18 new ones) |
| `env.txt` | `ux0:data/oblivion/env.txt` (if you made one) | not changed by the game |

## Going back
Install the older VPK over v0.0.3. Saves keep the original format in every version. Tested on a real Vita only between v0.0.1 and v0.0.2:
install the v0.0.1 VPK over v0.0.2. Saves are in the original format: on a PS Vita Slim the same save worked after going
from v0.0.2 to v0.0.1 and back to v0.0.2. Achievements and shaders stay in their folders. Keep your PC copies anyway.

## Clean installation
Follow [the installation guide](../../INSTALLATION.md): use Windows tool version 3.1, copy the prepared `oblivion` folder into `ux0:data/`, install the VPK, and optionally prepare shaders
with Square. Check that `ux0:data/oblivion/Data/Oblivion.esm` exists before launching; avoid an extra nested `oblivion` folder. This was tested on a PS Vita Slim with v0.0.3's release candidate 2 (and on Slim and OLED with v0.0.2).

For a clean installation over an old one, rename `ux0:data/oblivion/` (for example to `oblivion-old`) instead of deleting it, so
your saves and achievements stay available.
