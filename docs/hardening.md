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
| S1 | ANSI/terminal escape injection via message, help, URL, context, attachment, note, cause, frame or site file | `sanitize_text`: C0, DEL and C1 bytes render as literal `\u00XX` in Graphical/Compact/GitHub text. Default on (`RenderOptions.sanitize = true`). JSON is structurally escaped, never interpreted. | done (lanes R, M) |
| S2 | Newline forging in one-line surfaces (Compact) or annotation properties | `sanitize_text` escapes LF/CR/tab inside values; renderer-added separators remain the only newlines. | done (lanes R, M) |
| S3 | GitHub Actions workflow-command injection | Data escapes `%`, CR, LF; properties also escape `,` and `:`; every text value is sanitized before escaping. | done (lanes R/I, verified in M) |
| S4 | Unbounded output (gigabyte message/context) causing memory exhaustion | `RenderOptions.max_text_bytes` clamps each user string to N bytes on a UTF-8 boundary with `...`, in text and JSON metadata. Payloads stay raw JSON (must remain valid). `0` = unlimited. | done (lanes R, M) |
| S5 | JSON injection via `Report.jsonrpc` id token | Keep the raw-token `jsonrpc(move r, id)` for trusted tokens and add `jsonrpc_string(move r, id: str)` which encodes a JSON string id safely. | done (lane I, verified in M) |
| S6 | Log injection (CR/LF forging extra log records) | `Report.log` passes the message through `std.Log`; callers keep the message field raw for structured sinks. A compact call `Report.render(r, Compact)` sanitizes for terminal sinks. Document the boundary. | accepted (structured log fields are data) |
| S7 | Malformed JSON payload crashing downcast | `Report.take` catches `std.json.Bad` and returns `.None`; tests cover truncated, wrong-shape and oversized payloads. | done (lanes C, M) |
| S8 | Indexing/overflow panics on hostile template/attribute values | Deriver validates indices/ranges with checks and `Refused`; retry arithmetic is capped; wrap loops terminate for all widths; adversarial tests cover width 1..64 and huge inputs. | done (lanes C/R, verified in M) |
| S9 | Secrets/credentials leaking through error text | Callers decide what enters a message; the library adds no env reads (`caps: []`), no timestamps, no machine paths except caller-provided fields. Document "never interpolate secrets into `@error` templates"; add guidance in README. | accepted (documented) |
| S10 | Supply-chain / dependency surface | Zero dependencies, `caps: []`, no FFI, no unsafe, no file/network access in the library. CLI caps limited to `.Stdio, .Env`. | done (verified) |
| S11 | CLI echoing hostile args | `thrombin explain CODE` sanitizes the unknown code before printing. | done (lane I) |
| S12 | Width-wrap bypass / line-length leak of control data | Wrap runs after sanitization; escaped sequences are plain ASCII and wrap predictably; hard-cut respects UTF-8 boundaries. | done (lanes R, M) |

## 2. Performance hypotheses

Measured baseline (Apple M4 Mac mini, Blood 0.0.25, release, latest run before hardening):
`Report.from` ~80 ns/op, `Report.ctx` ~25 ns/op, Graphical ~376 ns/op, Compact ~354 ns/op,
Json ~662 ns/op, `Snapshot.json` ~406 ns/op, happy-path `?` ~1.3 ns/op.

| # | Hypothesis | Change | Verification |
|---|---|---|---|
| P1 | `Report.render*` clones the entire report into a `Snapshot` before rendering | Render directly from `Report` fields (or a borrow-only view) for Graphical/Compact/Json/GitHub, avoiding owned cloning | done — direct Report rendering; goldens unchanged |
| P2 | Repeated output concatenation causes reallocations | Pre-size output buffers (capacity estimate) and reuse push helpers | done — capacity-estimated buffers |
| P3 | JSON writer emits many small pushes | Keep single-pass writer, clamp/sanitize checks inline; avoid building intermediate strings for escaping | done — single-pass writer |
| P4 | `Report.from` calls five Diagnostic getters + JSON encode | Keep metadata capture minimal; measure and confirm no duplicate accessor calls | done — measured 59.9 ns/op; typed construction stays allocation-free |
| P5 | Wrap pass copies even when all lines fit | Fast path returns the original string when width=0 or no line exceeds width; avoid extra copies | done — fast path verified by tests and width bench |
| P6 | `Group.severity` and rendering | Single pass, no extra allocations; deterministic order | done — gate G6/G8 determinism tests |
| P7 | Erasure remains the dominant cost (JSON + Show) | Document; provide `from_meta` for no-payload paths; measure both | done — measured `Report.from`; `from_meta` available |

## 3. Measurement protocol

- All performance numbers come from `blood test bench --release --show-output`.
- Every table in `README.md` is from one release run on this machine; record commit, machine, date.
- Security behavior is covered by adversarial tests (C0/C1/DEL, ANSI, CR/LF, quotes, `%`, `:`, `,`,
  Unicode boundaries, malformed payloads, width extremes).
- `blood check`, `blood lint` and the full `blood test` suite must be green before merging each lane.

## 3.1 Measured results

Run: `blood test bench --release --show-output` on **Apple M4 Mac mini**, **Blood 0.0.25**,
**2026-12-27** (branch `lane/m`, release build, one run). Numbers are informational; no timing
thresholds are asserted.

