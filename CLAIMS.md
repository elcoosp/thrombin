# thrombin — claims ledger

Every claim below names where it is checked. A claim without a check is not made.
Ratchet: a claim is never weakened to make a gate pass; counts only move up.

| Claim | Where | Status |
|---|---|---|
| 194 tests pass on Blood 0.0.25 | `blood test` (2026-12-28) | tested |
| `blood check` is clean and `blood lint` has 0 findings | `blood check`, `blood lint` (2026-12-28) | tested |
| The library package is pure: `caps: []`, no dependencies | `thrombin/package.blood`; `blood check` | inspected |
| Four handlers render the same report (`Graphical`, `Compact`, `Json`, `Github`) | `thrombin/render.blood`, renderer tests | tested |
| Untrusted text is sanitized and clamped by default | `sanitize_text`, `clamp_text`, `RenderOptions`; adversarial gate G8 | tested |
| Reports preserve typed downcast through context/attachments/notes | report tests; coag target `thrombin-report-roundtrip` | tested |
| Neutral snapshots can be rehydrated and rendered for foreign diagnostics | `Report.from_snapshot`, `Snapshot.render`, `Snapshot.render_with`; gate G10 | tested |
| Four coag targets run clean over 16,384 executions | `ledger/thrombin.jsonl`; `blood run thrombin.fuzz.main` (2026-12-28) | tested |
| CI runs check, lint, tests and the fuzz gate | `.github/workflows/ci.yml`; GitHub Actions run on main | tested |
| Release benchmarks are recorded with workload and machine | `README.md` Benchmarks; `bench/bench.blood`; `docs/hardening.md` (2026-12-27) | measured |
| glotte CLI v0.3.0+ uses thrombin Snapshot diagnostics | glotte repo CLI tests (17/17); integration note from GLOT-1 | reported |
| Licensed MIT OR Apache-2.0 | `LICENSE`, `LICENSE-MIT`, `LICENSE-APACHE`, README License | inspected |
