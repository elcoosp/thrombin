<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/elcoosp/thrombin@main/docs/logo.png?v=4231393f" alt="Thrombin Logo" width="300"/>
  <p>
    <strong>Structured, typed error handling for the Blood language — derive once, render everywhere.</strong><br/>
    Thrombin turns a plain Blood enum into a diagnostic error with codes, help, severity, retry hints and causal chains, and adds an erased <code>Report</code> with context for the places where listing every failure type is painful. Render the same error as a terminal report, a log line, JSON or GitHub annotations, with sanitization on by default.
  </p>
  <p>
    <a href="https://github.com/elcoosp/thrombin/actions/workflows/ci.yml"><img src="https://github.com/elcoosp/thrombin/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI status"/></a>
    <a href="https://github.com/elcoosp/thrombin"><img src="https://cdn.jsdelivr.net/gh/elcoosp/thrombin@main/docs/badges/blood.svg" alt="Blood 0.0.25"/></a>
    <a href="https://github.com/elcoosp/thrombin"><img src="https://cdn.jsdelivr.net/gh/elcoosp/thrombin@main/docs/badges/tests.svg" alt="194 tests passing"/></a>
    <a href="https://github.com/elcoosp/thrombin/blob/main/LICENSE"><img src="https://cdn.jsdelivr.net/gh/elcoosp/thrombin@main/docs/badges/license.svg" alt="MIT license"/></a>
  </p>
  <p>
    <a href="#quickstart">Quickstart</a> •
    <a href="#usage">Usage</a> •
    <a href="#benchmarks">Benchmarks</a> •
    <a href="#fuzzing">Fuzzing</a> •
    <a href="#adopting-thrombin">Adopting</a> •
    <a href="#how-it-works">How it works</a> •
    <a href="ARCHITECTURE.md">Architecture</a>
  </p>
</div>

