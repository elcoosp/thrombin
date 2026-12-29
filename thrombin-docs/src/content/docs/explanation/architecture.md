---
title: "Architecture"
description: "Thrombin is Blood's error-handling library: thiserror + anyhow + eyre, rebuilt for Blood's fails { E } system, its compile-time derivers (std.meta), and its value-oriented ownershi"
type: explanation
sidebar:
  order: 1
---
**Thrombin** is Blood's error-handling library: `thiserror + anyhow + eyre`, rebuilt for Blood's
`fails { E }` system, its compile-time derivers (`std.meta`), and its value-oriented ownership model.

> The library was designed under the working name *cicatrix*. The name is **Thrombin**; every type,
> package, environment variable and code prefix uses `thrombin` / `THROMBIN`. `cicatrix` is not a
> dependency, an alias, or a namespace anywhere in this repository.

Read this file top to bottom before changing public signatures. The frozen contract is §4; anything
marked *frozen* cannot move without an ADR (`docs/decisions/ADR-NNN-*.md`).

---

## 1. Goals and non-goals

**Goals**

1. **Typed errors that carry metadata.** A single `@derive(thrombin.Error)` on a Blood enum or struct
   generates `std.Show`, a `thrombin.Diagnostic` impl, direct methods, and `From`-style constructors.
   No hand-written formatting, no registry boilerplate, no allocations at construction.
2. **An erased, context-rich path.** `thrombin.Report` is a concrete, `Discard` value usable as
   `fails { thrombin.Report }`, with `.ctx(...)`, attachments, notes, site capture, causal chains and
   typed downcast back to the original error.
3. **Renderers that fit the ecosystem.** One message, four shapes: terminal (`Graphical`), log line
   (`Compact`), structured (`Json`), CI annotations (`Github`). Exit codes are derived from severity.
4. **Bridge to `std.log`, OTel, HTTP, JSON-RPC/MCP, and GitHub Actions.**
5. **Exhaustive adoption.** A variant without an `@error` attribute never blocks the build: a fallback
   message (`Type.Variant { field: value }`) is generated.
6. **Zero happy-path cost.** A `fails { E }` function returning or propagating an error allocates
   nothing extra. Formatting happens only when a renderer is called. Measured in `bench/`.

**Non-goals**

- Replacing `fails { E }` or the Blood runtime's uncaught-failure handler. Thrombin is additive.
- Runtime stack unwinding / symbolic backtraces. Blood 0.0.25 exposes site ids
  (`std.dbg_site()`), not a symbolicated stack; backtrace support is explicit frames + opt-in sites.
- A logging framework. `integrations/log.blood` adapts `Report` to `std.log`; it does not implement
  sinks, sampling, or exporters.
- A `dyn Error` trait object. Blood has no `dyn`; erasure is a concrete struct with a serialized
  payload (§6).

---

## 2. Ground truth (Blood 0.0.25)

Verified against the pinned toolchain (`~/.blood/bin/blood`, 0.0.25) and existing Blood packages:

| Fact | Consequence for Thrombin |
|---|---|
| `@derive(X)` is a compile-time deriver keyed by a trait `X` carrying `@deriver(fn, attrs:, outputs:, uses:)`. | `thrombin.Error` is a marker trait with `@deriver(thrombin.derive_error, ...)`. |
| `@deriver` functions are Blood functions `fn(std.meta.Schema) -> std.meta.DerivePlan`; refusals are `std.meta.Refused { field, reason }`. | Template errors, bad attributes and unsupported shapes are compile-time refusals, not panics. |
| `@derive(Show)` implements `std.Show { fn show(x: Self, mut s: str) }`. `"$x"` calls it. | The deriver emits `impl std.Show for T`; formatting appends literal chunks and field values directly into `s`. |
| Attributes are `@name(...)` (never `#[...]`). Enum variants expose `.attrs` in the schema. | Syntax is `@error("...")`, `@code("CFG-001")`, `@source`, etc. |
| `fails { E }` requires an error type that satisfies `Discard`; `?` propagates **the same type** — Blood has no implicit `From` conversion on `?`. | The deriver emits explicit constructors (`T.from_<field>(cause)`) and Thrombin offers `Report.from(e)` / `Report.ctx`. Docs never promise Rust-style `?` conversion. |
| No `dyn`, no trait objects, no associated types, no generic trait methods. | Type erasure uses a concrete `Report` struct holding metadata and a JSON payload (§6). |
| `std.Json` has `encode<T: Json>(T) -> str` and `decode<T: Json>(str) -> T fails { std.json.Bad }`. | Typed downcast re-decodes the stored payload with the concrete type at the call site. |
| `std.meta` exposes field/variant attributes and `has_impl`, so a deriver can see what it is given. | The deriver is fully static: zero runtime reflection. |
| `std.dbg_site()` is only legal as the immediate site of a diagnostic call; `@caller`/`std.Site` is refused as `not_built_yet` in 0.0.25 ("comes with the seed's std.Site"). | Site capture is explicit: `Site.at(file, line, col)` via `.ctx_at`; `.ctx` records an unknown site (`Site {}`). GitHub output omits missing coordinates. |
| `std.log` has `Level`, `Field`, spans and `TraceId`/`SpanContext`. | `integrations/log.blood` and `integrations/otel.blood` are adapters over those types. |
| `caps: []` disables host access (env, fs, stdio, clock). | The library is pure. Environment detection is passed in by the caller (`Capture.from_env(get)`). |
| `std.text.show<T: Show>(T) -> str`, `.concat`, `std.bytes.Bytes` for byte buffers. | Renderers build into a buffer and return one owned `str`. |

