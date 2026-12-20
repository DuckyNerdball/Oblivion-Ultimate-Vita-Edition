# LGPL libraries: source code and relinking, v0.0.3

The program `eboot.bin` in `Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk` is one statically linked file. These parts of it are
under the GNU Lesser General Public License. Their licence texts are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

**Availability:** the source archives are included in the [v0.0.3 release assets](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/tag/v0.0.3). The [build-specific v0.0.3 relink kit](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/LGPL-relink-kit-v0.0.3.tar.gz) is also included. The published asset digests match the release checksum manifest. The p589 kit is not a substitute. Exact SDK source revisions for the unmodified libraries and upstream permissions have not been independently audited.

| Library | Licence | Changed for this project | Source in this release |
|---|---|---|---|
| vitaGL (Rinnegatamante and contributors), upstream commit `2bdbe89` | LGPL-3.0 | **Yes**, 18 files, December 2026 | [`vitaGL-2bdbe89-modified-source-v0.0.3.tar.gz`](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/vitaGL-2bdbe89-modified-source-v0.0.3.tar.gz) (complete changed source) and [`vitaGL-2bdbe89-changes-for-oblivion-vita-v0.0.3.patch`](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/vitaGL-2bdbe89-changes-for-oblivion-vita-v0.0.3.patch) (only the changes) |
| vitaShaRK (Rinnegatamante) | LGPL-3.0 | No | [`vitaShaRK-master.zip`](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/vitaShaRK-master.zip) |
| SceShaccCgExt (bythos14) | LGPL-2.1 | No | [`SceShaccCgExt-main.zip`](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/SceShaccCgExt-main.zip) |
| pthread-embedded, VitaSDK version, commit `11d2e57` | LGPL-2.1 | No | [`pthread-embedded-11d2e5722d98c86f33c908fc47b2cf6e55205db5.tar.gz`](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/pthread-embedded-11d2e5722d98c86f33c908fc47b2cf6e55205db5.tar.gz) |

vitaShaRK, SceShaccCgExt and pthread-embedded are used as the VitaSDK installs them. The supplied archives are the upstream
sources as downloaded on 2026-12-14; the SDK libraries were installed after the last change in those archives.

## What was changed in vitaGL
Summary of `vitaGL-2bdbe89-changes-for-oblivion-vita-v0.0.3.patch` (18 files, 762 lines added, 92 removed; the functions added to
`vitaGL.h` all start with `vglPort`): functions that let the game draw with SceGxm directly while sharing vitaGL's
context, scenes, programs and textures; a choice of storage for default uniform buffers; a uniform upload for a range of
registers; a fixed-function shader compile that does not block; fixes for a deferred-free race and for failed
fixed-function compiles; counters for diagnostics. New in v0.0.3: every copy into a new texture, buffer or shader allocation
checks that the allocation succeeded (texture memory that cannot grow keeps its old block), and grown compressed textures stay on a
16-byte boundary. Build it with `make NO_DEBUG=1` (run `make clean` first: the Makefile does
not track headers).

## Relinking with your own vitaGL (or another LGPL library)
[LGPL-relink-kit-v0.0.3.tar.gz](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/LGPL-relink-kit-v0.0.3.tar.gz) (unpacks to `LGPL-relink-kit/`) holds the program's own object files exactly as they went into v0.0.3 and a script that links them again.
With an unchanged library the script produces a `eboot.bin` identical to the released one (SHA256 below), which shows the
kit is complete.
Linked with a `libvitaGL.a` built from `vitaGL-2bdbe89-modified-source-v0.0.3.tar.gz`, the program's code and data are identical to
the release; only debug information (it names the folder vitaGL was built in) differs.

1. Install VitaSDK (the release was linked with GCC 15.2.0 for `arm-vita-eabi`).
2. Build your changed library, for example `libvitaGL.a`.
3. Run `./relink.sh /path/to/folder-with-your-libvitaGL.a`. It writes `eboot.bin`.
4. Replace `eboot.bin` in a copy of the VPK (a VPK is a ZIP file) and install it.

Your library must keep the functions the program calls (see `undefined-if-missing.txt` in the kit).

Released `eboot.bin`: `3dc8e983ad9c1d09230fc6305617ec4af2bbf3c59da9221ca1fd1c81bb202df5`.
