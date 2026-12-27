# thrombin

**Structured, typed, explainable errors for Blood** — the `thiserror + anyhow + eyre` of the Blood
language.

```blood
@derive(thrombin.Error, std.Json)
@thrombin.Error(url: "https://example.dev/errors/")
pub enum ConfigError {
    @thrombin.Error(error: "config file {path} not found", code: "CFG-001", help: "run `app init` first")
    Missing { path: str },

    @thrombin.Error(error: "invalid value for {key}: {reason}", code: "CFG-002", http: 400)
    Invalid {
        key: str,
        @thrombin.Error(source: true)
        reason: ParseError,
    },

    // No message attribute: the deriver's fallback applies.
    Unknown { detail: str },
}
```

- **Typed errors** (`@derive(thrombin.Error)`): `Show`, codes, help, URL, severity, retry hint, HTTP
  status, causal chain, fallback messages, zero-cost construction.
- **Erased `Report`**: `fails { thrombin.Report }` with `.ctx(...)`, attachments, notes, site capture and
  typed downcast (`.is::<T>()`, `.take::<T>()`).
- **Renderers**: `Graphical`, `Compact`, `Json`, `Github`, plus exit codes from severity.
- **Integrations**: `std.log`, OTel, HTTP, JSON-RPC/MCP, GitHub Actions, opt-in sites/backtrace frames.
- **Interop**: a neutral `Snapshot` model any renderer (e.g. `biopsy`) can consume.

Design: [ARCHITECTURE.md](ARCHITECTURE.md) · Plan: [ROADMAP.md](ROADMAP.md) · Agent rules:
[AGENTS.md](AGENTS.md).

## Build

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check && blood lint && blood test
```

## Benchmarks

Measured on Apple M4 (Mac mini, `Mac16,10`, macOS 26.6.2, arm64), Blood 0.0.25, release build:

```sh
blood test bench --release --show-output
```

| Workload | Iters | ns/op |
|---|---:|---:|
| loop + `black_box` barrier (baseline) | 100,000 | 0.2 |
| happy path: `fails { BenchError }` returns Ok, `?` propagation | 100,000 | 1.2 |
| error construct: derived `BenchError` value, no formatting | 100,000 | 0.2 |
| `Show`: `std.text.show(err)` | 100,000 | 23.5 |
| `Report.from(err)` (metadata + JSON payload) | 100,000 | 62.2 |
| `Report.ctx` frame push (growing chain) | 50,000 | 23.4 |
| `Report.render` Graphical | 10,000 | 276.1 |
| `Report.render` Compact | 10,000 | 228.9 |
| `Report.render` Json | 10,000 | 435.7 |
| `Snapshot.json` | 10,000 | 342.1 |

- The happy-path and error-construct rows sit at the 0.2 ns/op measurement floor. The happy-path
  functions are marked `@inline(never)` to keep a real call boundary, and every cheap iteration is
  consumed with `std.u64.black_box()` so the loop is not optimized away.
- Measured cost of erasure: `Report.from(err)` is ~62 ns/op versus 1.2 ns/op for typed `?`
  propagation (`ARCHITECTURE.md` §6). The typed path stays allocation-free until display; the
  erasure boundary materializes metadata and the JSON payload once.
- Timings vary by roughly ±10% run to run. The bench tests assert correctness and nonzero output,
  never timing thresholds.

## Known gaps (v0.1)

- No generated `from_<field>()` constructors: Blood 0.0.25 deriver outputs are statically named, so
  `@thrombin.Error(from: true)` behaves like `source: true`. Construct the variant directly.
- `Report` materialises metadata and the JSON payload at the erasure boundary (Blood has no `dyn`).
- Call sites record an explicit site with `Report.ctx_at(Site.at(file, line, col), msg)`; `.ctx`
  leaves it unknown until Blood exposes a caller-location API.
- Backtraces are explicit frames (`Report.bt` / `Capture` markers), not symbolicated stacks.
