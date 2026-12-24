# Provenance

## Game input (not in this repository)

- Hello Kitty Roller Rescue, GameCube `GH6EAF`, SHA-256 of `main.dol`: `ff15a273cecdd8d008f34df46d99282d0861e67143cadf5b5666b7fb63968b5a`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.3

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `hello-kitty-roller-rescue-gh6eaf-linux-x86_64.run` | `72ada60519227c847b83296322f45cd067a17b78b85ab8fdc676eb907b203ee1` |
| Windows x64 | `hello-kitty-roller-rescue-gh6eaf-windows-x86_64.exe` | `e1026300b0eb3ee29ea3aa7f4639c4fa606ca14c6decaeda425c76f3ac349876` |
| Android arm64 | `hello-kitty-roller-rescue-gh6eaf-android-arm64.apk` | `8f55d5e0c1d9481dc312c065d8d20e0bb7ba3e1c5f7b6291c9fa2a4af84a8ed8` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `5edcd97a8040bb4d02544514998df20b15785244` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.21` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `3afce85e80091062fe991789825548c9d95c1408` |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a program from the game's name and code. They contain no game art.
