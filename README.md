# thrombin

**Structured, typed, explainable errors for Blood** — the `thiserror + anyhow + eyre` of the Blood
language.

```blood
@derive(thrombin.Error, std.Json)
@thrombin.Error(code: "CFG-000")
pub enum ConfigError {
    @error("config file {path} not found")
    @code("CFG-001")
    @help("run `app init` first")
    Missing { path: str },

    @error("invalid value for {key}: {reason}")
    @code("CFG-002")
    @http(400)
    Invalid {
        key: str,
        @source
        reason: ParseError,
    },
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

_Pending: filled by lane E after the `bench/` package runs (`blood test bench --release`)._
