# How to Contribute

Thank you for your interest in contributing to `view-ignored`!

## Codebase Architecture Overview

The repository is organized under `src/`:

- **`src/scan.ts` / `src/scanParallel.ts`**: High-performance parallel directory traversal engine, handling file walking, `within` option, `AbortSignal`, and depth limits.
- **`src/stream.ts` / `src/patterns/matcherStream.ts`**: Event-driven streaming scan pipeline (`scanStream`).
- **`src/patterns/`**: Low-level wildmatch matching engine, pattern compiler (`ruleCompile`, `ruleTest`), core extractors (`extractGitignore`, `extractNpmignore`), resource loaders, and context patchers (`matcherContextPatch.ts`). Manifest extractors live in their target packages.
- **`src/target.ts`**: Core `Target` interface.
- **`src/browser.ts`**: Entry points for browser and custom filesystem compatibility.
- **Target packages**: Built-in target implementations live in the [`view-ignored/targets`](https://github.com/view-ignored/targets) monorepo under `packages/target-*`.

## Development Setup

Requirements:

- [Bun](https://bun.sh) (v1.4.2 or later)
- Node.js (>= 22)

```bash
# Clone the repository
git clone https://github.com/view-ignored/view-ignored.git
cd view-ignored

# Install dependencies
bun install
```

## Running Tests and Validation Commands

Before submitting code, ensure all test suites pass:

```bash
# Run core tests
bun test

# Run pattern-specific tests
bun run test:patterns

# Run full pre-release validation
bun run prerelease
```

Target packages have their own tests in the [`view-ignored/targets`](https://github.com/view-ignored/targets) repository. These include NPM packlist and Git wildmatch compatibility tests.

```bash
cd targets
bun test
bun run coverage
bun run prerelease
```

## Running Benchmarks

Benchmarks live in the [`view-ignored/targets`](https://github.com/view-ignored/targets) repository:

```bash
cd targets
bun run bench
bun run benchreadme
```

> [!NOTE]
> Do not put benchmark statistics into PR descriptions or titles.

## Repository Learnings

1. **Target Design**: Target implementations must **never** rely on `process.env` environment variables or modify global state. Use options/modes (e.g. `mode: "publish" | "bundle" | "list"`).
2. **Zero-Allocation Rule Iteration**: Do not mutate target objects with temporary fields (such as `_flatRules`) or allocate arrays for rule iteration inside hot matching loops. Iterate directly over target `internalRules`.
3. **No Concurrency Limiters**: Do not implement custom concurrency limiters.
4. **Path Normalization**: Use `trimLeadingDotSlash` from `src/unixify.ts` to normalize and strip leading `./` and `/` path segments across targets and pattern matchers rather than manual `.slice(2)` or `.startsWith("./")` checks.
5. **Pre-Compile Hot Closures**: Pre-compile test function closures outside hot execution paths (such as `patternListCompile`) into separate functions for different modes (e.g., case-sensitive vs. case-insensitive) to eliminate runtime branching inside hot `.test()` calls.
6. **No Artificial Coverage Files**: Do not create artificial test files specifically for coverage metrics (e.g., `testCoverage*.test.ts`). Integrate edge cases and error handling tests naturally into existing component and target test files.
7. **Linter Suppressions**: Use `// oxlint-disable-next-line typescript/no-explicit-any` for necessary `any` casts in callback signatures where specific types are difficult to satisfy.
8. **JSDoc Comments**: Always preserve JSDoc comments during refactoring or optimizations.
9. **Formatting Preference**: Avoid usage of blocks (curly braces) after `if` statements if the block contains only a single instruction (`if (cond) return val`).
10. **Pull Request Conventions**: Use conventional commits syntax with lowercase titles (e.g. `feat: add target`, `fix: handle escaped exclamation mark`).

## Related Wiki Pages

- [How to Create a Target Plugin Package](How-to-create-plugin-public-npm-package)
- [Home](Home)
