# Changelog

All notable changes to thrombin are documented here. Format follows Keep a Changelog.

## [0.3.1] - 2027-01-01

### Security

- `ExplainRegistry.render` now sanitizes hostile query codes and entry metadata.
- Reference fuzz soak raised to 131,072 executions; ABBA handler ratio added.

## [0.3.0] - 2026-12-31

### Added

- Blood 0.0.28 compatibility; coag dependency pinned to v0.2.1.
- Proof-first registry `inv.toml` (11 invariants with tiers/targets/gates) and `docs/PROOF_HOLES.md`; gate G11 fails on missing registry/proof-hole ledger.
- Fuzz campaigns 6–8: GitHub annotation sanitization, Snapshot adapter rehydration/render, OTel/JSON-RPC envelope escaping; reference soak now 65,536 execs / 0 failures.
- Quiet-host Blood 0.0.28 benchmark medians published in README.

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
