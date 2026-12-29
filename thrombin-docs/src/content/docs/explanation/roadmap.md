---
title: "Roadmap"
description: "Thrombin is built in four milestones and six parallel lanes."
type: explanation
sidebar:
  order: 2
---
Thrombin is built in four milestones and six parallel lanes. Every lane owns disjoint files, has a
gate that proves it, and lands on `main` only after `blood check`, `blood lint` and its gate pass.
[ARCHITECTURE.md](/explanation/architecture//) is the law; this file is the plan of record and changes as lanes
land.

Status legend: `open` → `in progress` → `gated` → `done`.

---

## Milestones

| Milestone | Outcome | Exit criterion |
|---|---|---|
| **M0 — Typed core** | `@derive(thrombin.Error)` + `Report` + context chain + downcast | G0, G1, G2 green |
| **M1 — Renders** | Graphical / Compact / Json / Github handlers, exit codes, golden snapshots | G3 green |
| **M2 — Ecosystem** | `std.log`, OTel, HTTP, MCP/JSON-RPC, GitHub adapters, backtrace capture, benchmarks, README numbers | G4, G5 green |
| **M3 — Scale-out** | `Group`, retry hints on Reports, `explain`, `Snapshot` interop, CLI | G6, G7 green |

---

## Lane table

Each lane is one swarm worker on its own worktree. **Only edit files listed under *Owns*.** Frozen
public signatures in ARCHITECTURE §4 may not change; a genuine need for change is an ADR in
`docs/decisions/` in the same branch.

| Lane | Owns | Depends on | Gate |
|---|---|---|---|
| **A — core + derive** | `thrombin/core.blood`, `thrombin/derive.blood`, `thrombin/core_tests.blood`, `thrombin/derive_tests.blood` | — | G0, G1 |
| **B — report + group** | `thrombin/report.blood`, `thrombin/group.blood`, `thrombin/report_tests.blood`, `thrombin/group_tests.blood` | A (trait only) | G2, G7 |
| **C — render + explain + snapshot** | `thrombin/render.blood`, `thrombin/snapshot.blood`, `thrombin/explain.blood`, `thrombin/render_tests.blood`, `thrombin/explain_tests.blood` | A, B | G3 |
| **D — integrations + CLI** | `thrombin/integrations/*.blood`, `cli/main.blood`, `cli/package.blood`, `thrombin/integrations/*_tests.blood` | A, B, C | G4 |
| **E — examples + bench + docs** | `examples/**`, `bench/**`, `README.md`, `docs/**` | A–D | G5, G6 |
| **Z — integration (me)** | merge, cross-lane fixes, final `blood check`/`lint`/`test`, evidence | all | all |

Lane A is the only lane that may emit code that the others call generically; its `Diagnostic` trait and
`DerivePlan` wiring must land first in the merge order (A → B → C → D → E), though all lanes start in
parallel against the frozen skeleton.

---

## Work items

### M0 — Typed core

- [x] **A1** `core.blood`: Severity, RetryHint (with exponential delay + max attempts), Site, Attachment,
  Diagnostic trait, ErrorAttrs, `@deriver` marker `thrombin.Error`.
- [x] **A2** `derive.blood`: template parser (`{field}`, `{0}`, `{{`, `}}`) with refusals; fallback
  messages for variants and structs; per-variant metadata (`@error`, `@code`, `@help`, `@url`,
  `@severity`, `@http`, `@retryable`, `@backoff_ms`, `@max_attempts`, `@transparent`); `@source`,
  `@from`; emission of `Show`, `Diagnostic`, direct methods, and `from_<field>` constructors.
- [x] **B1** `Report`: `from`, `from_meta`, `from_message`, `ctx`, `ctx_at`, `with`, `note`, `when`,
  accessors, `kind`, `is::<T>`, `take::<T>`, `exit_code`.
- [x] **B2** `Report` site capture + context chain ordering + attachment flattening; deterministic
  behaviour with empty/single/many frames.
- [x] **C1** `render.blood`: options, handlers dispatch, Graphical/Compact/Json/Github, direct buffer
  writes, JSON escaping.

### M1 — Renders

- [x] **C2** Golden snapshots covering: minimal unit variant, template with fields, help/url, source
  cause chain, context + attachments + notes, transparent delegation, JSON payload, colored vs plain
  Graphical, unknown site, all four handlers.
- [x] **C3** `Snapshot` model + `Snapshot.json`; `Report.snapshot`.
- [x] **C4** `ExplainRegistry`: build, lookup, merge, render, `Report.explain`.

### M2 — Ecosystem

- [x] **D1** `integrations/log.blood`: severity mapping, flattened `std.log.Field`s, `Report.log`.
- [x] **D2** `integrations/otel.blood`: severity number mapping, JSON log record with trace/span ids.
- [x] **D3** `integrations/http.blood`: status mapping, JSON/text bodies.
- [x] **D4** `integrations/mcp.blood`: JSON-RPC error codes + envelope.
- [x] **D5** `integrations/github.blood`: workflow annotation escaping and formatting.
- [x] **D6** `integrations/backtrace.blood`: `Capture.from_env`, `ctx_with`, `bt`, `frames` (explicit frames and site ids only; no symbolicated stack in Blood 0.0.25).
- [x] **D7** `cli/main.blood`: `thrombin explain CODE` over a built-in registry; `--list`; exit 2 on
  unknown code, 0 otherwise, 1 on usage.
- [x] **E1** `bench/`: happy path (? propagation), typed error construct (0 allocs), `Show`, `Report.from`,
  `Report.ctx`, `render Graphical/Compact/Json`, `to_json`. Publish measured table in `README.md`.
- [x] **E2** `examples/config`: an end-to-end app with a derived error enum, Report context, and
  `main -> u8` exit code. `examples/report`: multi-error via `Group` + JSON.

### M3 — Scale-out

- [x] **B3** `Group`: push/merge/len/severity/exit_code/codes (done in lane B), deterministic render for all handlers (lane C).
- [x] **B4** Retry hints surfaced on `Report.retry` and rendered (`retry:` line), plus
  `RetryHint.delay_ms` / `should_retry` tests.
- [x] **C5** `ExplainRegistry` + `Report.explain` (already in C4).
- [x] **C6** `Snapshot` interop documentation: `biopsy` can consume `Snapshot`; no Thrombin dependency
  leaks into consumers.

---

## Gates

A gate is a set of tests whose names start with `gate G<n>:`; the lane records the command, pass
count and any measured number in `evidence/G<n>.md`.

| Gate | Proves | Threshold |
|---|---|---|
| **G0** | Core types: severity mapping, exit codes, retry delay/attempts, site rendering, attachment/Diagnostic surface | All assertions pass |
| **G1** | Derive: enum + struct, template interpolation/positional/braces, fallback, source chain, transparent, from ctor, compile-time refusals (via helper tests), all metadata accessors | ≥ 25 test facts; zero runtime allocation for construction measured with `@budget(max_heap_allocs: 0)` on a wrapper |
| **G2** | Report: from/from_meta/from_message, ctx ordering, with/note/when, site capture, is/take downcast both hit and miss, exit code | ≥ 20 facts |
| **G3** | Render: exact golden strings for all handlers, plain vs color, escaping, Github annotations, Snapshot.json, explain; no `str`-building regressions | ≥ 30 facts |
| **G4** | Integrations: log fields/level, OTel record, HTTP bodies, JSON-RPC envelope, GitHub escaping, backtrace capture | ≥ 15 facts |
| **G5** | Workspace: examples build and run to expected output, CLI exit codes, bench runs, README numbers match latest bench run | commands in evidence |
| **G6** | Group + retry + error-path stress (100 errors, 1000 contexts), deterministic output | ≥ 12 facts |
| **G7** | Cross-cutting: reasons/labels for all test invariants (determinism, no panic on odd input, UTF-8, empty strings), final `blood check && blood lint` clean | zero findings |

Numeric budgets that appear in evidence:

- Typed error construction: **0** heap allocations (wrapped test with `@budget(max_heap_allocs: 0)`).
- `Report` happy path: typed error without `Report` incurs **0** remains allocation-free.
- Render: one output `str`; no panic on any handler with empty metadata.

---

## Swarm protocol

1. Base branch `main` contains the docs, skeleton and frozen API.
2. Each worker runs on its own worktree/branch `lane/<letter>`.
3. Implement only your lane's files; never touch another lane's files. A missing signature in the
   skeleton is a blocker: report it, do not invent cross-lane APIs.
4. Run in your worktree: `blood load .` once, then `blood check`, `blood lint`, `blood test` (or your
   gate filter). Tests must be green; lint zero.
5. Commit with a clear message and report: branch, files, commands, results, gate status, gaps.
6. The integrator (lane Z) merges in order A → B → C → D → E, resolves any import-free naming
   conflicts, runs the whole workspace, and records final evidence.

---

## Explicitly out of scope for v0.1

- Symbolicated backtraces (blocked on a Blood runtime API).
- A published `explain` database fetched from the network (the CLI uses a built-in registry).
- Colour themes beyond ANSI severity/label highlighting.
- Automatic `?` conversion between error types (Blood `?` requires the same error type).
- Any dependency on the `cicatrix` repository.


---

## Status (final integration)

All lanes landed on `main` and are green on Blood 0.0.25:

| Area | Status | Evidence |
|---|---|---|
| A — core + derive | done | `core_tests.blood` (G0), `derive_tests.blood` (G1), 151 assertions |
| B — report + group | done | `report_tests.blood` (G2), `group_tests.blood` (G6), 152 assertions |
| C — render + snapshot + explain | done | `render_tests.blood` + `explain_tests.blood` (G3), 38 tests / 95 asserts |
| D — integrations + CLI | done | `integrations_tests.blood` (G4), 22 tests; CLI verified by `blood run` |
| E — examples + bench + README | done | `examples/config`, `examples/report`, `bench/bench.blood`, README numbers |
| F — coag fuzz harness | done | `fuzz/` (4 targets, gate G9), `ledger/thrombin.jsonl`, README Fuzzing |

Final workspace check: `blood check` clean, `blood lint` 0 findings, `blood test` 185/185 passed.

Hardening pass (after the initial swarm): see [docs/hardening.md](/guides/hardening//). Secure rendering
by default (control-byte escaping, GitHub escaping, `max_text_bytes`, `jsonrpc_string`), zero-clone
report rendering, adversarial gate G8 (17 tests incl. deterministic pseudo-fuzz), and release
benchmarks showing `Report.render` Graphical 243 ns/op, Compact 142 ns/op, Json 318 ns/op.

Closed after initial integration:
- `@from` now emits `T.from(cause)` for a single-field `@from` variant/struct; every other type gets
  the reflexive identity `T.from(x)` (deriver output names stay static). Multiple `@from` or
  multi-field `@from` is refused.
- `RenderOptions.width` wraps lines and `RenderOptions.backtrace` reveals explicit frames across all
  handlers, with `Snapshot.backtrace` and JSON support.
- Renderer behaviour, retry lines, Group headers and Thrombin CLI exit codes are reconciled with docs.

Known v0.1 gaps (honest, documented):
- `Report` materialises metadata, message and JSON payload at the erasure boundary (no `dyn` in Blood).
- Site capture is explicit via `Report.ctx_at(Site.at(...), ...)`; `.ctx` leaves the site unknown.
- Backtrace support is explicit frames (`Report.bt`) + opt-in capture markers, not a symbolicated stack
  (Blood 0.0.25 has no stack-capture API).
- Site capture remains explicit (`Report.ctx_at`); Blood 0.0.25 refuses `@caller` as `not_built_yet`
  ("comes with the seed's std.Site (site.blood)").
- `RenderOptions.width` wraps Graphical/Compact/Github lines at the given byte width; `.backtrace`
  reveals explicit `Report.bt`/`ctx_with` frames in all handlers and in JSON (`backtrace` array).
