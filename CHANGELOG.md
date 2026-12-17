# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Recipes for the other five Hardening pieces: left leg, right leg, left arm, right arm and helm

### Changed

- Each Hardening piece is named after its armor piece and shows only on matching pieces; both arms share one list, as do both legs
- The Far Harbor patch now has `Power Armor to the People - Far Harbor.esp` as a master, so it always loads after it
- Built against LEO 2.1.4

### Fixed

- Low Weight and Almost Unbreakable disappearing when taken off with LEO, since Power Armor to the People edits them too
- The unscrappable keyword on every legendary, which LEO removes from its own
- An extra +2 energy resistance on the six Far Harbor legendaries

## [1.3.0] - 2026-06-27

### Added

- An optional Far Harbor patch for the six Far Harbor legendaries
- Seven newer Power Armor to the People legendaries in LEO's format: Persistent Patriot, Repulsing, Razorface, Stable, Reinforcing, General's Regalia and Wasteland Alpha

### Changed

- Every Power Armor to the People legendary is power armor only again, as in 1.2.0, so the patch makes no balance changes of its own; armor you already have keeps its effects

### Fixed

- A missing keyword on some legendary effects

## [1.2.1] - 2025-02-18

### Changed

- Some legendaries go on regular armor again, since they suit it as well

## [1.2.0] - 2025-02-18

### Changed

- Every Power Armor to the People legendary goes on power armor only

## [1.1.0] - 2025-02-18

### Added

- Crafting recipes for every Power Armor to the People legendary

### Changed

- The `[PA]` tag is now `[PAttP]`, at the end of the name
- Editor IDs follow LEO's scheme

### Fixed

- Power Armor to the People legendaries showing at the top of the list

## [1.0.0] - 2025-02-12

First release.

[Unreleased]: https://github.com/aspctt/fo4-power-armor-to-the-people-leo-patch/commits/main
