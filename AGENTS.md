# thrombin — agent protocol

Thrombin is Blood's error-handling library (typed derive + erased `Report` + renderers + integrations).
Read [ARCHITECTURE.md](ARCHITECTURE.md) first — §4 is the frozen API — then your lane in
[ROADMAP.md](ROADMAP.md).

## Toolchain

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version           # 0.0.30, pinned in workspace.blood
blood load .              # once per worktree
blood check               # whole workspace
blood lint                # zero findings
blood test                # all tests
blood test -k 'gate G1'   # targeted
blood map std.meta        # discover meta API
blood show <sym> --docs   # signatures and docs
```

`blood test` exits 2 on zero matches — that is not a pass.

## Language rules (Blood 0.0.30)

- Blood only: no `.sh`, `.py`, `.rs`, no config formats other than `package.blood` / `workspace.blood`.
- `pub` / `priv` on every item and field. No bare visibility.
- No imports: write full paths (`thrombin.Report.ctx`, `std.text.show`); bare prelude names only.
- No `let mut` (`let` is mutable), no `;`, `//` and `///` comments only.
- Params are read borrows unless `mut` / `move`; pass `mut x` / `move x` at the call site.
- `for x in v` borrows elements; `.clone()` anything kept.
- `@derive(Copy)` types cannot contain `str` or `Vec`.
- Methods are free functions (`pub fn Report.ctx(...)`); impls are only for traits.
- No `unsafe`, no FFI, no panics, no swallowed failures. Library code never indexes user data
  unchecked.
- Tests in `*_tests.blood`; titles are sentences; one `assert` per fact.

## Deriver (lane A)

- `@deriver(thrombin.derive_error, attrs: thrombin.ErrorAttrs, outputs: [...], uses: [...])` sits on
  `pub trait Error {}` in `thrombin/core.blood`.
- The deriver is `pub fn derive_error(s: std.meta.Schema) -> std.meta.DerivePlan` in
  `thrombin/derive.blood`.
- Reference implementations to study: `clot/pkg/clot/derive/entity.blood` and
  `trabecule/.blood/pkgs/*/statechart.blood` on this machine.
- Use `Std meta` helpers (`attr_str`, `attr_int`, `attr_bool`, `Item.Impl`, `Item.Fn`, `builder`,
  `push_expr`, `items`), never raw AST guessing. A refusal is
  `std.meta.DerivePlan.Refuse { field, reason }`.

## Ownership and conflicts

- Edit only the files your lane owns (ROADMAP § Lane table).
- Frozen signatures in ARCHITECTURE §4 cannot change without an ADR in `docs/decisions/`.
- Do not add dependencies. `thrombin/package.blood` stays `caps: []`.

## Definition of done

- Your gate tests pass (`blood test -k 'gate G<n>'`).
- `blood check` and `blood lint` clean in your worktree.
- Commit on `lane/<letter>` and report: files touched, commands + results, gate facts, gaps.

## Proof-first

Every public invariant has a declared tier (T0–T4) and a target; gates must fail on zero work. Fuzz targets are counterexample search, not proof; rung reductions are ratcheted in `docs/STATUS.md` and `docs/CLAIMS.md`.