### 2.1 Language idioms the whole codebase follows

- `pub` on every exported item and exported field; `priv` on every helper and private field.
- No imports: full paths (`thrombin.Report.ctx`, `std.text.show`); bare prelude names
  (`Vec`, `Option`, `Map`, `str`).
- `let` is mutable (no `let mut`). `?` propagates; `catch` handles by variant name.
- `for x in v` borrows the vector; `.clone()` anything kept beyond the loop element.
- One statement per line; `//` and `///` only; no `;`.
- Derived `Copy` types hold no `str`/`Vec` fields.
- Tests live in `*_tests.blood` beside the code; titles are sentences; one `assert` per fact.
- No `unsafe`, no FFI, no panics, no swallowed failures.
- Determinism: output is a pure function of the error value and the options. No clocks, no map order,
  no env reads inside the library.

---

## 3. Layer map

```
                ┌───────────────────────────────────────────────────────┐
 apps / mains   │  Report.exit_code() · Report.render() · Group.render  │
                └───────────────▲───────────────────────────────────────┘
                                │
   ┌────────────────────────────┴───────────────────────────────────────┐
   │ render.blood   Handler{Graphical,Compact,Json,Github}  RenderOptions │
   │ snapshot.blood Snapshot (neutral model, biopsy/otel/… consumers)      │
   │ integrations/  log · otel · http · mcp · github · backtrace           │
   └───────────────▲────────────────────────────────────────────────────┘
                   │ reads Snapshot / Diagnostic / Report
   ┌───────────────┴────────────────────────────────────────────────────┐
   │ report.blood   Report (erased, context frames, typed downcast)      │
   │ group.blood    Group  (deterministic multi-error aggregation)       │
   │ explain.blood  ExplainRegistry (`thrombin explain CFG-001`)         │
   └───────────────▲────────────────────────────────────────────────────┘
                   │ Report.from(e) / .ctx(...)
   ┌───────────────┴────────────────────────────────────────────────────┐
   │ core.blood     Severity · RetryHint · Site · Diagnostic · ErrorAttrs │
   │ derive.blood   @derive(thrombin.Error) deriver (compile time)        │
   └────────────────────────────────────────────────────────────────────┘
```

- **`core`** owns the vocabulary and the `Diagnostic` trait. Nothing above it is needed by user code
  that only wants typed errors.
- **`derive`** turns a plain enum/struct into a `Diagnostic` + `Show` supplier. It is compile-time
  Blood (`std.meta`); it emits only plain Blood items and performs no runtime work.
- **`report`** is the erasure/context layer. It stores a `Snapshot`-shaped value plus frames.
- **`render`** and **`integrations`** never mutate the error; they take it by read borrow and produce
  text/bytes/records.
- **`snapshot`** is the published neutral model: any renderer (`biopsy`, `std.log`, MCP, HTTP, a test
  golden) consumes a `Snapshot` without depending on Thrombin's internals.

Dependency direction is strictly downward. `core` depends on nothing; `report` depends on `core`;
`render`/`snapshot`/`explain` depend on `core` + `report`; `integrations` depend on all of the above.

---

## 4. Frozen public API

Signatures are exact. Implementations may change internals; a signature change requires an ADR.

### 4.1 `core.blood`

```blood
@derive(Copy, Eq, Show)
pub enum Severity { Debug, Info, Warning, Error, Critical }

pub fn Severity.as_str(s: Severity) -> str
pub fn Severity.from_str(s: str) -> Option<Severity>
pub fn Severity.weight(s: Severity) -> u8
pub fn Severity.exit_code(s: Severity) -> u8
pub fn Severity.max(a: Severity, b: Severity) -> Severity

@derive(Copy, Eq, Show)
pub struct RetryHint {
    pub retryable: bool = false,
    pub backoff_ms: u64 = 0u64,
    pub max_attempts: u32 = 1u32,
}

pub fn RetryHint.none() -> RetryHint
pub fn RetryHint.of(backoff_ms: u64, max_attempts: u32) -> RetryHint
pub fn RetryHint.should_retry(h: RetryHint, failures: u32) -> bool
pub fn RetryHint.delay_ms(h: RetryHint, attempt: u32) -> u64

@derive(Eq, Show)
pub struct Site {
    pub id: u64 = 0u64,
    pub file: str = "",
    pub line: u32 = 0u32,
    pub col: u32 = 0u32,
}

pub fn Site.here() -> Site                         // unknown site (no location intrinsic in Blood 0.0.25)
pub fn Site.at(file: str, line: u32, col: u32) -> Site
pub fn Site.is_known(s: Site) -> bool
pub fn Site.render(s: Site) -> str

/// Escape C0, DEL and C1 control bytes as literal `\u00XX` for terminal/log safety.
pub fn sanitize_text(s: str) -> str
/// Truncate on a UTF-8 boundary to at most `max` bytes, appending `...`; `0` = no limit.
pub fn clamp_text(s: str, max: u64) -> str

@derive(Eq, Show)
pub struct Attachment { pub key: str, pub value: str }

/// The metadata contract every `@derive(thrombin.Error)` type implements.
pub trait Diagnostic {
    fn message(x: Self) -> str from {};
    fn code(x: Self) -> str from {};
    fn severity(x: Self) -> Severity from {};
    fn help(x: Self) -> str from {};
    fn url(x: Self) -> str from {};
    fn retry(x: Self) -> RetryHint from {};
    fn http_status(x: Self) -> u16 from {};
    fn causes(x: Self) -> Vec<str> from {};
    fn type_name() -> str from {};
}

/// Header attributes accepted by `@thrombin.Error(...)` on the deriving type.
pub struct ErrorAttrs {
    pub error: str = "",
    pub code: str = "",
    pub help: str = "",
    pub url: str = "",
    pub severity: str = "error",
    pub retryable: bool = false,
    pub backoff_ms: i64 = 0,
    pub max_attempts: i64 = 1,
    pub http: i64 = 500,
    pub source: bool = false,
    pub from: bool = false,
    pub transparent: bool = false,
}
```

