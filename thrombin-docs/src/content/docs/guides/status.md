---
title: "STATUS — thrombin"
description: "milestone: v0.2.0 (pre-1.0) toolchain: Blood 0.0.26 (export PATH=\"$HOME/.blood/bin:$PATH\") verified: local macOS arm64 (2026-12-28); CI workflow runs blood check, blood lint, blood"
type: how-to
sidebar:
  order: 2
---
milestone: v0.2.0 (pre-1.0)
toolchain: Blood 0.0.26 (`export PATH="$HOME/.blood/bin:$PATH"`)
verified: local macOS arm64 (2026-12-28); CI workflow runs `blood check`, `blood lint`, `blood test`
and the coag fuzz gate.

## Gate (ratchet: these counts are floors, never lowered)

| Gate | Command | Last local result |
|---|---|---|
| Typecheck | `blood check` | ok |
| Lint | `blood lint` | 0 findings |
| Tests | `blood test` | **194/194** |
| Fuzz gate | `blood test -k 'gate G9'` | **5/5** |
| Fuzz reference campaign | `blood run thrombin.fuzz.main` | **40,960 execs, 0 failures** |

Reducing a test, skipping a gate, lowering a count or changing an assertion to make a gate pass is a
regression. New tests and campaigns raise the floor; nothing lowers it.

## Shipped state

- **Core + derive** (`thrombin`): typed `@derive(thrombin.Error)` with templates, codes, help, URLs,
  severity, retry hints, HTTP status, sources, JSON payload and `Show`/`Diagnostic` output.
- **Report + context**: erased `Report`, `ctx`/`ctx_at`, attachments, notes, typed `is`/`take`,
  severity-driven `exit_code`, and `Group` aggregation.
- **Renderers + snapshots**: `Graphical`, `Compact`, `Json`, `Github` handlers, `RenderOptions`
  (width, color, backtrace, sanitization, clamping) and the neutral `Snapshot` model.
- **Interop adapters**: `Report.snapshot`, `Report.from_snapshot`, `Snapshot.render` and
  `Snapshot.render_with` let foreign diagnostics render through thrombin (gate G10).
- **Integrations**: `std.log`, OpenTelemetry log records, HTTP status/body, JSON-RPC/MCP headers and
  GitHub annotations, plus the `thrombin.cli` explainer.
- **Fuzzing**: five coag targets under `fuzz/`, pinned to coag `v0.1.1`, with a committed reference
  ledger at `ledger/thrombin.jsonl`.
- **Docs**: `ARCHITECTURE.md`, `ROADMAP.md`, `README.md` (usage, benchmarks, fuzzing, adopting),
  `docs/hardening.md`, `docs/CLAIMS.md` and this ratchet.

## External adoption

- glotte v0.3.0+ renders its CLI diagnostics through thrombin's `Snapshot` + `Handler.Compact`.

## Known gaps

- Pre-1.0; `Report` captures metadata and JSON at the erasure boundary because Blood has no
  `dyn`/`Any`.
- Site capture is explicit via `Site.at`; Blood 0.0.26 does not provide `@caller`.
- Backtraces are explicit frames, not symbolicated stacks.
- The `halyard` CI job is read-only and non-blocking while the Blood branch builds on hosted runners.
