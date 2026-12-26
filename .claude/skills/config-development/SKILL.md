---
name: config-development
description: Develop or integrate zig-config — zero-dependency layered configuration loader (defaults, files, home dir, typed env overlays, overrides) with smart deep-merge and sourced error diagnostics. Use when editing src/config_loader.zig, src/layers.zig, src/merge.zig, src/services/, or maintaining dual Zig 0.16 / 0.17 compatibility.
---

# zig-config development

`zig-config` (exported module `zig_config`) is a zero-dependency configuration
loader inspired by `bunfig`, consumed by `zig-css` and other Zig apps.

> Note: Ignore generic frontend/stx/pickier boilerplate in legacy root config —
> this repository is a pure-Zig library supporting both Zig `0.16.0` and `0.17.x`.

## 1. Architecture map

- Entry & public exports: [`src/zig-config.zig`](../../../src/zig-config.zig)
- Layered loading & schema traversal: [`src/config_loader.zig`](../../../src/config_loader.zig), [`src/layers.zig`](../../../src/layers.zig), [`src/types.zig`](../../../src/types.zig), [`src/errors.zig`](../../../src/errors.zig)
- Smart deep merge & file loaders: [`src/merge.zig`](../../../src/merge.zig), [`src/services/`](../../../src/services/), [`src/utils.zig`](../../../src/utils.zig)

## 2. Invariants (from recent commits)

- **Dual Zig 0.16 & 0.17 compatibility:** Keep `build.zig` (e.g. `addFmt`
  `LazyPath` differences) and enum-tag validation working on every supported Zig
  version in `.github/workflows/ci.yml` before publishing releases.
- **Sourced error diagnostics:** Layered decoding (defaults -> file ->
  environment -> overrides) must report which layer/source caused a parse or
  validation error (`src/layers.zig`, `src/errors.zig`).
- **Safe smart-merge fallback:** When array items lack the configured merge key,
  fall back cleanly to concatenation (`src/merge.zig`).
- **Shared typed schema traversal:** Avoid duplicating comptime reflection across
  JSON decode and environment-overlay walkers.

## 3. Commands

```bash
zig build test --summary all
zig build fmt
```

## 4. Commit conventions

- Push small conventional commits directly to `origin/main` as the human author,
  with no `Co-Authored-By` trailers.
