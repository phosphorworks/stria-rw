<!-- SPDX-FileCopyrightText: 2026 Phosphor Works Team -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# stria-rw

`stria-rw` is a pure-Stria Rain World engine with a single root executable and five workspace packages under `pkgs/`.
The root CLI runs the live or headless viewer (`play`), the asset compiler (`assets`), the headless simulator (`sim`), and the audio tool (`audio`).
This repository holds clean-room engine code only and no copyrighted game assets.

## Features

- Compiles Rain World installations and mod overlays into five binary packs with `stria-rw assets`.
- Extracts Unity `resources.assets` atlases and BMFonts, AssetBundle audio clips, PNG images, scene metadata, and M77 room screens.
- Precomputes shortcut BFS paths, terrain proximity fields, and `AImap` tile accessibility bitmasks at pack time.
- Memory-maps frozen `Scenario` packs via `mmap` with O(1) name hash tables and CRC32 verification in `pkgs/scenario`.
- Simulates active regions and whole worlds deterministically across threads in `pkgs/sim`, with headless benchmarking in `stria-rw sim`.
- Mixes spatial room sound effects, UI audio, and phase-locked procedural threat music in `pkgs/audio`, with offline rendering in `stria-rw audio`.
- Renders 12-layer scenes and 20 Rain World SPIR-V shader pipelines over Vulkan in `pkgs/render`, with live and headless viewing in `stria-rw play`.
- Draws depth-parallax `MenuScene` art, BMFont text, Futile UI sprites, HUD widgets, and menus using `stria-2d`.

## Install

`stria-rw` has no release packages yet.
Build from source using the steps in [Build](#build).

## Build

Set `STRIA_STD_DIR` to the Stria standard library directory.
Run `stria` commands from the repository root:

```sh
STRIA_STD_DIR=../Stria/std ../Stria/build/stria check .
STRIA_STD_DIR=../Stria/std ../Stria/build/stria test .
STRIA_STD_DIR=../Stria/std ../Stria/build/stria build .
STRIA_STD_DIR=../Stria/std ../Stria/build/stria run -- --help
STRIA_STD_DIR=../Stria/std ../Stria/build/stria build-native . -o /tmp/stria-rw
/tmp/stria-rw --help
/tmp/stria-rw play --help
/tmp/stria-rw assets --help
/tmp/stria-rw sim --help
/tmp/stria-rw audio --help
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for pull request rules, commit sign-off, and licensing details.

## License

The code, tests, and documentation use GPL-3.0-or-later.
Configuration files use CC0-1.0.
Full license texts are in `LICENSES/`.
