---
title: "Usage"
description: "Typed errors blood @derive(thrombin.Error, std.Json) @thrombin.Error(code: \"CFG-000\", url: \"https://example.dev/errors/\") pub enum ConfigError { @thrombin.Error(error: \"config file"
type: how-to
sidebar:
  order: 4
---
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

More runnable examples: [examples/config](https://github.com/elcoosp/thrombin/tree/main/examples/config) and [examples/report](https://github.com/elcoosp/thrombin/tree/main/examples/report).
