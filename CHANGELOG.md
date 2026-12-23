# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each release groups its entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and marks a breaking change inside the entry.

## [Unreleased]

## [0.2.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.1.2] - 2026-12-11

### Changed

- The compiler range is `^8`, and dependencies are pinned in `mach.toml` (mach#5311).

## [0.1.1] - 2026-12-11

### Changed

- The compiler range admits mach 8: `mach = ">=7.17.0, <9"`.
- The std dependency moves to 10.8.3, the first std release that admits mach 8.

## [0.1.0] - 2026-11-23

### Added

- Initial release for Mach 7 and `std` `^10.0.0`: YAML 1.2 tokenizer (`yaml.scan`), parser (`yaml.parse`), node tree and builders (`yaml.node`), core schema resolver (`yaml.core`, `yaml.schema`), block writer (`yaml.write`), and line/column error reporting (`yaml.error`).
