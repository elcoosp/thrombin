---
title: "Changelog"
description: "All notable changes to thrombin are documented here."
type: reference
sidebar:
  order: 1
---
All notable changes to thrombin are documented here. Format follows Keep a Changelog.

## [0.2.0] - 2026-12-28

### Added

- Neutral `Snapshot` interop: `Report.from_snapshot`, `Snapshot.render`, `Snapshot.render_with` (gate G10).
- Fuzz harness under `fuzz/` with five coag campaigns and committed reference ledger `ledger/thrombin.jsonl`.
- Dual license: MIT OR Apache-2.0 (`LICENSE-MIT`, `LICENSE-APACHE`).
- Ratchet ledgers: `docs/STATUS.md` and `docs/CLAIMS.md`.

### Changed

- README rewritten as an adoption-focused landing page with verified quickstart and standard flat-square badges.
- CI runs `blood pkg fetch` and the G9 fuzz gate.

### Security

- Added Snapshot JSON and JSON-RPC control-byte fuzz checks (`thrombin-snapshot-json`).

## [0.1.0] - 2026-12-27

### Added

- Initial release: `@derive(thrombin.Error)`, erased `Report`, context frames, four renderers, `Group`,
  integrations, CLI explainer, hardening and adversarial gate G8.