`Diagnostic` semantics:

| Method | Contract |
|---|---|
| `message` | The template rendered with the variant's fields. Never empty for a derived type (fallback guaranteed). |
| `code` | `""` when the variant has no code. Format is free (`CFG-001`, `IO-7`, …). |
| `severity` | Defaults to `.Error`; header / variant `@severity("...")` overrides. |
| `help` / `url` | `""` when unset. |
| `retry` | `RetryHint.none()` unless `@retryable` / header attrs say otherwise. |
| `http_status` | Default `500`; `@http(n)` overrides. |
| `causes` | Flattened causal chain, direct cause first, each rendered via the cause's own formatting. `[]` when no `@source`/`@transparent` field. |
| `type_name` | The target type's unqualified name (`"ConfigError"`), used for downcast matching. |

Exit-code table (frozen): `Debug → 0`, `Info → 0`, `Warning → 0`, `Error → 1`, `Critical → 2`.
Warnings are non-fatal; critical maps to the conventional "config/usage" band 2.

### 4.2 `derive.blood` — generated methods

For every type `T` with `@derive(thrombin.Error)` the deriver emits:

```blood
impl std.Show for T
impl thrombin.Diagnostic for T
pub fn T.message(x: T) -> str
pub fn T.code(x: T) -> str
pub fn T.severity(x: T) -> thrombin.Severity
pub fn T.help(x: T) -> str
pub fn T.url(x: T) -> str
pub fn T.retry(x: T) -> thrombin.RetryHint
pub fn T.http_status(x: T) -> u16
pub fn T.causes(x: T) -> Vec<str>
pub fn T.from(cause_or_self) -> T
```

`T.from` is generated on every derived type. When the type declares a single `@from` field on a
single-field variant or struct, `T.from(cause: CauseType)` constructs that variant/struct (and the
field also counts as `@source`). Otherwise `T.from(x: T)` is the reflexive identity conversion.
A type with more than one `@from` field, or `@from` on a multi-field variant/struct, is a compile-time
refusal: use `source: true` for multi-field causes and construct the variant directly.

`Show.show(x, mut s)` appends the rendered template to `s`; it never allocates a temporary message.
`message(x)` is `std.text.show(x)` and is the same text.

### 4.3 `report.blood`

```blood
pub struct Frame {
    pub message: str,
    pub site: Site,
    pub attachments: Vec<Attachment>,
    pub notes: Vec<str>,
}

pub struct Report { /* opaque; affine, Discard */ }

pub fn Report.from<T: thrombin.Diagnostic + std.Json>(e: T) -> Report
pub fn Report.from_meta<T: thrombin.Diagnostic>(e: T) -> Report
pub fn Report.from_message(msg: str) -> Report
pub fn Report.from_frame(msg: str, site: Site) -> Report

pub fn Report.ctx(move r: Report, msg: str) -> Report
pub fn Report.ctx_at(move r: Report, site: Site, msg: str) -> Report
pub fn Report.with(move r: Report, key: str, value: str) -> Report
pub fn Report.note(move r: Report, text: str) -> Report
pub fn Report.when(move r: Report, cond: bool, text: str) -> Report

pub fn Report.kind(r: Report) -> str
pub fn Report.message(r: Report) -> str
pub fn Report.code(r: Report) -> str
pub fn Report.severity(r: Report) -> thrombin.Severity
pub fn Report.help(r: Report) -> str
pub fn Report.url(r: Report) -> str
pub fn Report.retry(r: Report) -> RetryHint
pub fn Report.http_status(r: Report) -> u16
pub fn Report.causes(r: Report) -> Vec<str>
pub fn Report.context(r: Report) -> Vec<Frame>       // outermost first
pub fn Report.attachments(r: Report) -> Vec<Attachment>
pub fn Report.notes(r: Report) -> Vec<str>
pub fn Report.payload(r: Report) -> str              // "" when captured without Json

pub fn Report.is<T: thrombin.Diagnostic>(r: Report) -> bool
pub fn Report.take<T: thrombin.Diagnostic + std.Json>(move r: Report) -> Option<T>
pub fn Report.site(r: Report) -> Site               // innermost known frame site, unknown when none
pub fn Report.exit_code(r: Report) -> u8
```

- `from` requires `std.Json` and captures the JSON payload for `take::<T>()`; `from_meta` captures
  everything except the payload (downcast returns `.None`), so non-Json errors can still be reported.
  Metadata and message are materialised at erasure; Blood has no `dyn` to defer a generic format call.
