# Scan Option: `within`

The `within` option limits directory traversal to specific subdirectories or files while maintaining `cwd` relative output paths and root-level ignore file parsing.

## Type Signature & Default

```ts
within?: string | string[]
```

- **Default**: `"."`

## What It Does

`within` scopes the scan to sub-paths inside `cwd`. Instead of walking the entire directory tree under `cwd`, `view-ignored` starts traversal directly from the sub-paths listed in `within`.

Importantly:

- Output paths remain relative to `cwd`.
- Parent ignore files (such as `.gitignore` or `package.json` at `cwd` root) are still fully resolved and applied to entries within the sub-paths.
- Supports both subdirectories (e.g., `"src/components"`) and direct individual file paths (e.g., `"src/index.ts"`).

## Why Use / Why Not Use

### Why Use

- **Performance**: Drastically reduces scan time when you only care about changes in specific subdirectories (e.g. `src/` or `docs/`) in a huge repository.
- **Partial Scans**: Target analysis on specific modified files or folders while keeping rule evaluation context intact.
- **File Entry Validation**: Pass individual file paths to quickly check whether a single file is ignored according to target rules.

### Why Not Use

- When you need a complete scan of the entire project repository.

## Code Examples

### Example 1: Scoping Scan to Single Subdirectory

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"

const ctx = await vign.scan({
	target: makeGit(),
	within: "src",
})

// Output paths are still relative to cwd
console.log(ctx.paths.has("src/index.ts")) // true
console.log(ctx.paths.has("test/index.test.ts")) // false (not scanned)
```

### Example 2: Scoping Scan to Multiple Subdirectories

```ts
import * as vign from "view-ignored"
import { makeNPM } from "@view-ignored/target-npm"

const ctx = await vign.scan({
	target: makeNPM("publish"),
	within: ["src", "lib", "public"],
})
```

### Example 3: Checking Individual Specific Files

When an item in `within` points to a single file, `view-ignored` checks it via `fs.stat`, resolves parent directory ignore rules, and evaluates the file entry.

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"

const ctx = await vign.scan({
	target: makeGit(),
	within: "src/utils/helpers.ts",
})

console.log(ctx.paths.has("src/utils/helpers.ts")) // true or false depending on ignore rules
```

### Example 4: Array of Files and Folders Mixed

```ts
const ctx = await vign.scan({
	target: makeGit(),
	within: ["src/components", "package.json", "README.md"],
})
```

## Related Wiki Pages

- [Option cwd](Option-cwd)
- [Target Git](Target-Git)
- [Home](Home)
