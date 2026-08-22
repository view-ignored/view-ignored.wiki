# Scan Option: `depth`

The `depth` option controls how deep into subdirectories `view-ignored` will recurse.

## Type Signature & Default

```ts
depth?: number
```

- **Default**: `Infinity`

## What It Does

Limits directory traversal to a maximum depth relative to `cwd`:

- `depth: 0`: Scans only top-level direct children of `cwd`.
- `depth: 1`: Scans top-level direct children and their immediate child files/directories.
- `depth: N`: Recurses up to N directory levels deep.

## Why Use / Why Not Use

### Why Use

- **Performance**: High-speed shallow scanning when top-level workspace files or direct subfolders are all that's required.
- **UI File Browsing**: Progressive directory listing in tree-view controls (load 1 level at a time).

### Why Not Use

- When a complete project tree scan or complete package packaging list is needed.

## Code Examples

### Example 1: Top-Level Scans (`depth: 0`)

```ts
import * as vign from "view-ignored"
import { makeGit } from "view-ignored/targets"

const ctx = await vign.scan({
	target: makeGit(),
	depth: 0,
})

// Only root files/dirs are listed
for (const path of ctx.paths.keys()) {
	console.log(path) // e.g., "package.json", "src/", "README.md"
}
```

### Example 2: Shallow 2-Level Search (`depth: 2`)

```ts
import * as vign from "view-ignored"
import { makeGit } from "view-ignored/targets"

const ctx = await vign.scan({
	target: makeGit(),
	depth: 2,
})
```

### Example 3: Combining with `skipDepth` for Speed

To maximize speed during shallow scans when precise file counts inside deeper subdirectories are unnecessary, combine `depth` with `skipDepth`:

```ts
const ctx = await vign.scan({
	target: makeGit(),
	depth: 1,
	skipDepth: true,
})
```

## Related Wiki Pages

- [Option skipDepth](Option-skipDepth)
- [Option skipInternal](Option-skipInternal)
- [Home](Home)
