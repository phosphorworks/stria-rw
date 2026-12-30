<!-- SPDX-FileCopyrightText: 2026 Phosphor Works Team -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# stria-rw

Pure-Stria Rain World engine with offline asset compiler (`rwassets`), binary packs (`rw-pack`), frozen `Scenario` loader (`rw-scenario`), and deterministic simulation (`rw-sim`, `rwsim`).
This repository contains clean-room code only and ships no copyrighted game assets.

## Features

- Compiles local Rain World installations and mod overlays into five versioned binary packs with `rwassets`.
- Extracts Unity `resources.assets` atlases, AssetBundle audio clips, PNG images, and planar M77 room screens.
- Precomputes shortcut BFS paths, terrain proximity fields, and `AImap` tile accessibility bitmasks at pack time.
- Memory-maps frozen `Scenario` packs via `mmap` with O(1) name hash tables and CRC32 verification.
- Simulates active regions and whole worlds deterministically across threads in `rw-sim`, with headless benchmarking in `rwsim`.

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
/tmp/rwassets --help
/tmp/rwsim --help
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for pull request rules, commit sign-off, and licensing details.

## License

The code, tools, tests, and documentation use GPL-3.0-or-later.
Configuration files use CC0-1.0.
Full license texts are in `LICENSES/`.
