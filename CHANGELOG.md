<!-- SPDX-FileCopyrightText: 2026 Phosphor Works Team -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# Changelog

All notable changes to `stria-rw` appear in this file.

## [Unreleased]

### Added

- Initial repository scaffold, REUSE and Stria CI workflow, and `pkgs/pack` workspace package.
- Five-blob binary pack format (`world.rwbin`, `atlases.rwbin`, `audio.rwbin`, `images.pngpack`, `screens.m77pack`) with zero-copy `MmapBlob` and O(1) hash tables in `pkgs/pack`.
- Immutable zero-copy `mmap` frozen `Scenario` loader and O(1) query API in `pkgs/scenario`.
- Pure-Stria offline asset compiler CLI (`stria-rw assets`) supporting layered mod `modify/` merging, shortcut BFS, and precomputed terrain proximity and `AImap`.
- Unity `resources.assets` atlas extraction, AssetBundle audio extraction, PNG packing, and planar M77 room screen encoding in `stria-rw assets`.
- Deterministic room-sharded SoA simulation kernel (`pkgs/sim`) with `BodyChunkTable`, terrain proximity early-out, water waves, rain cycles, shortcuts, doors, items, Slugcat physics, and XDG saves.
- Multi-threaded parallel room stepping with ascending-order `RoomCmd` commits and bit-exact 64-bit `state_hash` verification in `pkgs/sim`.
- Headless simulation, determinism verification, and benchmark CLI (`stria-rw sim`).
- O(1) procedural music and name read accessors in `pkgs/pack/src/audio.stria`.
- Deterministic `SoundHintCmd` constants and per-tick ascending-order sound hint drain in `pkgs/sim`.
- Hard real-time audio engine (`pkgs/audio`) with `VirtualMicrophone`, `MenuMicrophone`, `SoundLoader`, `ThreatTracker`, phase-locked `ProceduralMusic`, `MusicPlayer`, and `RwAudioSystem`.
- Offline audio pack inspector, PCM/WAV renderer, determinism verifier, and mixer benchmark CLI (`stria-rw audio`).
- Flat zero-GC 12-layer Futile-replacement `Stage`, 20 pure-Stria SPIR-V 1.5 Rain World shaders, and `VulkanStageRenderer` with `Sampler2DArray` palettes and `vkCmdCopyImage` grabs (`pkgs/render`).
- `RoomCamera`, five HUD widgets (`FoodMeter`, `KarmaMeter`, `RainMeter`, `RegionMap`, `DialogBox`), and five core menu screens (`pkgs/render`).
- Raw metadata and AngelCode BMFont blob storage (`IMG_CAT_SCENE_META`, `IMG_CAT_FONT_META`, `IMG_CAT_FONT_PAGE`) in `pkgs/pack/src/images.stria` and `stria-rw assets`.
- `stria-2d` integration in `pkgs/render` for `SpriteAtlas`, `BmFont`, `NineSlice`, `BasicMultiply` blend pipeline, text layout, and NaN-safe 2D math, plus `Platform.cancel_aborted_target` swapchain error recovery.
- Real Rain World depth-parallax `MenuScene` compositor, BMFont text rendering, Futile UI karma/passage/food sprites, and rounded-border menu styling in `pkgs/render` and `stria-rw play`.
- Live Wayland and headless Vulkan viewer, PNG renderer, determinism verifier, and GPU benchmark CLI (`stria-rw play`).

### Changed

- Move all five library packages under `pkgs/` and replace flat underscore filenames with nested module directories.
- Consolidate `tools/` into a root `stria_rw` package with a `src/main.stria` subcommand router (`play`, `assets`, `sim`, `audio`).
- Split monolithic creature, stage, and menu modules into acyclic submodules under `pkgs/sim/src/entities/` and `pkgs/render/src/{stage,menu}/`.
- Update `stria-pkgs` pins across all manifests to the reorganized `pkgs/` layout.
