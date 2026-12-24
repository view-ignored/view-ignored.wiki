# Scan Option: `dirs`

The `dirs` option toggles whether directory entries are included in the returned `ctx.paths` map.

## Type Signature & Default

```ts
dirs?: boolean
```

- **Default**: `true`

## What It Does

- **`true`** (default): Includes directory paths ending with a trailing slash (e.g. `"src/"`, `"lib/"`) in `ctx.paths`.
- **`false`**: Filters out directory entries, returning only file paths in `ctx.paths`.

## Why Use / Why Not Use

### Why Use

- **`dirs: false`**: Ideal when generating tar archives (e.g. NPM tarball creation), direct file lists, or feeding file paths to bundlers where directory entries are redundant or invalid.
- **`dirs: true`**: Useful when building directory trees, tree-view UI controls, or tracking empty directory entries.

### Why Not Use

- Keep `dirs: true` if your application needs to handle empty directories or present a full file system hierarchy.

## Code Examples

### Example 1: File-Only Scan (`dirs: false`)

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"

const ctx = await vign.scan({
	target: makeGit(),
	dirs: false,
})

console.log(ctx.paths.has("src/")) // false
console.log(ctx.paths.has("src/index.ts")) // true
```

### Example 2: Directory Tree Scan (`dirs: true`)

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"

const ctx = await vign.scan({
	target: makeGit(),
	dirs: true,
})

const directoryPaths = Array.from(ctx.paths.keys()).filter((p) => p.endsWith("/"))
console.log("Found directories:", directoryPaths)
```

## Related Wiki Pages

- [How to Pack NPM Tar](How-to-pack-npm-tar)
- [Target Git](Target-Git)
- [Home](Home)
