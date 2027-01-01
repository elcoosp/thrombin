# thrombin — claims ledger

Every claim below names where it is checked. A claim without a check is not made.
Ratchet: a claim is never weakened to make a gate pass; counts only move up.

| Claim | Where | Status |
|---|---|---|
| 199 tests pass on Blood 0.0.30 | `blood test` (2026-12-30) | tested |
| `blood check` is clean and `blood lint` has 0 findings | `blood check`, `blood lint` (2026-12-30) | tested |
| The library package is pure: `caps: []`, no dependencies | `thrombin/package.blood`; `blood check` | inspected |
| Four handlers render the same report (`Graphical`, `Compact`, `Json`, `Github`) | `thrombin/render.blood`, renderer tests | tested |
| Untrusted text is sanitized and clamped by default | `sanitize_text`, `clamp_text`, `RenderOptions`; adversarial gate G8 | tested |
| Reports preserve typed downcast through context/attachments/notes | report tests; coag target `thrombin-report-roundtrip` | tested |
| Neutral snapshots can be rehydrated and rendered for foreign diagnostics | `Report.from_snapshot`, `Snapshot.render`, `Snapshot.render_with`; gate G10 | tested |
| Eight coag targets run clean over 131,072 executions | `ledger/thrombin.jsonl`; `blood run thrombin.fuzz.main` (2026-12-31) | tested |
| CI runs check, lint, tests and the fuzz gate | `.github/workflows/ci.yml`; GitHub Actions run on main | tested |
| Release benchmarks are recorded with workload and machine | `README.md` Benchmarks; `bench/bench.blood`; `docs/hardening.md` (2026-12-29) | measured |
| glotte CLI v0.3.0+ uses thrombin Snapshot diagnostics | glotte repo CLI tests (17/17); integration note from GLOT-1 | reported |
| OTel and JSON-RPC envelopes escape hostile ids/messages and leak no raw controls | `Report.otel`, `Report.jsonrpc_string`; gate G4 tests | tested |
| ExplainRegistry render sanitizes hostile query codes and entry metadata | `ExplainRegistry.render`; gate G3 adversarial test | tested |
| Licensed MIT OR Apache-2.0 | `LICENSE-MIT`, `LICENSE-APACHE`, README License | inspected |