```
workload | iters | total_ns | ns_per_op
loop + black_box barrier (baseline) | iters=100000 | total_ns=25417 | ns_per_op=0.2
happy path (? propagation, Ok) | iters=100000 | total_ns=130084 | ns_per_op=1.3
error construct (derived, no formatting) | iters=100000 | total_ns=25417 | ns_per_op=0.2
Show: std.text.show(err) | iters=100000 | total_ns=2373875 | ns_per_op=23.7
Report.from(err) | iters=100000 | total_ns=5999375 | ns_per_op=59.9
Report.ctx (frame push) | iters=50000 | total_ns=1273709 | ns_per_op=25.4
Report.render Graphical | iters=10000 | total_ns=2431708 | ns_per_op=243.1
Report.render Compact | iters=10000 | total_ns=1417833 | ns_per_op=141.7
Report.render Json | iters=10000 | total_ns=3177667 | ns_per_op=317.7
Snapshot.json | iters=10000 | total_ns=2903833 | ns_per_op=290.3
sanitize_text clean | iters=10000 | total_ns=518208 | ns_per_op=51.8
sanitize_text hostile | iters=10000 | total_ns=1308208 | ns_per_op=130.8
clamp_text (UTF-8, max 32) | iters=10000 | total_ns=134916 | ns_per_op=13.4
Report.render Graphical hostile sanitize on | iters=10000 | total_ns=1542417 | ns_per_op=154.2
Report.render Graphical hostile sanitize off | iters=10000 | total_ns=198250 | ns_per_op=19.8
Report.render Compact hostile sanitize on | iters=10000 | total_ns=1627958 | ns_per_op=162.7
Report.render Compact hostile sanitize off | iters=10000 | total_ns=199583 | ns_per_op=19.9
Report.render Json hostile sanitize on | iters=10000 | total_ns=1870250 | ns_per_op=187.0
Report.render Json hostile sanitize off | iters=10000 | total_ns=1501708 | ns_per_op=150.1
Report.render Graphical hostile width 40 wrap | iters=10000 | total_ns=3519875 | ns_per_op=351.9
Snapshot.json_with clamp max 32 | iters=10000 | total_ns=3272625 | ns_per_op=327.2
Report.take hit (payload decode) | iters=5000 | total_ns=183875 | ns_per_op=36.7
Report.take miss (empty payload) | iters=5000 | total_ns=137791 | ns_per_op=27.5
```

Observations: sanitize-on costs a length scan on clean input (~52 ns) and the escaping pass on
hostile input (~131 ns); hostile data only reaches the escape path when a control byte is present.
`clamp_text` is a single UTF-8 walk (~13 ns). Width wrapping at 40 bytes adds ~200 ns to Graphical
rendering of a long line. Downcast decode succeeds in ~37 ns and a kind-matched empty payload misses
in ~28 ns (both include the `Vec` pop used to isolate the call).

## 4. Lane ownership

| Lane | Owns | Scope |
|---|---|---|
| R | `render.blood`, `snapshot.blood`, `explain.blood` + their tests | S1–S4, S12; P1, P2, P3, P5 |
| C | `core.blood`, `report.blood`, `group.blood`, `derive.blood` + their tests | S7, S8; P4, P6 |
| I | `integrations/*`, `cli/main.blood` | S3, S5, S11; integration escaping |
| M | `thrombin/adversarial_tests.blood`, `bench/`, `README.md`, `docs/` | cross-cutting adversarial suite, benchmarks, final numbers |

## 5. Remaining accepted and upstream items

- **Accepted — S6 (log injection):** structured `std.log` fields remain raw data; sinks own their
  record framing. Callers that target terminal sinks should render with `Compact` (sanitized text).
- **Accepted — S9 (secrets):** the library performs no environment reads and adds no timestamps or
  machine paths; callers must not interpolate secrets into `@error` templates or `Report` context.
- **Upstream — symbolicated backtraces:** Blood 0.0.25 exposes no stack-capture API; support stays
  explicit frames (`Report.bt`, `Report.ctx_with`) until Blood ships one.
- **Upstream — native caller site capture:** `@caller` is refused as `not_built_yet` in Blood 0.0.25;
  sites stay explicit (`Report.ctx_at(Site.at(...))`) until `std.Site` lands.
- **Accepted — JSON C1 and DEL bytes:** RFC 8259 only requires escaping U+0000..U+001F, so JSON keeps
  C1/DEL characters as valid UTF-8; text handlers escape them through `sanitize_text`.


## 6. Security audit pass (Blood 0.0.29)

Audited parsers, decoders, and size limits after the 0.0.29 migration:

| Surface | Audit result | Regression coverage |
|---|---|---|
| Derive template parser (`{field}`, `{{`, `}}`, positional) | malformed/out-of-range templates refused at comptime; no runtime indexing of user strings | `derive_tests.blood`, gate G1 |
| `sanitize_text` / `clamp_text` | C0/DEL/C1 escaped; byte ceiling preserved on UTF-8 boundaries and idempotent | gate G8; coag `thrombin-sanitize-clamp` |
| JSON renderers / `Snapshot.json_with` | RFC 8259 escaping, size clamp on metadata, no raw C0/DEL in output | gate G8; coag `thrombin-snapshot-json` |
| GitHub annotation encoder | `%`, CR, LF, comma and colon escaped; values sanitized before escaping | gate G8; coag `thrombin-github-annotations` |
| Snapshot → Report rehydration | code/kind/context preserved, renders deterministic, controls sanitized | gate G10; coag `thrombin-snapshot-adapter` |
| OTel / JSON-RPC envelopes | hostile ids/messages escaped, valid JSON object shape | gate G4; coag `thrombin-otel-envelope` |
| Library authority boundary | `caps: []`, no FFI, no `unsafe` | `blood check`; `thrombin/package.blood` |

All eight coag targets completed the 131,072-execution reference soak with zero failures on Blood 0.0.29.