- `ctx` records a frame with an unknown site (`Site.here()`); `ctx_at` records an explicit `Site`.
  `from_frame(msg, site)` builds a report whose message is context-only (used by adapters).
- `with` attaches to the outermost frame (or creates a top-level frame-less attachment when no context
  exists — `attachments(r)` returns both top-level and frame attachments, outermost first).
- `when(cond, text)` is `note(text)` only when `cond` is true. It keeps call sites declarative.
- `take::<T>()` returns `.Some(t)` iff `kind == T.type_name()` and the payload decodes; otherwise `.None`.
- `Report` is affine: methods take `move r` and hand it back, so chains never copy.

### 4.4 `group.blood`

```blood
pub struct Group { pub errors: Vec<Report> }

pub fn Group.new() -> Group
pub fn Group.push(mut g: Group, move r: Report) -> ()
pub fn Group.len(g: Group) -> u64
pub fn Group.is_empty(g: Group) -> bool
pub fn Group.merge(mut g: Group, move other: Group) -> ()
pub fn Group.severity(g: Group) -> Severity
pub fn Group.exit_code(g: Group) -> u8
pub fn Group.codes(g: Group) -> Vec<str>
pub fn Group.render(g: Group, h: Handler) -> str
pub fn Group.render_with(g: Group, h: Handler, o: RenderOptions) -> str
```

Order is deterministic: insertion order (`Vec`) is preserved by merge (`other` appended). An empty
group has severity `Info`, exit code `0`.

### 4.5 `render.blood`

```blood
@derive(Copy, Eq, Show)
pub enum Handler { Graphical, Compact, Json, Github }

@derive(Copy, Eq, Show)
pub struct RenderOptions {
    pub color: bool = false,
    pub backtrace: bool = false,
    pub show_help: bool = true,
    pub show_url: bool = true,
    pub show_source: bool = true,
    pub max_causes: u32 = 16u32,
    pub width: u32 = 0u32,
    pub sanitize: bool = true,
    pub max_text_bytes: u64 = 0u64,
}

pub fn RenderOptions.default() -> RenderOptions
pub fn RenderOptions.plain() -> RenderOptions
pub fn RenderOptions.with_color(o: RenderOptions, color: bool) -> RenderOptions
pub fn RenderOptions.with_backtrace(o: RenderOptions, on: bool) -> RenderOptions
pub fn RenderOptions.with_sanitize(o: RenderOptions, on: bool) -> RenderOptions
pub fn RenderOptions.with_max_text_bytes(o: RenderOptions, max: u64) -> RenderOptions
// `sanitize = true` (default) escapes C0/DEL/C1 control bytes in every user-supplied text value for
// Graphical, Compact and Github so hostile error text cannot inject ANSI/terminal or line sequences.
// JSON stays structurally escaped (`\u00xx`) and is never double-sanitized.
// `max_text_bytes > 0` clamps every metadata string in all handlers (JSON metadata included; the raw
// `payload` stays verbatim so it remains valid JSON).
// `width > 0` wraps Graphical/Compact/Github lines at that many bytes, continuing at the original
// indentation plus two spaces (splitting on spaces, never inside a UTF-8 sequence).
// `backtrace = true` reveals explicit frames (Report.bt / ctx_with markers) in all graphical
// handlers and in the `backtrace` JSON array; `false` hides them.

pub fn render<T: thrombin.Diagnostic + std.Show>(e: T, h: Handler) -> str
pub fn render_with<T: thrombin.Diagnostic + std.Show>(e: T, h: Handler, o: RenderOptions) -> str
pub fn Report.render(r: Report, h: Handler) -> str
pub fn Report.render_with(r: Report, h: Handler, o: RenderOptions) -> str
```

Output contracts:

**Graphical** (terminal, plain unless `color`):

```
error[CFG-001]: config file /etc/app.toml not found
  help: run `app init` first
  see: https://example.dev/errors/CFG-001
  at: src/config.blood:12:5
  context: loading settings
  with: path=/etc/app.toml
  caused by:
    1. unexpected end of file
  retry: yes, in 500 ms (max 4 attempts)  // delay for the next attempt (backoff_ms 250 * 2^1)
```

- `error[CODE]` / `warning[CODE]` / `critical[CODE]` … — the severity word (uppercase for
  `Critical` → `critical`), with `[CODE]` omitted when code is empty. A message with no code reads
  `error: …`.
- Column ordering is fixed: header line, `help:`, `see:`, `at:` (innermost known site first), then
  context frames outermost-first (`context: <message>` followed by its `at:`, `with:` sorted by
  insertion order, `note:` lines, indented four spaces), then `with:` for top-level attachments,
  `note:` for top-level notes (two-space indent), then `caused by:` numbered list, then `retry:`.
  Top-level attachments only; frame attachments stay inside their `context:` block.
- `retry:` prints the delay `RetryHint.delay_ms(h, 2)` (the wait before the next attempt) and the
  maximum attempt count. It is omitted when `retryable` is false.
- ANSI colors (only when `color` is true): error/critical bold red (`ESC[1;31m`), warning bold yellow
  (`ESC[1;33m`), debug/info bold cyan (`ESC[1;36m`), `help:`/`see:` labels cyan (`ESC[36m`), reset
  `ESC[0m`. Plain output is byte-identical to colored output with sequences stripped.
