# LGPL libraries: source code and relinking, v0.0.2

The program `eboot.bin` in `Oblivion-Ultimate-Vita-Edition-v0.0.2.vpk` is one statically linked file. These parts of it are
under the GNU Lesser General Public License. Their licence texts are in [THIRD-PARTY-NOTICES.md](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.2/THIRD-PARTY-NOTICES.md).

| Library | Licence | Changed for this project | Source in this release |
|---|---|---|---|
| vitaGL (Rinnegatamante and contributors), upstream commit `2bdbe89` | LGPL-3.0 | **Yes**, 13 files, December 2026 | `vitaGL-2bdbe89-modified-source.tar.gz` (complete changed source) and `vitaGL-2bdbe89-changes-for-oblivion-vita.patch` (only the changes) |
| vitaShaRK (Rinnegatamante) | LGPL-3.0 | No | `vitaShaRK-master.zip` |
| SceShaccCgExt (bythos14) | LGPL-2.1 | No | `SceShaccCgExt-main.zip` |
| pthread-embedded, VitaSDK version, commit `11d2e57` | LGPL-2.1 | No | `pthread-embedded-11d2e5722d98c86f33c908fc47b2cf6e55205db5.tar.gz` |

vitaShaRK, SceShaccCgExt and pthread-embedded are used as the VitaSDK installs them. The two archives are the upstream
sources as downloaded on 2026-12-14; the SDK libraries were installed after the last change in those archives.

Download these individual files from the [v0.0.2 release assets](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.2). They are listed by filename rather than the local packaging directory. The exact SDK library source revisions for vitaShaRK and SceShaccCgExt still require confirmation.

## What was changed in vitaGL
Summary of `vitaGL-2bdbe89-changes-for-oblivion-vita.patch` (13 files, 526 lines added, 65 removed; the functions added to
`vitaGL.h` all start with `vglPort`): functions that let the game draw with SceGxm directly while sharing vitaGL's
context, scenes, programs and textures; a choice of storage for default uniform buffers; a uniform upload for a range of
registers; a fixed-function shader compile that does not block; fixes for a deferred-free race and for failed
fixed-function compiles; counters for diagnostics. Build it with `make NO_DEBUG=1` (run `make clean` first: the Makefile does
not track headers).

## Relinking with your own vitaGL (or another LGPL library)
`LGPL-relink-kit-v0.0.2.tar.gz` (unpacks to `LGPL-relink-kit/`) holds the program's own object files exactly as they went into v0.0.2 and a script that links them again.
With an unchanged library the script produces a `eboot.bin` identical to the released one (SHA256 below), which shows the
kit is complete.
Linked with a `libvitaGL.a` built from `vitaGL-2bdbe89-modified-source.tar.gz`, the program's code and data are identical to
the release; only debug information (it names the folder vitaGL was built in) differs.

1. Install VitaSDK (the release was linked with GCC 15.2.0 for `arm-vita-eabi`).
2. Build your changed library, for example `libvitaGL.a`.
3. Run `./relink.sh /path/to/folder-with-your-libvitaGL.a`. It writes `eboot.bin`.
4. Replace `eboot.bin` in a copy of the VPK (a VPK is a ZIP file) and install it.

Your library must keep the functions the program calls (see `undefined-if-missing.txt` in the kit).

Released `eboot.bin`: `91ea46a7d967b68fb88cf6176553f89ec99998c13f65cb9cd9f2ac00a861f32a`.