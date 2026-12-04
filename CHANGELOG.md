# Changelog — `armature-graphql-macros`

All notable changes to this crate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier changes are recorded in the workspace [`CHANGELOG.md`](../CHANGELOG.md).

## [Unreleased]

## [0.2.1] - 2026-12-04

### Changed

- The test-only dependencies now require `armature-graphql` 0.9; the older ones pulled `chrono` (unmaintained, RUSTSEC-2026-0543) into any workspace building these tests. No change to the published crate.

## [0.2.0] - 2026-12-04

### Changed

- Raised the MSRV to Rust 1.100 (`rust-version = "1.100"`); the CI MSRV job now checks on 1.100.0.

## [0.1.3] - 2026-10-29

### Changed

- Requires `armature-graphql` 0.8 (was `0.7`).
- CI: actions pinned to commit SHAs, a least-privilege `GITHUB_TOKEN`, and Dependabot for actions.

## [0.1.2] - 2026-09-15

### Changed

- Requires `armature-graphql` 0.6 (was `0.5`).
- Dependencies bumped to their latest releases: `syn` 2.0 → 3.0, `tokio` 1.52 → 1.53.
- Migrate to syn 3.

