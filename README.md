<!-- SPDX-FileCopyrightText: 2026 Phosphor Works Team -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# stria-rw

`stria-rw` is a pure-Stria Rain World engine with binary packs (`rw-pack`), frozen `Scenario` loading (`rw-scenario`), and offline asset compilation (`rwassets`).
It provides deterministic room-sharded simulation (`rw-sim`, `rwsim`), hard real-time audio (`rw-audio`, `rwaudio`), and Vulkan SPIR-V rendering (`rw-render`, `rwview`).
The repository holds clean-room engine code only and no copyrighted game assets.

## Features

- Compiles local Rain World installations and mod overlays into five versioned binary packs with `rwassets`.
- Extracts Unity `resources.assets` atlases and BMFonts, AssetBundle audio clips, PNG images, scene `positions.txt` metadata, and planar M77 room screens.
- Precomputes shortcut BFS paths, terrain proximity fields, and `AImap` tile accessibility bitmasks at pack time.
- Memory-maps frozen `Scenario` packs via `mmap` with O(1) name hash tables and CRC32 verification.
- Simulates active regions and whole worlds deterministically across threads in `rw-sim`, with headless benchmarking in `rwsim`.
- Mixes spatial room sound effects, UI audio, and phase-locked procedural threat music in `rw-audio`, with offline rendering and benchmarking in `rwaudio`.
- Renders 12-layer scenes and 20 Rain World SPIR-V shader pipelines over Vulkan in `rw-render`, with live and headless viewing in `rwview`.
- Draws depth-parallax `MenuScene` art, BMFont text, Futile UI sprites, HUD widgets, and menus using `stria-2d`.

## Install

`stria-rw` has no release packages yet.
Build from source using the steps in [Build](#build).

## Build

Set `STRIA_STD_DIR` to the Stria standard library directory and run the `stria` compiler from the repository root:

```sh
STRIA_STD_DIR=../Stria/std ../Stria/build/stria check .
STRIA_STD_DIR=../Stria/std ../Stria/build/stria test .
STRIA_STD_DIR=../Stria/std ../Stria/build/stria build-native tools/rwassets -o /tmp/rwassets
STRIA_STD_DIR=../Stria/std ../Stria/build/stria build-native tools/rwsim -o /tmp/rwsim
STRIA_STD_DIR=../Stria/std ../Stria/build/stria build-native tools/rwaudio -o /tmp/rwaudio
STRIA_STD_DIR=../Stria/std ../Stria/build/stria build-native tools/rwview -o /tmp/rwview
/tmp/rwassets --help
/tmp/rwsim --help
/tmp/rwaudio --help
/tmp/rwview --help
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for pull request rules, commit sign-off, and licensing details.

## License

The code, tools, tests, and documentation use GPL-3.0-or-later.
Configuration files use CC0-1.0.
Full license texts are in `LICENSES/`.
