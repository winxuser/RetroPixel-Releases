![RetroPixel — modular handheld emulator](assets/retropixel-banner.png)

RetroPixel is a free, closed-source modular handheld emulator developed by winxuser.

**v0.1.0 Alpha is being prepared for release.** Public download files are not available yet.

## Supported systems

| System | Hardware model |
| --- | --- |
| Game Boy | DMG-B |
| Game Boy Pocket | MGB |
| Game Boy Color | CGB-E |

The emulator detects Game Boy and Game Boy Color cartridges automatically, with manual hardware selection also available. RetroPixel uses the SameBoy emulation core and a native Qt/SDL3 frontend.

## Downloads

Visit the [Releases page](https://github.com/winxuser/RetroPixel-Releases/releases) for official builds when they become available.

| Platform | Package | Testing |
| --- | --- | --- |
| Windows x86-64 | Portable ZIP | Automated build, core and packaged-startup tests passed; gameplay testing pending |
| Linux x86-64 | TAR.GZ (Arch/CachyOS) | Automated build and core tests passed; manually tested on CachyOS |

Read the [installation and controls guide](USER_GUIDE.md) and [alpha release notes](CHANGELOG.md).

## Feedback

- [Report a bug](https://github.com/winxuser/RetroPixel-Releases/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/winxuser/RetroPixel-Releases/issues/new?template=feature_request.yml)

Please do not attach downloaded ROMs, copyrighted BIOS files, private saves or sensitive data to public reports.

## Development

The RetroPixel frontend is currently closed-source. This repository is for official releases, documentation and feedback; it does not contain the emulator's development source.

Use of the proprietary application is covered by the [RetroPixel freeware terms](LICENSE.md). Independently licensed components retain their own terms; see [third-party notices](THIRD_PARTY.md). Game Boy and Game Boy Color are trademarks of Nintendo; RetroPixel is an independent project and is not affiliated with Nintendo.