- Backtrace block (only when `backtrace` is true and explicit frames exist): `  backtrace:` followed
  by `    #0 frame`, `    #1 frame`, …
- Wrapping (only when `width > 0`): long lines split at the last space before the limit, or at a
  UTF-8 boundary when no space fits; continuation lines reuse the original leading indent plus two
  spaces. Applies to Graphical, Compact and Github; JSON is never wrapped.
- Colors only wrap the severity word and the `help:`/`see:` labels when `color` is true. Plain output
  is identical to colored output with ANSI sequences stripped.

**Compact** (single line, for logs):

```
CFG-001 error: config file /etc/app.toml not found | context: loading settings | path=/etc/app.toml | cause: unexpected end of file
```

- Segments are `" | "`-separated: header, then `context:`, `note:`, `with:`/`key=value`, `cause:`,
  `retry:`. Empty segments are omitted; help/url are omitted in Compact. No newline at the end.

**Json** (structured; one line, deterministic key order):

```json
{"error":{"type":"ConfigError","code":"CFG-001","severity":"error","message":"...","help":"...","url":"...","http_status":500,"retry":{"retryable":false,"backoff_ms":0,"max_attempts":1},"causes":["..."],"context":[{"message":"loading settings","site":"src/config.blood:12:5","attachments":[{"key":"path","value":"/etc/app.toml"}],"notes":[]}],"notes":[],"attachments":[],"payload":{...}}}
```

- `payload` is `{}` when the report was captured without Json (a `Report.from_meta`) and the raw
  decoded JSON value (verbatim) otherwise; typed (`render(e, .Json)`) path emits `{}`.
- Strings are escaped per RFC 8259 (`\"`, `\\`, control characters 0x00..=0x1f as lowercase `\u00xx`).
- Booleans/numbers are not quoted. Key order is the order above, not map order.

**Github** (GitHub Actions workflow annotations):

```
::error file=src/config.blood,line=12,col=5,title=CFG-001::config file /etc/app.toml not found
```

- Use the innermost known site (frame site first, else target site). `file`/`line`/`col` are omitted
  individually when unknown. `title` is the code when non-empty, else the error kind.
- `%` → `%25`, `\r` → `%0D`, `\n` → `%0A` in the data; commas and colons in property values are
  escaped as `%2C` / `%3A`.
- Help, URL, context, attachments, notes and causes follow as plain lines only when present (the
  message itself stays on the annotation line).
- Severity mapping: Debug/Info → `::debug`, Warning → `::warning`, Error → `::error`,
  Critical → `::error`.

### 4.6 `snapshot.blood` and `explain.blood`

```blood
@derive(Eq, Show)
pub struct Snapshot {
    pub kind: str,
    pub message: str,
    pub code: str,
    pub severity: Severity,
    pub help: str,
    pub url: str,
    pub retry: RetryHint,
    pub http_status: u16,
    pub causes: Vec<str>,
    pub context: Vec<Frame>,
    pub attachments: Vec<Attachment>,
    pub notes: Vec<str>,
    pub payload: str,
    pub site: Site,
    pub backtrace: Vec<str>,
}

pub fn Report.snapshot(r: Report) -> Snapshot
pub fn Snapshot.json(s: Snapshot) -> str
pub fn Snapshot.json_with(s: Snapshot, max_text_bytes: u64) -> str
```

`Snapshot` is the neutral interchange model: `biopsy` (or any other renderer) consumes it and never
links against `Report` internals. `Snapshot.json(s)` emits `{"error":{...}}` with the same shape and
key order as the `Json` handler, plus `"backtrace":[...]` before `"payload"` when explicit frames
exist (the `Json` handler emits it only when `RenderOptions.backtrace` is true).

```blood
@derive(Eq, Show)
pub struct ExplainEntry {
    pub code: str,
    pub title: str,
    pub summary: str,
    pub help: str,
    pub url: str,
}

pub struct ExplainRegistry { /* opaque */ }

pub fn ExplainRegistry.new() -> ExplainRegistry
pub fn ExplainRegistry.add(mut r: ExplainRegistry, e: ExplainEntry) -> ()
pub fn ExplainRegistry.find(r: ExplainRegistry, code: str) -> Option<ExplainEntry>
pub fn ExplainRegistry.len(r: ExplainRegistry) -> u64
pub fn ExplainRegistry.merge(mut r: ExplainRegistry, move other: ExplainRegistry) -> ()
pub fn ExplainRegistry.render(r: ExplainRegistry, code: str) -> str
pub fn Report.explain(r: Report, reg: ExplainRegistry) -> str
```

Lookup is by exact code (case-sensitive); unknown code renders the single line
`unknown error code: CODE`. A known entry renders `CODE: Title`, then `summary`, `help: ...`,
`see: ...` (empty parts omitted) with no trailing newline requirement. Registry errors are data,
not failures. `Report.explain` looks up `Report.code(r)`.

The `thrombin.cli` binary (`thrombin explain CODE` / `thrombin explain --list`) uses a built-in
registry of THR-001..THR-003: usage or missing code exits 1, unknown code exits 2, a known code or
`--list` exits 0.

### 4.7 `integrations/`

