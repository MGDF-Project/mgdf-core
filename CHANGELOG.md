# Changelog

All notable changes to `mgdf-core` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial extraction from Macri Battle Stars.
- `mgdf::domain`: `Entity`, `EntityManager`, `ComponentManager`,
  `ComponentStorage`, `World`, `View`, `Logger`.
- CMake install/export (`find_package(mgdf 0.1)`).
- CI matrix for GCC, Clang, MSVC.
- Architecture-check CI job enforcing the layering rules from ADRs 001 and 002.

## [0.1.0] — TBD

Initial public release. Scope tracked under `[Unreleased]` until the migration
from Macri Battle Stars is complete.