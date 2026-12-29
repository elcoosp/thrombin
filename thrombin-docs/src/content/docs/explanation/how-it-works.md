---
title: "explanation/how-it-works"
description: "mermaid flowchart TD E[\"@derive(thrombin.Error)enum / struct\"] -- C[\"coreDiagnostic · Severity · RetryHint · Site\"] E -- R[\"Reporterased metadata + context frames\"] R -- S[\"Snapsho"
type: explanation
sidebar:
  order: 3
---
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

The derive is compile-time Blood (`std.meta`): it emits plain `Show` and `Diagnostic` code, so constructing or propagating a typed error allocates nothing beyond its own fields. `Report` is the erasure boundary: it captures metadata, the rendered message, causes and a JSON payload for typed downcast, then carries a chain of context frames. Renderers read the report directly without cloning it, escape untrusted text, and write one output buffer. The full API contract, invariants and ADRs live in [ARCHITECTURE.md](/explanation/architecture//); the threat model and benchmark log live in [docs/hardening.md](/guides/hardening//).