```blood
// log.blood
pub fn Severity.to_log(s: Severity) -> std.log.Level
pub fn Report.log_level(r: Report) -> std.log.Level
pub fn Report.log_fields(r: Report) -> Vec<std.log.Field>
pub fn Report.log(r: Report) needs { std.Log }                 // borrow, logs at derived level

// otel.blood
pub fn Severity.otel_number(s: Severity) -> u8                 // 5, 9, 13, 17, 21
pub fn Report.otel(r: Report, trace_id: str, span_id: str) -> str

// http.blood
pub fn Report.status(r: Report) -> u16
pub fn Report.http_json(r: Report) -> str
pub fn Report.http_text(r: Report) -> str

// mcp.blood
pub fn Report.jsonrpc_code(r: Report) -> i64
pub fn Report.jsonrpc(move r: Report, id: str) -> str          // id is a trusted JSON token
pub fn Report.jsonrpc_string(move r: Report, id: str) -> str   // id is an untrusted string, escaped

// github.blood
pub fn Report.github(r: Report) -> str

// backtrace.blood
pub fn Capture.from_env(get: fn(str) -> Option<str>) -> Capture
pub fn Report.ctx_with(move r: Report, msg: str, c: Capture) -> Report
pub fn Report.bt(move r: Report, frame: str) -> Report
pub fn Report.frames(r: Report) -> Vec<str>
```

- `Report.log_fields` emits `code`, `severity`, `kind`, `causes`, `context` (count), and `error` (the
  message) as `std.log.Field` entries; log level comes from severity.
- OTel severity numbers: Debug 5, Info 9, Warning 13, Error 17, Critical 21.
- HTTP status: `Report.status(r)` is `http_status(r)`; default 500. `http_json` is the `Json` handler's
  body; `http_text` is `Graphical.plain` (no ANSI).
- JSON-RPC codes: usage/invalid input maps to `-32602`, missing code/kind defaults to `-32603`.
  `jsonrpc` returns a complete envelope with the supplied `id` (a JSON token already, e.g.
  `"1"`, `"\"abc\""`, `"null"`), the report summary in `message`, and the full `Json` report in
  `data.error`.
- `Capture { pub site: bool = true, pub backtrace: bool = false }`; `from_env` reads
  `THROMBIN_SITE` and `THROMBIN_BACKTRACE` (`"0"`/`"false"` off, anything else on, default: site on,
  backtrace off). `ctx_with` behaves like `ctx` and, when `backtrace` is on, appends the frame marker
  `"frame@<site-render>"` to `Report.frames`. `.bt(frame)` appends an explicit frame. Because Blood
  0.0.25 has no symbolicated stack API, frames are explicit strings + recorded site ids.

---

## 5. The `@derive(thrombin.Error)` deriver

### 5.1 Surface syntax

```blood
@derive(thrombin.Error, std.Json)
@thrombin.Error(code: "CFG-000", url: "https://example.dev/errors/", severity: "error")
pub enum ConfigError {
    @thrombin.Error(error: "config file {path} not found", code: "CFG-001", help: "run `app init` first")
    Missing { path: str },

    @thrombin.Error(error: "invalid value for {key}: {reason}", code: "CFG-002", http: 400)
    Invalid {
        key: str,
        @thrombin.Error(source: true)
        reason: ParseError,
    },

    @thrombin.Error(transparent: true)
    Other {
        @thrombin.Error(source: true)
        cause: std.sys.IoError,
    },

    // no message: fallback "ConfigError.Unknown { detail: boot }"
    Unknown { detail: str },
}
```

Struct errors are single-message errors:

```blood
@derive(thrombin.Error, std.Json)
@thrombin.Error(error: "timed out after {seconds}s", code: "NET-004", retryable: true, backoff_ms: 250, max_attempts: 3)
pub struct Timeout { pub seconds: u64 }
```

Blood attributes are always qualified: every variant/field annotation is `@thrombin.Error(...)` with
named arguments (bare `@error` is not accepted by the compiler). Type-level keys: `error`, `code`,
`help`, `url`, `severity`, `retryable`, `backoff_ms`, `max_attempts`, `http`. They set the defaults
for all variants of an enum and the message for a struct. Variant/field keys override: `error`,
`code`, `help`, `url`, `severity`, `http`, `retryable`, `backoff_ms`, `max_attempts`, `transparent`;
a field key `source` marks the cause field; `from` marks it as a cause *and* requests the typed
`T.from(cause)` constructor for that single-field variant/struct (one `@from` per type).

At most one `@source` field per struct/variant (`Refused` otherwise).

Unknown attribute keys on the variant/type are ignored for forwards compatibility, except malformed
values (bad severity, negative backoff/http outside `0..=599`) which are refusals with the
offending field/variant name.

### 5.2 Template language

- `{name}` interpolates a field via `std.Show` (`"{path}"`).
- `{0}`, `{1}`, … interpolate positional fields (tuple-style variants); out of range is a refusal.
- `{{` and `}}` emit literal `{` and `}`.
- An unmatched `{` or `}` is a refusal pointing at the variant.
- A field referenced in the template that does not exist is a refusal naming the variant and field.
- No expressions in templates: formatting is Show only. Pre-format a field at the call site if needed.
- `@transparent` ignores any template and delegates to the source field: `message` = cause's message,
  `causes` = `[cause message] + cause.causes()`. `Show` behaves the same.

### 5.3 Fallback and exhaustivity

Every variant gets a message. With no `@error`:
- unit variant `Missing` → `"ConfigError.Missing"`
- named variant `Unknown { detail: "x" }` → `"ConfigError.Unknown { detail: x }"` (fields in declaration
  order, `name: value`, separated by `, `)
