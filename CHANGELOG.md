# Changelog

All notable changes to this project are documented here. The format
follows Keep a Changelog, and versioning follows Semantic Versioning.

## [Unreleased]

### Changed

- GitHub Actions bumped to their Node 24 majors (checkout v7,
  upload-artifact v7, download-artifact v8,
  softprops/action-gh-release v3). Dependabot added: one grouped
  monthly PR for Actions — the only ecosystem that applies, since
  the program has zero dependencies. CI gained concurrency
  cancellation; the release step now fails if no files match
  instead of publishing an empty release. Version bumped to 2.1.2
  for the next tag.

### Added

- `screenshots/session.png`: a real terminal capture of Display
  Records after cloning (README hero), with capture notes in
  `screenshots/README.md`. The demo GIF stays at
  `docs/assets/demo.gif`.
- `docs/workflows.md` explaining the CI, Release, and Dependabot
  automation — triggers, permissions, and reasoning — with an
  actions-used table (vendor, link, typical usage). To be updated
  in the same commit as any workflow change.

## [2.1.1] - 2026-11-01

This is the first release to ship the tag-triggered release workflow.
The `v2.1.0` tag was created before the workflow commit landed, so no
release was ever published from it and the tag was left untouched;
the workflow ships here instead.

### Added

- Tag-triggered release workflow (`.github/workflows/release.yml`):
  pushing a tag `v*.*.*` after pushing `main` runs the tests, checks
  the tag matches the `CMakeLists.txt` version, builds on Ubuntu,
  Windows, and macOS, and creates a GitHub Release with one zip per
  platform (binary + LICENSE) plus `SHA256SUMS.txt`; `-` suffix tags
  are pre-releases. Prebuilt binaries start with v2.1.1; earlier
  releases were source-only.

## [2.1.0] - 2026-10-31

Staff-review fixes, applied in four parts. User-visible behaviour is
unchanged except for the whitespace-name fix; the sample-session
transcript is byte-identical to before.

### Fixed

- Salary bounds disagreed between App (0–1,000,000) and the setter
  (any non-negative value). Bounds are now constants on the owning
  type (`Teacher::kMinSalary` / `kMaxSalary`,
  `Student::kMinGpa` / `kMaxGpa`), read by App.
- Whitespace-only names were accepted and stored verbatim. Names are
  now trimmed, and a whitespace-only line is rejected.
- Non-finite input (NaN) could pass the range check on an
  implementation that parses it. Validated input now rejects
  non-finite values explicitly.
- Unhandled exceptions in `main()` terminated without a message.
  `main()` now catches `std::exception`, prints it, and returns 1.

### Changed

- `App` no longer knows concrete types or their fields. A
  `PeepFactory` registry (`include/PeepFactory.h`,
  `src/PeepFactory.cpp`) builds the type menu and prompts for each
  type's fields; adding a type is one registry entry, not an `App.cpp`
  edit.
- `Base` gains `TypeName()`, so a record's type is identifiable
  without `dynamic_cast`.
- `Clone()` and the validated-input helpers are `[[nodiscard]]`.
- Banners go through a shared `PrintBanner` helper (`include/Banner.h`).
- CMake warnings extracted into a `peeps_add_warnings` function;
  `CMakePresets.json` reformatted from a minified single line.
- CI now uses `ctest --preset test`, sets `permissions: contents:
  read`, and adds an Ubuntu Debug + ASan/UBSan job.

### Added

- Tests for the salary upper bound, whitespace/trimmed names,
  non-finite GPA rejection, a student smoke test, empty
  display/clone, invalid menu choice then valid, and factory
  creation through the registry. The test runner names each test
  and isolates exceptions per test.
- README rewritten with Description, Prerequisites, Installation,
  Local Development, and Deployment sections, Mermaid architecture
  and clone-sequence diagrams, and a demo GIF rendered from a real
  terminal session (`docs/assets/demo.gif`).

## [2.0.0] - 2026-10-26

- C++14 to C++17. The old tree did not build under its declared
  C++14, because `InputUtils` used `std::string_view`.
- Fixed the EOF hang: input helpers looped forever on Ctrl-D /
  piped EOF. End-of-input now exits cleanly.
- `App` and input helpers stream-injected (no hard-coded `cin` /
  `cout`), making the code testable.
- `clone()` renamed to `Clone()`; Student/Teacher copy operations
  defaulted; setter invariants added (GPA 0–4, salary non-negative).
- `peeps_core` library target, CMake presets, compiler warnings,
  zero-dependency CTest suite, GitHub Actions CI on Ubuntu, Windows,
  and macOS, MIT LICENSE, `.clang-format`, and a landing-page README
  with a real terminal-captured sample session.
