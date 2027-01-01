<!-- SPDX-FileCopyrightText: 2026 Phosphor Works Team -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

<!-- BEGIN shared: tools/sync writes this block from workspace/sync/claude-header.md. Change it there. -->
# stria-rw

This file has two parts. The rules that every phosphor-works repository follows come first, from the conventions of
the workspace repository, imported below. The sections after them belong to this repository only: what it is, its
layout, how to build and test it, and its own rules, code, skills and agents, and links to the other repositories.
A section here does not repeat a convention. When a section and the conventions disagree, change one of them so
that they agree.

The Claude Code tooling comes from the plugins that `.claude/settings.json` enables and `workspace/tools/setup`
installs. The `phosphor-works` plugin has the command guard, the shared skills (`phosphor-works:build`, `debug`,
`code-audit`, `record-lesson`, `new-repo`), the shared reviewers, and the lesson index, which adds the lessons that
fit each prompt.

@../workspace/claude/conventions.md
<!-- END shared -->

## Overview

Pure-Stria Rain World engine with a root CLI (`src/main.stria`) and five workspace library packages under `pkgs/`.
This repository contains clean-room engine code and synthetic test fixtures only, with zero copyrighted game assets.

## Layout

| Path | What |
| --- | --- |
| `stria.toml` | Root `stria_rw` package and workspace manifest |
| `src/main.stria` | Root CLI subcommand router (`play`, `assets`, `sim`, `audio`) |
| `src/cli/play.stria` | Live Wayland/X11 and headless Vulkan viewer, PNG renderer, and GPU benchmark subcommand |
| `src/cli/assets/` | Offline Rain World asset compiler and pack inspector subcommand |
| `src/cli/sim.stria` | Headless simulation, determinism verifier, and performance benchmark subcommand |
| `src/cli/audio.stria` | Audio pack inspector, offline WAV renderer, determinism verifier, and mixer benchmark subcommand |
| `pkgs/pack/` | Five-blob binary pack format definitions, zero-copy `mmap` readers, and pack writers (`rw_pack`) |
| `pkgs/scenario/` | Immutable zero-copy `mmap` frozen `Scenario` loader and O(1) query API (`rw_scenario`) |
| `pkgs/sim/` | Deterministic room-sharded SoA simulation kernel, creatures, items, story systems, and saves (`rw_sim`) |
| `pkgs/audio/` | Hard real-time Rain World audio engine, `VirtualMicrophone`, and procedural music (`rw_audio`) |
| `pkgs/render/` | 12-layer `Stage`, 20 SPIR-V shaders, `VulkanStageRenderer`, `RoomCamera`, HUD, and menus (`rw_render`) |
| `LICENSES/` | Full SPDX license texts (`GPL-3.0-or-later`, `CC0-1.0`) |

## Build and test

Run builds and tests through `../workspace/tools/run-slot` with `STRIA_STD_DIR` set to `../Stria/std`:

```sh
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria fmt --check .
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria lint .
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria check .
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test .
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test pkgs/pack
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test pkgs/scenario
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test pkgs/sim
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test pkgs/audio
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test pkgs/render
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test --backend=c .
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria build .
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria run -- --help
```

## Rules

- Never commit copyrighted Rain World assets, binary packs, or game text dumps to this repository.
- Run local game-data verification against a read-only install into temporary directories outside the repository.
