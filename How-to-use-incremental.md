# How to Use Incremental Updates

In many workflows—such as progressive file processing, dynamic pipeline indexing, or partial path evaluations—you want to build or update a `MatcherContext` incrementally without scanning the entire file tree upfront.

`view-ignored` provides `matcherContextAddPath` and `matcherContextRemovePath` to build and patch `MatcherContext` structures path-by-path with minimal overhead.

## API Functions

```ts
import { matcherContextAddPath, matcherContextRemovePath } from "view-ignored/patterns"
import type { MatcherContext } from "view-ignored/patterns"
```

- **`matcherContextAddPath(ctx, options, entry)`**: Evaluates rules for the specified path (or array of paths) and inserts matching entries into `ctx`.
- **`matcherContextRemovePath(ctx, options, entry)`**: Removes the specified path (or array of paths) and its subtree from `ctx`.

## Initializing an Empty Incremental Context

Instead of scanning the whole workspace with `scan()`, you can initialize a clean, empty `MatcherContext` object directly:

```ts
import type { MatcherContext } from "view-ignored/patterns"

const ctx: MatcherContext = {
	paths: new Map(),
	external: new Map(),
	failed: [],
	total: new Map(),
}
```

## Adding Paths Incremental Example

```ts
import * as vign from "view-ignored"
import { makeGit } from "view-ignored/targets"
import { matcherContextAddPath, type MatcherContext } from "view-ignored/patterns"

const options = {
	target: makeGit(),
	cwd: process.cwd(),
	depth: Infinity,
	dirs: true,
	fs: await import("node:fs"),
	invert: false,
	signal: null,
	skipDepth: false,
	skipInternal: false,
	within: ".",
}

// Start with empty context
const ctx: MatcherContext = {
	paths: new Map(),
	external: new Map(),
	failed: [],
	total: new Map(),
}

// Add individual paths as discovered
await matcherContextAddPath(ctx, options, "src/index.ts")
await matcherContextAddPath(ctx, options, "src/utils/helper.ts")

// Batch add multiple paths
await matcherContextAddPath(ctx, options, [
	"README.md",
	"package.json",
	"node_modules/express/index.js", // Will be evaluated against target ignore rules
])

console.log(ctx.paths.has("src/index.ts")) // true
console.log(ctx.paths.has("node_modules/express/index.js")) // false (ignored by target rules)
```

## Removing Paths Incremental Example

```ts
import { matcherContextRemovePath } from "view-ignored/patterns"

// Remove a specific file from context
await matcherContextRemovePath(ctx, options, "src/utils/helper.ts")

// Remove an entire directory subtree from context
await matcherContextRemovePath(ctx, options, "src/")
```

## Key Behavior Rules

### 1. Directory Paths

Directory entries **must end with a trailing slash** (e.g., `"src/"`). Omitting the trailing slash causes the patcher to treat the path as a file.

### 2. Non-Idempotency of `matcherContextAddPath`

File path additions are **not idempotent**. Adding the same file path multiple times without calling `matcherContextRemovePath` first will duplicate total file counters in `ctx.total`.

### 3. Automatic Ignore-Source Handling

If you add or update an ignore source file (such as `.gitignore`, `.npmignore`, or `package.json`), `matcherContextAddPath` automatically rescans the containing directory to recompile matching rules for affected paths.

## Related Wiki Pages

- [How to Watch Files](How-to-watch-files)
- [Target Git](Target-Git)
- [Home](Home)
