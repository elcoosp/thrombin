# Hardening: security and performance brainstorm

Thrombin sits at the trust boundary between untrusted error data (messages, context, paths, keys,
payloads) and operator-facing surfaces (terminal, logs, CI annotations, JSON APIs, MCP). This file
lists the threats considered, the chosen mitigations, and the performance work, with the lane that
owns each item.

Status: **planned** → **done**; anything not shipped is marked **accepted** (with a reason) or
**upstream** (blocked on Blood itself).

## 1. Security threat model

Untrusted text can enter Thrombin through: derived `@error` template fields (file paths, user keys,
upstream messages), `Report` context messages, attachments, notes, causes, source `Site` values,
error codes, and JSON payloads. Trusted code chooses handlers/options, but may echo untrusted values.

| # | Threat | Mitigation | Status |
|---|---|---|---|
| S1 | ANSI/terminal escape injection via message, help, URL, context, attachment, note, cause, frame or site file | `sanitize_text`: C0, DEL and C1 bytes render as literal `\u00XX` in Graphical/Compact/GitHub text. Default on (`RenderOptions.sanitize = true`). JSON is structurally escaped, never interpreted. | planned (lane R) |
| S2 | Newline forging in one-line surfaces (Compact) or annotation properties | `sanitize_text` escapes LF/CR/tab inside values; renderer-added separators remain the only newlines. | planned (lane R) |
| S3 | GitHub Actions workflow-command injection | Data escapes `%`, CR, LF; properties also escape `,` and `:`; every text value is sanitized before escaping. | planned (lane R/I) |
| S4 | Unbounded output (gigabyte message/context) causing memory exhaustion | `RenderOptions.max_text_bytes` clamps each user string to N bytes on a UTF-8 boundary with `...`, in text and JSON metadata. Payloads stay raw JSON (must remain valid). `0` = unlimited. | planned (lane R) |
| S5 | JSON injection via `Report.jsonrpc` id token | Keep the raw-token `jsonrpc(move r, id)` for trusted tokens and add `jsonrpc_string(move r, id: str)` which encodes a JSON string id safely. | planned (lane I) |
| S6 | Log injection (CR/LF forging extra log records) | `Report.log` passes the message through `std.Log`; callers keep the message field raw for structured sinks. A compact call `Report.render(r, Compact)` sanitizes for terminal sinks. Document the boundary. | accepted (structured log fields are data) |
| S7 | Malformed JSON payload crashing downcast | `Report.take` catches `std.json.Bad` and returns `.None`; tests cover truncated, wrong-shape and oversized payloads. | planned (lane C) |
| S8 | Indexing/overflow panics on hostile template/attribute values | Deriver validates indices/ranges with checks and `Refused`; retry arithmetic is capped; wrap loops terminate for all widths; adversarial tests cover width 1..64 and huge inputs. | planned (lane C/R) |
| S9 | Secrets/credentials leaking through error text | Callers decide what enters a message; the library adds no env reads (`caps: []`), no timestamps, no machine paths except caller-provided fields. Document "never interpolate secrets into `@error` templates"; add guidance in README. | accepted (documented) |
| S10 | Supply-chain / dependency surface | Zero dependencies, `caps: []`, no FFI, no unsafe, no file/network access in the library. CLI caps limited to `.Stdio, .Env`. | done (verify each gate) |
| S11 | CLI echoing hostile args | `thrombin explain CODE` sanitizes the unknown code before printing. | planned (lane I) |
| S12 | Width-wrap bypass / line-length leak of control data | Wrap runs after sanitization; escaped sequences are plain ASCII and wrap predictably; hard-cut respects UTF-8 boundaries. | planned (lane R) |

## 2. Performance hypotheses

Measured baseline (Apple M4 Mac mini, Blood 0.0.25, release, latest run before hardening):
`Report.from` ~80 ns/op, `Report.ctx` ~25 ns/op, Graphical ~376 ns/op, Compact ~354 ns/op,
Json ~662 ns/op, `Snapshot.json` ~406 ns/op, happy-path `?` ~1.3 ns/op.

| # | Hypothesis | Change | Verification |
|---|---|---|---|
| P1 | `Report.render*` clones the entire report into a `Snapshot` before rendering | Render directly from `Report` fields (or a borrow-only view) for Graphical/Compact/Json/GitHub, avoiding owned cloning | bench before/after; all goldens unchanged |
| P2 | Repeated output concatenation causes reallocations | Pre-size output buffers (capacity estimate) and reuse push helpers | bench before/after; peak allocation probe where possible |
| P3 | JSON writer emits many small pushes | Keep single-pass writer, clamp/sanitize checks inline; avoid building intermediate strings for escaping | bench |
| P4 | `Report.from` calls five Diagnostic getters + JSON encode | Keep metadata capture minimal; measure and confirm no duplicate accessor calls | bench; `@budget(max_heap_allocs: 0)` happy-path construction |
| P5 | Wrap pass copies even when all lines fit | Fast path returns the original string when width=0 or no line exceeds width; avoid extra copies | bench + test |
| P6 | `Group.severity` and rendering | Single pass, no extra allocations; deterministic order | tests |
| P7 | Erasure remains the dominant cost (JSON + Show) | Document; provide `from_meta` for no-payload paths; measure both | bench table |

## 3. Measurement protocol

- All performance numbers come from `blood test bench --release --show-output`.
- Every table in `README.md` is from one release run on this machine; record commit, machine, date.
- Security behavior is covered by adversarial tests (C0/C1/DEL, ANSI, CR/LF, quotes, `%`, `:`, `,`,
  Unicode boundaries, malformed payloads, width extremes).
- `blood check`, `blood lint` and the full `blood test` suite must be green before merging each lane.

## 4. Lane ownership

| Lane | Owns | Scope |
|---|---|---|
| R | `render.blood`, `snapshot.blood`, `explain.blood` + their tests | S1–S4, S12; P1, P2, P3, P5 |
| C | `core.blood`, `report.blood`, `group.blood`, `derive.blood` + their tests | S7, S8; P4, P6 |
| I | `integrations/*`, `cli/main.blood` | S3, S5, S11; integration escaping |
| M | `thrombin/adversarial_tests.blood`, `bench/`, `README.md`, `docs/` | cross-cutting adversarial suite, benchmarks, final numbers |
