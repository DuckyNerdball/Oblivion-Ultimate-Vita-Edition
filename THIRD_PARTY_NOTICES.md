# Third-party notices — preliminary review status

This document is a preliminary attribution and licensing checklist, **not a completed legal or dependency audit**, and does not grant any rights to third-party material.

The public pre-alpha p513 adapts upstream engine work. The complete local build tree, linked libraries, imported source files, exact revisions, build artifacts and accompanying license notices have not yet been audited for this document.

## Known projects to review

| Project | Role currently identified |
| --- | --- |
| [TES4Decomp](https://github.com/SurDno/tes4decomp-public) | Upstream engine reconstruction |
| [Viblivion](https://github.com/new-coke/viblivion) | Upstream native engine port |
| [VitaSDK](https://github.com/vitasdk) | Toolchain and development libraries |
| [vitaGL](https://github.com/Rinnegatamante/vitaGL) | Vita rendering library |
| [Jolt Physics](https://github.com/jrouwe/JoltPhysics) | Earlier prototype; verify whether any component is present in the distributed build |

Other projects in [CREDITS.md](docs/project/CREDITS.md) may be development tools or technical references rather than bundled dependencies. The final inventory must distinguish those roles.

## Outstanding review

- Identify all third-party code, libraries and assets in the local source tree and distributed artifacts, including transitive dependencies.
- Record exact upstream revisions and applicable license terms.
- Check permission to redistribute modified upstream code and binaries; publicly accessible code is not automatically licensed for redistribution.
- Identify required copyright notices, license texts, attribution and any applicable corresponding-source obligations.
- Include required notices and license texts with the actual distribution and address any missing permissions before further redistribution of affected material.

No blanket license for upstream work is asserted here. No affiliation or endorsement by Bethesda, Microsoft, Sony or the upstream projects is implied.

Users must provide their own lawfully obtained original game files. The project is intended to use those files locally; this requirement does not by itself resolve rights in the distributed application.

For attribution corrections or licensing concerns, please open an issue on the project repository.
