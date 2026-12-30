<!-- SPDX-FileCopyrightText: 2026 Phosphor Works Team -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# stria-rw

Pure-Stria Rain World engine, offline asset compiler (`rwassets`), and room-sharded SoA simulation.
This repository contains engine code only and ships no copyrighted game assets.

## Features

- Compiles local Rain World installations and mod overlays into zero-copy binary packs with `rwassets`.
- Loads immutable `Scenario` world, atlas, audio, image, and screen data via `mmap`.
- Targets deterministic room-sharded SoA simulation, Vulkan SPIR-V rendering, and hard-RT audio on `stria-pkgs`.

## Install

`stria-rw` is under active development and has no release packages yet.
Build from source using the steps in [Build](#build).

## Build

Set `STRIA_STD_DIR` to the Stria standard library directory and run the `stria` compiler from the repository root:

```sh
STRIA_STD_DIR=../Stria/std ../Stria/build/stria check .
STRIA_STD_DIR=../Stria/std ../Stria/build/stria test .
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for pull request rules, commit sign-off, and licensing details.

## License

The engine code, tools, tests, and documentation use GPL-3.0-or-later.
Configuration files use CC0-1.0.
Full license texts are in `LICENSES/`.