![Thrombin rendering a config error reported from a real example](https://cdn.jsdelivr.net/gh/elcoosp/thrombin@main/docs/demo.png)

## Quickstart

Requires Blood 0.0.25 (`blood --version`). The repository is a Blood workspace with zero external dependencies.

```bash
git clone https://github.com/elcoosp/thrombin.git
cd thrombin
export PATH="$HOME/.blood/bin:$PATH"
blood load .
blood run example.config.main
```

The example exits with status `1` and prints:

```text
error[CFG-002]: invalid value for server.port: expected `number` at column 12
  help: fix the value in the settings file
  see: https://example.dev/errors/
  at: examples/config/main.blood:44:5
  context: loading settings
    with: path=/etc/app/settings.toml
  context: reading server section
    at: examples/config/main.blood:44:5
  note: run `app init --check` to validate the file
  caused by:
    1. expected `number` at column 12
```

Run the whole suite with `blood check && blood lint && blood test` (194 tests).

## Features

- **One derive, full diagnostics.** `@derive(thrombin.Error)` generates `Show`, the `Diagnostic` impl and direct methods (`e.code()`, `e.help()`, `e.severity()`, `e.causes()`) from template attributes. Variants without a message fall back to a readable rendering, so adoption never blocks.
- **Erased `Report` with context.** Build a `fails { thrombin.Report }` from any derived error, chain `.ctx(...)`, attachments `.with(...)`, `.note(...)`, and recover the typed error with `.is::<T>()` / `.take::<T>()`.
- **Four output shapes.** `Graphical`, `Compact`, `Json` and `Github` handlers, plus `Group` aggregation for multi-error workflows and exit codes derived from severity.
- **Secure terminal output by default.** Control bytes (ANSI, C0, DEL, C1) are escaped in text handlers, GitHub annotation escaping covers `%`, commas, colons and newlines, metadata can be clamped with `max_text_bytes`, and `jsonrpc_string` safely encodes untrusted JSON-RPC ids.
- **Ecosystem adapters.** `std.log`, OpenTelemetry log records, HTTP status/bodies, JSON-RPC/MCP envelopes, GitHub annotations and opt-in backtrace frames.
- **Zero dependencies and no ambient authority.** `caps: []`, no FFI, no `unsafe`, no clock or environment reads inside the library; ~1.3 ns/op on the happy `?` path.

## How it works

```mermaid
flowchart TD
    E["@derive(thrombin.Error)<br/>enum / struct"] --> C["core<br/>Diagnostic · Severity · RetryHint · Site"]
    E --> R["Report<br/>erased metadata + context frames"]
    R --> S["Snapshot<br/>neutral interop model"]
    R --> H["render<br/>Graphical · Compact · Json · Github"]
    S --> H
    H --> I["integrations<br/>std.log · OTel · HTTP · MCP · GitHub"]
    R --> X["explain registry / CLI"]
```

The derive is compile-time Blood (`std.meta`): it emits plain `Show` and `Diagnostic` code, so constructing or propagating a typed error allocates nothing beyond its own fields. `Report` is the erasure boundary: it captures metadata, the rendered message, causes and a JSON payload for typed downcast, then carries a chain of context frames. Renderers read the report directly without cloning it, escape untrusted text, and write one output buffer. The full API contract, invariants and ADRs live in [ARCHITECTURE.md](ARCHITECTURE.md); the threat model and benchmark log live in [docs/hardening.md](docs/hardening.md).

## Usage

### Typed errors

```blood
@derive(thrombin.Error, std.Json)
@thrombin.Error(code: "CFG-000", url: "https://example.dev/errors/")
pub enum ConfigError {
    @thrombin.Error(error: "config file {path} not found", code: "CFG-001", help: "run `app init` first")
    Missing { path: str },

    @thrombin.Error(error: "invalid value for {key}: {reason}", code: "CFG-002", http: 400)
    Invalid {
        key: str,
        @thrombin.Error(source: true)
        reason: ParseError,
    },
}
```

Templates support `{field}`, positional `{0}`, and literal `{{` / `}}`. Attributes cover `error`, `code`, `help`, `url`, `severity`, `http`, `retryable`, `backoff_ms`, `max_attempts`, `source`, and `transparent`. A field marked `from: true` on a single-field variant also generates `T.from(cause)`.

### Erased report, context, and exit code

```blood
pub fn main() -> u8 {
    let r: thrombin.Report = thrombin.Report.from<ConfigError>(ConfigError.Missing { path: "/etc/app.toml" })
    let r: thrombin.Report = thrombin.Report.ctx_at(move r, thrombin.Site.at("src/config.blood", 12u32, 5u32), "loading settings")
    let r: thrombin.Report = thrombin.Report.with(move r, "path", "/etc/app.toml")
    std.os.print("${thrombin.Report.render(move r, thrombin.Handler.Graphical)}\n")
    thrombin.Report.exit_code(r)
}
```

`RenderOptions` adds `width` wrapping, explicit backtrace frames, `sanitize`, and `max_text_bytes`:

```blood
let o: thrombin.RenderOptions = thrombin.RenderOptions { width: 80u32, max_text_bytes: 512u64, ..thrombin.RenderOptions.default() }
thrombin.Report.render_with(move r, thrombin.Handler.Graphical, o)
```

### Integrations

```blood
thrombin.Report.log(r)                                      // std.log at the derived level
thrombin.Report.otel(r, trace_id, span_id)                // OTel-shaped JSON record
let (status, body) = (thrombin.Report.status(r), thrombin.Report.http_json(r))
thrombin.Report.jsonrpc_string(r, untrusted_id)           // safe JSON-RPC / MCP error envelope
thrombin.Report.github(r)                                 // ::error annotations for GitHub Actions
```

The CLI explains registered codes:

```bash
blood run thrombin.cli.main -- explain THR-001   # 0: known code
blood run thrombin.cli.main -- explain --list    # 0: list codes
blood run thrombin.cli.main -- explain NOPE      # 2: unknown code
```

More runnable examples: [examples/config](examples/config) and [examples/report](examples/report).

## Benchmarks

Measured on an Apple M4 Mac mini (`Mac16,10`), Blood 0.0.25, release build, 2026-12-27. Reproduce with:

```bash
blood test bench --release --show-output
```

| Workload | Iterations | ns/op |
|---|---:|---:|
| loop + `black_box` barrier (baseline) | 100,000 | 0.2 |
| happy path: `fails` returns Ok, `?` propagation | 100,000 | 1.3 |
| error construct: derived error, no formatting | 100,000 | 0.2 |
| `Show`: `std.text.show(err)` | 100,000 | 23.7 |
| `Report.from(err)` (metadata + JSON payload) | 100,000 | 59.9 |
| `Report.ctx` frame push | 50,000 | 25.4 |
| `Report.render` Graphical | 10,000 | 243.1 |
| `Report.render` Compact | 10,000 | 141.7 |
| `Report.render` Json | 10,000 | 317.7 |
| `Snapshot.json` | 10,000 | 290.3 |
| `sanitize_text` clean / hostile | 10,000 | 51.8 / 130.8 |
| `clamp_text` (UTF-8, max 32) | 10,000 | 13.4 |
| `Report.take` hit / miss | 5,000 | 36.7 / 27.5 |

The typed path stays allocation-free until display. The erasure boundary (`Report.from`) materialises metadata and the JSON payload once; renderers read the report directly without cloning it. Timings vary with machine load; the complete workload list and security threat table are in [docs/hardening.md](docs/hardening.md).

## Fuzzing

The `fuzz/` workspace member dogfoods [coag](https://github.com/elcoosp/coag), Blood's fuzzing and
property-campaign runner, against thrombin's public invariants. The `thrombin` library package stays
at `caps: []` with zero dependencies; only `thrombin.fuzz` depends on coag, pinned to the GitHub
tag `v0.1.0` (peeled `e28edde633ad3c5d0a9d3be6935238d61d4732cf`) in `fuzz/package.blood` and `package.lock`.

Four coag targets run in parallel worker campaigns:

| Target | Invariants checked |
|---|---|
| `thrombin-report-roundtrip` | derived metadata survives context/attachments/notes, `Report.is`/`Report.take` return the original error, exit code matches severity |
| `thrombin-render-invariants` | all four handlers are deterministic and non-empty; sanitize on with color off leaks no control bytes |
| `thrombin-sanitize-clamp` | `sanitize_text` removes and is idempotent on hostile C0/C1/DEL input; `clamp_text` respects its byte ceiling and is idempotent |
| `thrombin-group-aggregate` | group length, codes, max severity, merge counts and all four group renderers agree |

Run the light CI gate (4 targets × 256 executions each, 2 workers):

```bash
blood test -k 'gate G9'
```

Run the full reference campaign (4 targets × 4096 executions each, 4 workers, writes the ledger):

```bash
blood run thrombin.fuzz.main
```

The committed reference run is in [ledger/thrombin.jsonl](ledger/thrombin.jsonl): 16,384 executions,
0 failures, every verdict `Sampled` (novel edges 18 / 14 / 10 / 9). The fuzz harness also surfaced a
packaging bug upstream in coag (sub-packages declared `caps: []` so external consumers could not
grant the capabilities their own code needed, [elcoosp/coag#2](https://github.com/elcoosp/coag/issues/2)),
fixed upstream in v0.1.0. No thrombin invariant failed.

## Adopting thrombin

Thrombin is the shared error/diagnostic layer for the Blood stack: one `@derive`, one `Report`, and
four renderers (`Graphical`, `Compact`, `Json`, `Github`) that every library can emit. Add it as a
pinned GitHub dependency (`blood pkg add github:elcoosp/thrombin@<commit> --path thrombin --name thrombin`)
or copy the snippets below.

### Typed libraries (clot, trabecule)

Own your error enum and derive diagnostics once; `Report.from<T>` erases it for propagation:

```blood
@derive(thrombin.Error, Eq, std.Json)
@thrombin.Error(url: "https://example.dev/errors/")
pub enum StoreError {
    @thrombin.Error(error: "row {id} not found", code: "STORE-404", help: "refresh the table", http: 404)
    RowMissing { id: str },

    @thrombin.Error(error: "write conflict on {table}", code: "STORE-409", severity: "warning", retryable: true, backoff_ms: 50, max_attempts: 3)
    Conflict { table: str },
}

let r: thrombin.Report = thrombin.Report.from<StoreError>(StoreError.RowMissing { id: "42" })
let text: str = thrombin.Report.render(r, thrombin.Handler.Compact)
```

Return `fails { thrombin.Report }` across your APIs, or convert at the boundary with
`Report.from<T>(e)`. Severity drives `Report.exit_code`.

### Foreign diagnostics (aorte CLI, glotte i18n, bsx source maps)

Libraries that already own their messages, plural rules or source spans can feed the neutral
`Snapshot` model without adopting the derive macro. `Snapshot.render` and `Snapshot.render_with`
run the same four handlers, including sanitization and width options:

```blood
let snap: thrombin.Snapshot = thrombin.Snapshot {
    kind: "bsx.CompileError",
    message: localized_message,          // glotte: translated + pluralized text
    code: "BSX-001",
    severity: thrombin.Severity.Error,
    help: "check the source span",
    url: "https://example.dev/bsx/errors/",
    retry: thrombin.RetryHint.none(),
    http_status: 422u16,
    causes: ["parser expected a declaration"],
    context: [thrombin.Frame {
        message: "compiling main.bsx",
        site: thrombin.Site.at(file, line, col),   // bsx: mapped source location
        attachments: [],
        notes: [],
    }],
    attachments: [thrombin.Attachment { key: "span", value: "12:7..12:15" }],
    notes: [],
    payload: "{\"line\":12}",
    site: thrombin.Site.at(file, line, col),
    backtrace: ["bsx.parser.parse"],
}
let cli_text: str = thrombin.Snapshot.render_with(
    snap,
    thrombin.Handler.Graphical,
    thrombin.RenderOptions { color: true, width: 80u32, ..thrombin.RenderOptions.default() },
)
```

- **aorte** renders any library's error through `Snapshot.render_with` or `Report.render_with` and
  uses `thrombin.Group` for multi-error CLI output and `Report.exit_code` for process status.
- **glotte** supplies the localized `message`, `help` and `notes`; derivations never need to know
  about translation.
- **bsx** maps its source spans to `thrombin.Site`/`Frame.site`; `Report.site` feeds the `at:` line
  and GitHub `file=/line=` annotations automatically.
- Both paths interoperate: `Report.snapshot(r)` exports a report, and
  `Report.from_snapshot(s)` rehydrates a snapshot for rendering.

## Status and support

> [!NOTE]
> Pre-1.0 (v0.1). Tested on Blood 0.0.25 with `blood check` clean, `blood lint` at zero findings and 185 passing tests. The `thrombin` package declares `caps: []` and has no dependencies.

Known limits, all upstream-blocked and documented in [ROADMAP.md](ROADMAP.md):

- `.ctx` cannot capture caller file:line yet: Blood 0.0.25 reports `@caller`/`std.Site` as `not_built_yet`. Use `.ctx_at(Site.at(file, line, col), ...)`.
- Blood has no `dyn`/`Any`, so `Report` captures metadata and a JSON payload at creation rather than lazily.
- Backtraces are explicit `Report.bt` frames, not symbolicated stacks.

Questions and bug reports: [open an issue](https://github.com/elcoosp/thrombin/issues).

## Learn more

- [ARCHITECTURE.md](ARCHITECTURE.md) — layers, frozen API, derive semantics, ADRs.
- [ROADMAP.md](ROADMAP.md) — milestones, gates and known gaps.
- [docs/hardening.md](docs/hardening.md) — security threat model, mitigations and benchmark measurements.
- [examples/](examples) — runnable config-error and multi-error examples.
- [AGENTS.md](AGENTS.md) — contributor and agent protocol.
