# Proof holes — thrombin

This ledger lists every deliberate proof escape, accepted risk, or upstream-blocked obligation.
The invariant registry lives in [`inv.toml`](../inv.toml) and the ratchet status in
[`STATUS.md`](STATUS.md).

| Hole | Kind | Why accepted / blocked | Residual check |
|---|---|---|---|
| S6 — structured log fields remain raw data | accepted information-flow boundary | `Report.log` feeds structured sinks; sinks own record framing | documented in `docs/hardening.md`; terminal callers use sanitized `Compact` |
| S9 — callers may interpolate secrets into messages | accepted caller responsibility | library performs no environment reads and cannot identify secrets | `caps: []`; no timestamps or machine paths added |
| JSON keeps C1/DEL as valid UTF-8 | accepted encoding choice | RFC 8259 only requires escaping U+0000..U+001F | text handlers still escape C1/DEL via `sanitize_text` |
| Symbolicated backtraces | upstream blocked | Blood exposes no stack-capture API | explicit `Report.bt` / `Report.ctx_with` frames |
| Native caller site (`@caller`) | upstream blocked | Blood refuses it as `not_built_yet` | explicit `Site.at` via `Report.ctx_at` |
| Absolute wall-clock benchmark under load | measurement discipline | shared host has load1 > 8; absolute timings are invalid | quiet-host rerun documented in README Benchmarks; ABBA only for ratios |

No `unsafe`, FFI, or unchecked user-data indexing exists in the library source.
