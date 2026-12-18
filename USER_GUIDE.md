# RetroPixel — User guide

## Windows (64-bit)

1. Download the Windows ZIP from the [official releases](https://github.com/winxuser/RetroPixel-Releases/releases).
2. Extract the entire ZIP into a new writable folder.
3. Run `RetroPixel.exe`. Keep the `modules` and Qt plugin folders alongside the application.

The Windows build is unsigned and experimental. Automated startup tests have passed, but physical audio, controllers and gameplay have not yet been verified on a Windows PC.

## Linux (64-bit, Arch / CachyOS)

The Linux archive is a native package, not a universal AppImage. It requires compatible Qt 6 and SDL3 system libraries. On a fully updated Arch-based system, install them if necessary:

```sh
sudo pacman -S qt6-base sdl3
```

Extract the complete TAR.GZ archive and open its folder in a terminal:

```sh
./RetroPixel
```

Keep the `modules` directory next to the executable. Other Linux distributions and older library versions have not been tested.

## Opening a game

Choose **File → Open ROM** and select a compatible `.gb` or `.gbc` cartridge image that you are entitled to use. Use the hardware model menu before opening a game to override automatic selection.

| Control | Default key |
| --- | --- |
| Direction pad | Arrow keys |
| A | X |
| B | Z |
| Start | Enter |
| Select | Shift |
| Pause / resume | F6 |
| Reset | F7 |
| Fast Forward (2×) | F8 |

Audio is suspended during fast-forward and restored when returning to normal speed.

## Saves

Battery saves are written alongside the ROM as `.sav` files, so the game's folder must be writable. Back up important saves before using an alpha build. Avoid opening the same cartridge file in multiple emulator windows when using the same save file.

Save states are not implemented in this release.

## Troubleshooting

- If the program reports missing cores, make sure the entire archive was extracted, including the `modules` folder.
- If the Linux executable reports missing libraries, check your distribution's Qt 6 and SDL3 versions.
- If a game does not boot, check the selected hardware model and ROM compatibility.
- Report reproducible problems through the [issue tracker](https://github.com/winxuser/RetroPixel-Releases/issues).

No commercial ROMs or proprietary boot ROMs are included. The boot ROM implementation comes from SameBoy.
