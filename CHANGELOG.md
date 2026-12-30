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