- positional variant → `"ConfigError.Pt(x, y)"`

Struct fallback: `"Timeout { seconds: 5 }"`. The fallback never fails compilation for a missing
attribute.

### 5.4 Emission model

`derive_error(s: std.meta.Schema) -> std.meta.DerivePlan`:

1. Read `s.target`, its header attrs (`std.meta.def_attrs`) and its shape (enum variants or struct
   fields). Read variant attrs (`v.attrs`) and field attrs (`f.attrs`).
2. Parse and validate every template/attribute; collect refusals early and return
   `DerivePlan.Refuse { field, reason }`.
3. Build the message expression per variant: `std.text.push_str`-style appends of literal pieces and
   `std.Show` calls for fields directly into the `mut s: str` parameter. No temporary `str` per field
   beyond what `Show` itself does.
4. Build `causes`: for each `@source` field, append its rendered message; if the field type itself
   implements `Diagnostic` (checked statically via the schema), append its `causes`. Since the
   deriver cannot always see the impl, the emitted code calls a small runtime helper
   `thrombin.source_of::<F>`? No — Blood has no specialization; emitted code uses
   `std.text.show` for the direct cause and, when the schema already shows `Diagnostic` for the field
   type, also calls `thrombin.Diagnostic.causes(field)`.
5. Emit `Item.Impl` for `std.Show`, `Item.Impl` for `thrombin.Diagnostic`, and `Item.Fn` for the
   direct methods (`T.message`, `T.code`, …). `Item.Fn` bodies call the same generated expressions.
6. Return `std.meta.items(b, items)`.

Refusals always carry the variant or field name in `field` and a single actionable sentence in
`reason` (`"unknown field `{nme}` in @error template"`).

---

## 6. `Report`: erasure, context and cost model

Blood has no trait objects. `Report` therefore stores **metadata + payload** in one concrete value:

```
Report
 ├─ kind: str            // concrete type name ("ConfigError") or "" / "message"
 ├─ message/code/help/url/severity/retry/http_status/causes
 ├─ payload: str         // JSON of the concrete value ("" without Json)
 ├─ frames: Vec<Frame>   // context chain, innermost-last; each owns site/attachments/notes
 ├─ attachments: Vec<Attachment>   // top-level
 ├─ notes: Vec<str>                // top-level
 └─ frames_bt: Vec<str>           // optional explicit backtrace frames
```

**Cost model**

| Operation | Allocations | Notes |
|---|---|---|
| `@derive(thrombin.Error)` construction (`ConfigError { path }`) | 0 | Plain value; `str` fields borrow/own as declared. |
| `fails { ConfigError }` propagation (`?`) | 0 | Compiler native. |
| `Show` on a derived value (`"$e"`) | 1 (`str` result) + field formatting | Renderer appends into its own buffer directly. |
| `render(e, .Graphical)` | 1 result `str` (+ per-field Show temporaries) | No intermediate message. |
| `Report.from(e)` | kind/message/metadata clones + 1 JSON payload | Entry into erased world; the only eager step. |
| `Report.from_meta(e)` | kind/message/metadata clones | No payload; `.take` returns `.None`. |
| `Report.ctx("…")` | 1 `Frame` push; `Site.here()` is one intrinsic | No message formatting. |
| `Report.render*` | 1 result `str` | Single buffer, one pass. |

The "no allocation before display" guarantee belongs to the typed path. `Report` intentionally
materialises text at the erasure boundary because Blood cannot defer a generic format call behind a
non-generic value. This is an explicit ADR (ADR-0002).

**Downcast.** `Report.is::<T>()` compares `kind` to `T.type_name()`. `Report.take::<T>()` decodes
`payload` with `std.json.decode<T>` inside a `try`; any failure returns `.None`. Downcast needs
`T: Diagnostic + std.Json`, which is why the recommended derive line is
`@derive(thrombin.Error, std.Json)`.

**Context chain.** `.ctx(msg)` prepends (outermost-first reads) a `Frame`; `context()` returns frames
outermost first. `.with(k, v)` appends to the current outermost frame, creating a frame with
`message: ""` if none exists; `attachments()` flattens top-level + frame attachments. `.note(t)` and
`.when(cond, t)` append notes. Sites are captured at each `.ctx` (cheap `u64`), rendered as
`file:line:col` when explicit and as `site#<id>` otherwise.

---

## 7. Multi-error `Group`

`Group` is a `Vec<Report>` in insertion order plus deterministic roll-ups:

- `severity` = max by `Severity.weight` (empty → `Info`).
- `exit_code` = `Severity.exit_code(severity)` (empty → 0).
- `codes` = codes of all members in order, skipping `""`.
- `render(Group, .Graphical)` prints a summary header `<severity>: N errors` (the group severity word,
  e.g. `critical: 2 errors`) then each member rendered with `Graphical` (blank line separated).
  `Compact` joins members with `" ; "`. `Json` emits
  `{"errors":[...members...],"count":N,"severity":"..."}`. `Github` concatenates members' annotations.
  An empty group renders its header only (Graphical), `""` (Compact), `{"errors":[],"count":0,
  "severity":"info"}` (Json).

Groups are how structured-concurrency code folds results of `tasks`/`par_map` without losing errors or
order: collect per-index outcomes, then push in index order.

---

## 8. Security hardening

