---
title: "Install in one pass"
description: "Requires Blood 0.0.26 (blood --version)."
type: tutorial
sidebar:
  order: 1
---
Requires Blood 0.0.26 (`blood --version`). The repository is a Blood workspace; the `thrombin` library has no dependencies.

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
