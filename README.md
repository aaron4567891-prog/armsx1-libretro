# ArmSX1 libretro core

PSX Lab, the PlayStation engine of the ArmSX1 Android app, as a RetroArch (libretro) core named ArmSX1.

| Folder | What it is |
| --- | --- |
| `src/libretro.cpp` | the libretro interface |
| `src/engine` | bus, timers, DMA, GPU commands and video timing, CD-ROM with XA/CD-DA, MDEC, controllers, memory cards |
| `shared` | CPU block runner and ARM64 recompiler, GTE, SPU, software rasterizer and MDEC IDCT, the same files as in the app |
| `deps/libchdr` | CHD reader |

The app is developed in [ARMSX2/ARMSX1](https://github.com/ARMSX2/ARMSX1). Changes to the files in `shared` belong
in both places.

## Building

Windows (MSYS2 UCRT64 GCC):

    cmake -S . -B build/windows -G Ninja -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++
    cmake --build build/windows --target armsx1_libretro

Linux and macOS:

    cmake -S . -B build/native
    cmake --build build/native --target armsx1_libretro

Android arm64 (RetroArch for Android, AYN Thor and other handhelds):

    cmake -S . -B build/android -G Ninja \
      -DCMAKE_TOOLCHAIN_FILE=$ANDROID_HOME/ndk/<version>/build/cmake/android.toolchain.cmake \
      -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24
    cmake --build build/android --target armsx1_libretro

`.gitlab-ci.yml` holds the jobs for libretro's build server.

## Using it

* Put a PlayStation BIOS in RetroArch's system folder: `scph5501.bin`, `scph1001.bin` or `scph7001.bin` (US),
  `scph5502.bin` (Europe) or `scph5500.bin` (Japan). Names are matched without case. The disc's region picks
  the BIOS first.
* Discs: `.chd`, `.pbp`, `.cue`/`.bin`, single-track `.bin`/`.img`/`.iso`, and `.m3u` playlists for multi-disc games
  (switch discs with RetroArch's disc control).
* Memory card 1 is RetroArch's save file (`.srm`). Save states, core options (CPU mode, overclock, TV-border
  crop, controller type) and both controller ports work.
* Copy `armsx1_libretro.info` into RetroArch's info folder to show the core's name and BIOS list.

## Testing without RetroArch

`tools/retro_runner.cpp` is a headless frontend: it loads the core, runs a game, saves a screenshot every five
seconds and the audio as WAV, and can test a save state round trip.

    g++ -O2 -std=c++17 -Iinclude tools/retro_runner.cpp -o retro_runner
    retro_runner armsx1_libretro.dll <system dir> <game.chd> 3600 out 1800 state

## Not yet

Hardware rendering and upscaling, PGXP, widescreen, cheats, memory card 2, multitap, fast boot,
rumble and the app's frame generation.

## Licence

Copyright (C) 2026 ARMSX1 contributors.

The core is free software under the GNU General Public License, version 3 or (at your option) any later version:
see [LICENSE](LICENSE). That covers this repository. It does not cover the ARMSX1 app repository, which keeps its
own terms, and the copyright holders may also use their own code in the ARMSX1 apps under other terms.

Third-party parts keep their licences: `include/libretro.h` (MIT), libchdr (BSD-3-Clause), LZMA SDK (public domain),
zstd (BSD-3-Clause) and miniz (MIT).
