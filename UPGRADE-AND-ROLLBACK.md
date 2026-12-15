# Updating from v0.0.1 (p513) and going back

**Language / Sprache / Langue / Lingua / Idioma:** [English](UPGRADE-AND-ROLLBACK.md) · [Deutsch](docs/languages/DE-UPGRADE.md) · [Français](docs/languages/FR-UPGRADE.md) · [Italiano](docs/languages/IT-UPGRADE.md) · [Español](docs/languages/ES-UPGRADE.md)

## Before you start
Copy these two folders to your PC. Nothing below deletes them, but a copy costs nothing:
- `ux0:data/oblivion/My Games/Oblivion/` (saves and settings)
- `ux0:data/oblivion/achievements/` (achievement progress)

## Updating from v0.0.1
1. Install `Oblivion-Ultimate-Vita-Edition-v0.0.2.vpk` in VitaShell **over** the old one. Do not delete the bubble first.
2. Start the game. The LiveArea's information screen shows version 05.89.

The Windows tool does not need to run again for an update, and your `Data` folder stays as it is.

| Kept | Where | Checked |
|---|---|---|
| Game data (`Data`) | `ux0:data/oblivion/Data/` | real Vita |
| Saves | `ux0:data/oblivion/My Games/Oblivion/Saves/` | real Vita (Slim): the same save worked after the update |
| Your own settings | `ux0:data/oblivion/My Games/Oblivion/Oblivion.ini` | emulator only (file unchanged after the update) |
| Achievements and their progress | `ux0:data/oblivion/achievements/` | emulator only (11 of 11 unlocked achievements kept) |
| Compiled shaders | `ux0:data/oblivion/shadercache/` | emulator only (v0.0.2 uses the same shader text; old shaders were reused) |
| `env.txt` | `ux0:data/oblivion/env.txt` (if you made one) | not changed by the game |

## Going back to v0.0.1
Install the v0.0.1 VPK over v0.0.2. Saves are in the original format: on a PS Vita Slim the same save worked after going
from v0.0.2 to v0.0.1 and back to v0.0.2. Achievements and shaders stay in their folders. Keep your PC copies anyway.

## Clean installation
Follow INSTALLATION.md: Windows tool version 3, copy the prepared folder to `ux0:`, install the VPK, optionally prepare shaders
with Square. This was tested on a PS Vita Slim and OLED with v0.0.2.

For a clean installation over an old one, rename `ux0:data/oblivion/` (for example to `oblivion-old`) instead of deleting it, so
your saves and achievements stay available.