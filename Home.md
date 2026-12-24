# Welcome to the `view-ignored` Wiki

Welcome to the official documentation wiki for **`view-ignored`**!

`view-ignored` is target-agnostic. It retrieves a list of files ignored or included by **Git**, **NPM**, **Yarn**, **JSR**, **Deno**, **Bun**, **VS Code Extension CLI (`vsce`)**, and custom targets.

Built-in targets are published as separate `@view-ignored/target-*` packages in the [`view-ignored/targets`](https://github.com/view-ignored/targets) repository.

You can find the core package on [npmx.dev](https://npmx.dev/package/view-ignored) and [npmjs.com](https://npmjs.com/package/view-ignored).

## Why this library exists

This library was created to solve several long-standing issues in the JavaScript ecosystem:

- **Inconsistent Ignore Behavior:** Tools like VS Code, CLI bundlers, and custom scripts often differ in how they evaluate `.gitignore` and `.npmignore` patterns.
- **Heavy Dependencies:** Alternative analysis libraries (such as `npm-packlist` or `ignore-walk`) carry deep, complex, and heavy dependency trees.
- **Lack of Wildmatch Support:** Standard JS glob engines do not strictly adhere to Git's native wildmatch algorithm.
- **No Explainability:** There was no lightweight, high-performance way to query _why_ a particular file was included or excluded with a traceable rule-origin path.

## v1 Roadmap

- [x] **Perfect API.** Designed and finalized a clean, type-safe API for scanning and stream consumption.
- [x] **Works for common use cases.** Production-ready for general project directory walking and status reports.
- [x] **Follow `.gitignore` spec.** Ensure strict alignment with Git's wildmatch algorithm (character classes, brackets, and negative matches), as `ignore` does.
- [x] **Handle Git config.** Parse and support Git system/global settings (such as local `.git/config` reference rules and `core.excludesfile` parsing).
- [x] **Include node_modules bundled dependencies correctly.** Walk subdependency folders under `bundledDependencies` for accurate package manager packing emulation.
- [ ] **Ensure compatibility and references.** Perfect self-tests and comparisons against real CLI packaging output.
- [x] **Target Plugins.** Decoupled built-in targets into published `@view-ignored/target-*` packages.

## Documentation Index

### Supported Targets

- [Git Target](Target-Git) — [`@view-ignored/target-git`](https://npmx.dev/package/@view-ignored/target-git) — Emulates native Git `dir.c` / `wildmatch.c` algorithm, `.gitignore`, `.git/info/exclude`, and system/global configs.
- [NPM Target](Target-NPM) — [`@view-ignored/target-npm`](https://npmx.dev/package/@view-ignored/target-npm) — Emulates `npm pack` and `npm-packlist` (modes: `"publish"`, `"bundle"`, `"list"`).
- [Bun Target](Target-Bun) — [`@view-ignored/target-bun`](https://npmx.dev/package/@view-ignored/target-bun) — Emulates `bun pm pack` Rust engine logic and manifest exclusions.
- [Yarn Target](Target-Yarn) — [`@view-ignored/target-yarn`](https://npmx.dev/package/@view-ignored/target-yarn) — Emulates modern Yarn (Berry v2+) `@yarnpkg/plugin-pack` logic.
- [Yarn Classic Target](Target-Yarn-Classic) — [`@view-ignored/target-yarn-classic`](https://npmx.dev/package/@view-ignored/target-yarn-classic) — Emulates legacy Yarn v1 (`yarn pack`) case-insensitive matching.
- [VSCE Target](Target-VSCE) — [`@view-ignored/target-vsce`](https://npmx.dev/package/@view-ignored/target-vsce) — Emulates VS Code Extension CLI (`vsce package`) and `.vscodeignore` fallback rules.
- [JSR Target](Target-JSR) — [`@view-ignored/target-jsr`](https://npmx.dev/package/@view-ignored/target-jsr) — Emulates `jsr publish` manifest parsing (`jsr.json` / `jsr.jsonc`).
- [Deno Target](Target-Deno) — [`@view-ignored/target-deno`](https://npmx.dev/package/@view-ignored/target-deno) — Emulates `deno publish` sequential manifest searching (`deno.json`, `jsr.json`).
- [Custom Targets](Target-Custom) — Learn how to create custom targets by implementing the `Target` interface.

Install the core package and the target package you need, for example:

```bash
bun add view-ignored @view-ignored/target-git
```

### Scan Options & API Reference

- [`target`](Option-target) — Specify target matcher configuration (Git, NPM, Bun, etc.).
- [`cwd`](Option-cwd) — Set current working directory root for scan.
- [`within`](Option-within) — Scope scan traversal to specific subdirectories or individual files.
- [`invert`](Option-invert) — Toggle returning included files (`false`), ignored files (`true`), or full annotated status (`2`).
- [`depth`](Option-depth) — Limit maximum directory traversal depth.
- [`signal`](Option-signal) — Pass `AbortSignal` for instant mid-flight scan cancellation.
- [`skipDepth`](Option-skipDepth) — Fast shallow scan optimization when combined with `depth`.
- [`dirs`](Option-dirs) — Include or exclude directory paths in returned result set.
- [`fs`](Option-fs) — Pass custom filesystem adapter for browser or memory filesystem (`memfs`) compatibility.

### Guides & Tutorials

- [How to Pack an NPM Tarball](How-to-pack-npm-tar) — Step-by-step guide to packing `.tgz` archives with `makeNPM("publish")` and `modern-tar`.
- [How to Use `scanStream`](How-to-use-stream) — Processing massive directory trees with minimal memory overhead using event streams.
- [How to Use Incremental Updates](How-to-use-incremental) — Building and updating context incrementally path-by-path (`matcherContextAddPath` / `matcherContextRemovePath`) without scanning the whole file tree.
- [How to Watch Files for Changes](How-to-watch-files) — Live file watcher integration (chokidar / fs.watch) combining initial scan with incremental event handling.
- [How to Create a Target Plugin Package](How-to-create-plugin-public-npm-package) — Building and publishing custom target plugin NPM/JSR packages using `@view-ignored/create`.
- [How to Contribute](How-to-contribute) — Architecture overview, setup, test commands, linting, formatting, and PR guidelines.

## Tool Source Code References

Below are links to original tool source implementations and references that `view-ignored` emulates:

- **Git**:
  - [`git/dir.c`](https://github.com/git/git/blob/master/dir.c) (Directory walking and setup_standard_excludes)
  - [`git/wildmatch.c`](https://github.com/git/git/blob/master/wildmatch.c) (Wildmatch pattern matching algorithm)
- **NPM**:
  - [`npm-packlist`](https://github.com/npm/npm-packlist) (Official NPM pack file listing module)
- **Bun**:
  - [`oven-sh/bun`](https://github.com/oven-sh/bun) (Bun package manager packer in Rust)
- **Yarn**:
  - [`@yarnpkg/plugin-pack`](https://github.com/yarnpkg/berry/tree/master/packages/plugin-pack) (Yarn Berry package plugin)
  - [`yarnpkg/yarn`](https://github.com/yarnpkg/yarn) (Yarn v1 Classic CLI)
- **VS Code Extension CLI**:
  - [`@vscode/vsce`](https://github.com/microsoft/vscode-vsce) (VS Code Extension publishing CLI)
- **JSR & Deno**:
  - [`denoland/deno`](https://github.com/denoland/deno) (Deno CLI publishing engine)

## Related Projects & Ecosystem Links

- **Target Packages**: [view-ignored/targets](https://github.com/view-ignored/targets) — Monorepo for the built-in `@view-ignored/target-*` packages and benchmarks.
- **Target Generator**: [`@view-ignored/create`](https://npmx.dev/package/@view-ignored/create) — CLI generator for new target plugin packages.
- **VS Code Extension**: [view-ignored/vscode](https://github.com/view-ignored/vscode) — VS Code extension powered by `view-ignored` for visual file ignore inspection.
- **Path Utilities**: [jsr.io/@m234/path](https://jsr.io/@m234/path) — Utility to sort, convert, and format paths.
- **`ignore-walk`**: [npmx.dev/package/ignore-walk](https://npmx.dev/package/ignore-walk) — Node module for directory walking with ignore files.
- **`npm-packlist`**: [npmx.dev/package/npm-packlist](https://npmx.dev/package/npm-packlist) — Listing files to be included in an npm package.
- **`ignore`**: [npmx.dev/package/ignore](https://npmx.dev/package/ignore) — Gitignore parser implementation.