- **Untrusted text never reaches a terminal raw.** Graphical, Compact and Github handlers run
  `sanitize_text` on every user-controlled string (message, help, url, code, kind, site, context,
  attachments, notes, causes, frames) by default; JSON is structurally escaped per RFC 8259.
- **GitHub escaping.** `%`, CR and LF are escaped in data; properties also escape `,` and `:`.
  Sanitization runs before escaping so annotation lines cannot be forged.
- **Bounded output.** `RenderOptions.max_text_bytes` clamps each metadata field on a UTF-8 boundary
  in all handlers; raw payloads are left as valid JSON.
- **Safe JSON-RPC ids.** `jsonrpc` accepts a trusted token; `jsonrpc_string` escapes an untrusted id.
- **No ambient authority.** `caps: []`, zero dependencies, no FFI, no unsafe, no clocks or env reads.
- **Fail closed.** Malformed payloads return `.None` on downcast; malformed templates refuse at
  compile time; retry arithmetic is capped.
- Full threat table and measurements: [docs/hardening.md](/guides/hardening//).

## 9. Determinism, invariants, failure policy

1. **No host access in the core.** `caps: []`. Env/caps-aware helpers take a lookup callback.
2. **No clock or randomness in rendering.** The same value renders to the same bytes.
3. **No map iteration in output.** All ordered collections are `Vec`; insertion order is the contract.
4. **Library paths never panic.** No unchecked indexing on user-controlled data; `.get(i)`/`?` or
   explicit bounds; no `unwrap`-style helpers. Errors from JSON decode are converted to `.None`.
5. **No swallowed failures.** Internal helpers that can fail declare `fails { ... }`; public API
   surfaces never return a failure type except the documented `std.json` decode inside `take`.
6. **UTF-8 safety.** String slicing only at known ASCII boundaries; byte ranges use `std.bytes`.
7. **No debug-only behavior divergence.** Golden outputs are produced by the same code path in tests
   and release.

---

## 10. Module map

| File | Owns |
|---|---|
| `thrombin/core.blood` | Severity, RetryHint, Site, Attachment, Diagnostic, ErrorAttrs |
| `thrombin/derive.blood` | `derive_error`, template parser, emission |
| `thrombin/report.blood` | Frame, Report, context chain, downcast, exit code |
| `thrombin/group.blood` | Group + deterministic renders |
| `thrombin/render.blood` | Handler, RenderOptions, Graphical/Compact/Json/Github renderers |
| `thrombin/snapshot.blood` | Snapshot model + JSON serialization |
| `thrombin/explain.blood` | ExplainEntry, ExplainRegistry |
| `thrombin/integrations/*.blood` | log, otel, http, mcp, github, backtrace adapters |
| `cli/main.blood` | `thrombin explain CODE` binary |
| `examples/*` | Compilable examples (typed error, Report, JSON) |
| `bench/*` | Happy-path and render benchmarks; numbers published in README |

---

## 11. Decisions (ADRs)

- **ADR-0001 — Name.** The library is `thrombin`. `cicatrix` is an unrelated incremental-computation
  engine in another repository and is never referenced here.
- **ADR-0002 — Erasure by materialization.** Blood has no `dyn`/`Any`; `Report` stores rendered
  metadata plus a JSON payload. Lazy formatting stops at `Report.from`. Typed errors remain zero-cost.
- **ADR-0003 — `Diagnostic` trait + direct methods.** Trait impls give generic bounds
  (`T: Diagnostic`); the deriver also emits `T.method(x)` free functions so call sites need no trait
  path. No inherent impls exist in Blood.
- **ADR-0004 — `@source` is texture, not magic.** Sources are identified by attribute, rendered via
  `Show`, and recursively chained when the schema statically shows `Diagnostic` for the field type.
- **ADR-0005 — Explicit sites.** Blood 0.0.25 refuses `@caller` as `not_built_yet` and exposes
  `std.dbg_site()` only for immediate diagnostic calls, so the library cannot capture caller
  coordinates inside `.ctx`. Sites are passed explicitly with `.ctx_at(Site.at(file, line, col), msg)`;
  `.ctx` leaves the site unknown and renderers omit missing coordinates. GitHub annotations degrade
  gracefully. Revisit when Blood ships `std.Site` (`site.blood`).
- **ADR-0006 — Snapshot is the interop boundary.** `biopsy` and any future renderer consume
  `Snapshot`, never `Report` fields.
- **ADR-0007 — Exit codes from severity.** 0 for Debug/Info/Warning, 1 for Error, 2 for Critical.
- **ADR-0008 — Secure rendering by default.** Terminal/log renderers escape control bytes and clamp
  metadata by default; `sanitize(false)` exists for trusted pre-escaped pipelines. JSON is escaped,
  never sanitized as text; `jsonrpc_string` is the untrusted-id entry point.
- **ADR-0009 — Zero-clone report rendering.** `Report.render*` renders directly from borrowed
  `Report` fields instead of materialising an owned `Snapshot`; `render<T>` reuses the same path.

---

## 12. Verification

- `blood check` — whole workspace, zero errors.
- `blood lint` — zero findings.
- `blood test` — every package; gates G0–G7 in `ROADMAP.md`.
- `bench/` — run with `--release`; numbers copied to `README.md`.
- Golden snapshots live as literal expected strings in `render_tests.blood`; any intentional format
  change updates both the test and this document.
