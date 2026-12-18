# Third-party software

RetroPixel's own frontend is closed-source. The following third-party software has its own independent licensing terms. Those terms are not replaced by RetroPixel's distribution terms.

- SameBoy — emulation core, pinned to commit `ea667ad79aa28409f034b1fd6da7304e1844750d`. See the included `SameBoy-LICENSE.txt` and the [upstream source](https://github.com/LIJI32/SameBoy/tree/ea667ad79aa28409f034b1fd6da7304e1844750d).
- Qt — dynamically linked user interface toolkit, used under LGPLv3 for the LGPL-covered modules. See [Qt licensing](https://doc.qt.io/qt-6/licensing.html) and the included `licenses/LGPL-3.0-only.txt` and `licenses/GPL-3.0-only.txt`. Users may replace the LGPL-covered shared libraries with compatible modified versions and debug those modifications.
- SDL3 — dynamically linked audio library. See the included `licenses/SDL3-LICENSE.txt` and the [SDL licence](https://github.com/libsdl-org/SDL/blob/main/LICENSE.txt).

## Windows release inventory and corresponding sources

`bundled-runtime.tsv` records the package names, exact installed versions, package paths and SHA-256 hashes of shipped DLLs. `bundled-package-details.txt` records installed package metadata; `licenses/` contains available upstream notices from the build environment.

For v0.1.0 Alpha, the [third-party source archive](https://github.com/winxuser/RetroPixel-Releases/releases/download/v0.1.0-alpha/RetroPixel-0.1.0-alpha-windows-third-party-sources.tar) includes the collected corresponding source inputs for Qt, GLib, Graphite2, gettext, libiconv and the GCC runtimes, matching MSYS2 build recipes and patches, the pinned SameBoy source, component inventory and checksums. It is available separately, at no charge. The RetroPixel proprietary frontend is not included. The archive is not required to run RetroPixel.

The package collector verified source-file checksums; upstream PGP signatures were not independently verified. See `licenses/LGPL-2.1-only.txt` for the LGPL 2.1 text.

## Linux test packages

The native Linux archive links to system-installed Qt and SDL3 libraries rather than redistributing them. The SameBoy licence accompanies the compiled core modules. System library licences remain applicable.

No commercial ROMs or proprietary boot ROMs are distributed with RetroPixel.
