# Changelog

All notable changes to this project are documented here.

## [Unreleased]

## [0.1.1] - 2026-12-12

### Added

- Initial public release preparation: `docs/guide/*`, docs site
  publishing, and the pre-publish audit.

### Changed

- A non-function event handler or life-cycle hook with no dispatch function
  registered now names the handler and event, and says to call
  `glitter.core/set-dispatch!` before mounting.
- `jolt-lang/time` is pinned at v0.0.21 (was an untagged v0.0.20 sha).
- The `:test` alias pins nexus-jolt by its `v0.1.0` tag as well as its sha.
  The commit is unchanged.

## [0.1.0] - 2026-09-17

### Added

- Initial extraction from [glitter](https://github.com/jlt-commons/glitter):
  the natives-free reconciler (`glitter.core`), `IRender`/`IMemory`
  protocol seam (`glitter.protocols`), hiccup parsing, vdom, assertions,
  error handling, a headless test renderer, and glitter's nexus
  action-log accumulator. See `NOTICE` for full provenance.
