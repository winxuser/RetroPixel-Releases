![RetroPixel — modular handheld emulator](assets/retropixel-banner.png)

# RetroPixel — Game Boy and Game Boy Color emulator for Windows and Linux

RetroPixel is a free, closed-source desktop emulator developed by Winxuser/Hellraiser. It runs Game Boy, Game Boy Pocket and Game Boy Color cartridge games on Windows and Linux using a modular C++ frontend and the SameBoy emulation core. RetroPixel is a software application, not a physical handheld console.

**[v0.1.0 Alpha is now available](https://github.com/winxuser/RetroPixel-Releases/releases/tag/v0.1.0-alpha).** This is an experimental prerelease.

**Official website:** [RetroPixel at Lost Horizons Labs](https://losthorizonsdev.byethost7.com/retropixel.php)

## Supported systems

| System | Hardware model |
| --- | --- |
| Game Boy | DMG-B |
| Game Boy Pocket | MGB |
| Game Boy Color | CGB-E |

The emulator detects Game Boy and Game Boy Color cartridges automatically, with manual hardware selection also available. RetroPixel uses the SameBoy emulation core and a native Qt/SDL3 frontend.

## Downloads

Visit the [Releases page](https://github.com/winxuser/RetroPixel-Releases/releases) for official builds.

| Platform | Package | Testing |
| --- | --- | --- |
| Windows x86-64 | [Portable ZIP](https://github.com/winxuser/RetroPixel-Releases/releases/download/v0.1.0-alpha/RetroPixel-0.1.0-alpha-windows-x86_64.zip) | Automated build, core and packaged-startup tests passed; gameplay testing pending |
| Linux x86-64 | [TAR.GZ (Arch/CachyOS)](https://github.com/winxuser/RetroPixel-Releases/releases/download/v0.1.0-alpha/RetroPixel-0.1.0-alpha-linux-x86_64.tar.gz) | Automated build and core tests passed; manually tested on CachyOS |

The [third-party source archive](https://github.com/winxuser/RetroPixel-Releases/releases/download/v0.1.0-alpha/RetroPixel-0.1.0-alpha-windows-third-party-sources.tar) is a separate optional download for the bundled libraries, not the proprietary RetroPixel frontend. [SHA-256 checksums](https://github.com/winxuser/RetroPixel-Releases/releases/download/v0.1.0-alpha/SHA256SUMS) are available for the release files.

Read the [installation and controls guide](USER_GUIDE.md) and [alpha release notes](CHANGELOG.md).

## Feedback

- [Report a bug](https://github.com/winxuser/RetroPixel-Releases/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/winxuser/RetroPixel-Releases/issues/new?template=feature_request.yml)

Please do not attach downloaded ROMs, copyrighted BIOS files, private saves or sensitive data to public reports.

## Development

The RetroPixel frontend is currently closed-source. This repository is for official releases, documentation and feedback; it does not contain the emulator's development source.

Use of the proprietary application is covered by the [RetroPixel freeware terms](LICENSE.md). Independently licensed components retain their own terms; see [third-party notices](THIRD_PARTY.md). Game Boy and Game Boy Color are trademarks of Nintendo; RetroPixel is an independent project and is not affiliated with Nintendo.
