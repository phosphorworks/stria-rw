<!-- SPDX-FileCopyrightText: 2026 Phosphor Works Team -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# stria-rw

Pure-Stria Rain World engine, offline asset compiler (`rwassets`), and room-sharded SoA simulation.
This repository contains engine code only and ships no copyrighted game assets.

## Overview

`stria-rw` builds a clean-room Rain World runtime in Stria on top of `stria-pkgs`.
It compiles local game installations into zero-copy binary packs (`rwassets`), loads immutable `Scenario` data via
`mmap`, and runs a deterministic room-sharded SoA simulation.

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
