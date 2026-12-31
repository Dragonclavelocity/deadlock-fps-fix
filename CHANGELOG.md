# Changelog

All notable changes to Deadlock FPS Fix are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## 1.0.15 — 31 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the build
- Backup restore keeps DPI settings

## 1.0.14 — 30 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the build
- Backup restore keeps DPI settings

## 1.0.13 — 28 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the build
- Backup restore keeps DPI settings

## 1.0.12 — 26 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the build
- Backup restore keeps DPI settings

## 1.0.11 — 25 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the build
- Backup restore keeps DPI settings

## 1.0.10 — 24 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the current build
- Backup restore keeps DPI settings

## 1.0.9 — 22 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the current build after updates
- Backup restore keeps DPI settings intact

## 1.0.8 — 18 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the current build after updates
- Backup restore keeps DPI settings intact

## 1.0.7 — 13 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the current build after updates
- Backup restore keeps DPI settings intact

## 1.0.6 — 10 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the current build after updates
- Backup restore keeps DPI settings intact

## 1.0.5 — 9 December 2026

A maintenance release.

### Fixes

- Shader cache clear covers the current winter patch layout.
- Backup restore keeps DPI settings intact.

## [Unreleased]

## 1.0.4 — 07 December 2026

A maintenance release.

### Fixes

- FOV writes cover the winter balance patch build
- Backup restore keeps DPI settings intact

## 1.0.3 — 06 December 2026

A maintenance release.

### Fixes

- Shader cache clear covers the winter update layout
- Backup restore keeps custom launch options intact

## 1.0.2 — 05 December 2026

A maintenance release.

### Fixes

- FOV writes re-check the current Deadlock build after a game update
- Restore from backup no longer drops launch options

## [1.0.1] - 2026-11-29

### Fixed
- FOV writes to `gameinfo.gi` are re-checked against the current Deadlock build, so a game update no longer leaves a stale `r_aspectratio` value
- Shader cache clear now also removes the DirectX cache from `LOCALAPPDATA` when Steam moved it after a big update
- Restore from a backup no longer drops the launch options

## [1.0.0] - 2026-11-27

### Added
- FPS presets for Deadlock: Competitive, Balanced and Quality, with estimated fps for late-game fights on your hardware and a "Best for your PC" pick.
- Field of view: slider from 70° to 130° with a before and after preview. Up to 90° uses the in-game Camera FOV value; above 90° writes the community `r_aspectratio` value to `game\citadel\gameinfo.gi` (experimental) and can re-apply it after game updates.
- Resolution: native, lower 16:9 and 4:3 stretched presets plus custom sizes, written to `video.txt` and the `-w`/`-h` launch options, with a GPU scaling check for AMD and NVIDIA.
- Shader cache clear (Steam shader pre-cache and the DirectX cache).
- Launch options builder (`-novid`, `-w`/`-h`, `+fps_max`, optional `-vulkan`) with copy to clipboard.
- Backups before every change, history with a "now vs backup" table, one-click restore, and an "Original settings" backup kept forever.
- Settings: game and file detection, behaviour toggles, English and Spanish interface, update check from GitHub Releases, copy diagnostics.

[Unreleased]: https://github.com/Dragonclavelocity/deadlock-fps-fix/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/Dragonclavelocity/deadlock-fps-fix/releases/tag/v1.0.1
[1.0.0]: https://github.com/Dragonclavelocity/deadlock-fps-fix/releases/tag/v1.0.0
