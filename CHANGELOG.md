<!-- SPDX-FileCopyrightText: 2026 Phosphor Works Team -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# Changelog

All notable changes to `stria-rw` appear in this file.

## [Unreleased]

### Added

- Initial repository scaffold, REUSE and Stria CI workflow, and `rw-pack` workspace package.
- Five-blob binary pack format (`world.rwbin`, `atlases.rwbin`, `audio.rwbin`, `images.pngpack`, `screens.m77pack`) with zero-copy `MmapBlob` and O(1) hash tables in `rw-pack`.
- Immutable zero-copy `mmap` frozen `Scenario` loader and O(1) query API in `rw-scenario`.
- Pure-Stria offline asset compiler CLI (`tools/rwassets`) supporting layered mod `modify/` merging, shortcut BFS, and precomputed terrain proximity and `AImap`.
- Unity `resources.assets` atlas extraction, AssetBundle audio extraction, PNG packing, and planar M77 room screen encoding in `tools/rwassets`.
- Deterministic room-sharded SoA simulation kernel (`rw-sim`) with `BodyChunkTable`, terrain proximity early-out, water waves, rain cycles, shortcuts, doors, items, Slugcat physics, and XDG saves.
- Multi-threaded parallel room stepping with ascending-order `RoomCmd` commits and bit-exact 64-bit `state_hash` verification in `rw-sim`.
- Headless simulation, determinism verification, and benchmark CLI (`tools/rwsim`).
- O(1) procedural music and name read accessors in `rw-pack/src/audio.stria`.
- Deterministic `SoundHintCmd` constants and per-tick ascending-order sound hint drain in `rw-sim`.
- Hard real-time audio engine (`rw-audio`) with `VirtualMicrophone`, `MenuMicrophone`, `SoundLoader`, `ThreatTracker`, phase-locked `ProceduralMusic`, `MusicPlayer`, and `RwAudioSystem`.
- Offline audio pack inspector, PCM/WAV renderer, determinism verifier, and mixer benchmark CLI (`tools/rwaudio`).
- Flat zero-GC 12-layer Futile-replacement `Stage`, 19 pure-Stria SPIR-V 1.5 Rain World shaders, and `VulkanStageRenderer` with `Sampler2DArray` palettes and `vkCmdCopyImage` grabs (`rw-render`).
- `RoomCamera`, five HUD widgets (`FoodMeter`, `KarmaMeter`, `RainMeter`, `RegionMap`, `DialogBox`), and five core menu screens (`rw-render`).
- Raw metadata and AngelCode BMFont blob storage (`IMG_CAT_SCENE_META`, `IMG_CAT_FONT_META`, `IMG_CAT_FONT_PAGE`) in `rw-pack/src/images.stria` and `tools/rwassets`.
- `stria-2d` integration in `rw-render` for `SpriteAtlas`, `BmFont`, `NineSlice`, `BasicMultiply` blend pipeline, text layout, and NaN-safe 2D math, plus `Platform.cancel_aborted_target` swapchain error recovery.
- Real Rain World depth-parallax `MenuScene` compositor, BMFont text rendering, Futile UI karma/passage/food sprites, and rounded-border menu styling in `rw-render` and `tools/rwview`.
- Live Wayland and headless Vulkan viewer, PNG renderer, determinism verifier, and GPU benchmark CLI (`tools/rwview`).
