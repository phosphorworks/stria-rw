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

Pure-Stria Rain World engine, offline asset compiler (`rwassets`), room-sharded SoA simulation (`rw-sim`), hard real-time audio (`rw-audio`), and Vulkan SPIR-V renderer (`rw-render`).
This repository contains clean-room engine code and synthetic test fixtures only, with zero copyrighted game assets.

## Layout

| Path | What |
| --- | --- |
| `stria.toml` | Root Stria virtual workspace manifest |
| `rw-pack/` | 5-blob binary pack format definitions, zero-copy `mmap` readers, and pack writers |
| `rw-scenario/` | Immutable zero-copy `mmap` frozen `Scenario` loader and O(1) query API |
| `rw-sim/` | Deterministic room-sharded SoA simulation kernel, Slugcat physics, doors, items, and XDG saves |
| `rw-audio/` | Hard real-time Rain World audio engine, `VirtualMicrophone`, `MenuMicrophone`, and phase-locked procedural music |
| `rw-render/` | Flat 12-layer `Stage` integrated with `stria-2d`, 20 pure-Stria SPIR-V 1.5 shader pipelines, `VulkanStageRenderer`, `RoomCamera`, depth-parallax `MenuScene`, HUD widgets, and core menus |
| `tools/rwassets/` | Pure-Stria offline Rain World asset compiler and pack inspector CLI |
| `tools/rwsim/` | Headless simulation, determinism verifier, and performance benchmark CLI |
| `tools/rwaudio/` | Audio pack inspector, offline PCM/WAV renderer, determinism verifier, and real-time mixer benchmark CLI |
| `tools/rwview/` | Live Wayland and headless Vulkan viewer, PNG renderer, determinism verifier, and GPU benchmark CLI |
| `LICENSES/` | Full SPDX license texts (`GPL-3.0-or-later`, `CC0-1.0`) |

## Build and test

Run builds and tests through `../workspace/tools/run-slot` with `STRIA_STD_DIR` pointing at `../Stria/std`:

```sh
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria fmt --check .
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria lint .
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria check .
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test .
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test --backend=c rw-pack
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test --backend=c rw-scenario
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test --backend=c rw-sim
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test --backend=c rw-audio
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test --backend=c rw-render
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test --backend=c tools/rwassets
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test --backend=c tools/rwsim
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test --backend=c tools/rwaudio
../workspace/tools/run-slot env STRIA_STD_DIR=../Stria/std ../Stria/build/stria test --backend=c tools/rwview
```

## Rules

- Never commit copyrighted Rain World assets, binary packs, or game text dumps to this repository.
- Run local game-data verification against a read-only install into temporary directories outside the repository.
