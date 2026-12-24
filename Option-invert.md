# Scan Option: `invert`

The `invert` option toggles which paths are returned in `ctx.paths` based on their ignore status.

## Type Signature & Default

```ts
invert?: boolean | 2
```

- **Default**: `false`

## What It Does

- **`false`** (default): Returns only **included** files/directories (files that are **not ignored**).
- **`true`**: Inverts the result to return **only ignored** files/directories.
- **`2`**: Returns **all** scanned files/directories annotated with their exact `RuleMatch` status (`ignored: true` or `ignored: false`).

## Why Use / Why Not Use

### Why Use

- **`invert: false`**: Standard use case for building packages (NPM tarball, VSCE VSIX, Bun pack) or listing tracked files (Git ls-files).
- **`invert: true`**: Useful for cleanup tasks (e.g. `git clean` equivalent, deleting build artifacts, cache purging, auditing unwanted ignored files).
- **`invert: 2`**: Ideal for IDE extensions (like VS Code file tree decorators), diagnostic visualizers, or UI tools that need to display both included and ignored files with distinct highlighting.

### Why Not Use

- Do not set `invert: true` if you are preparing a list of files to publish or archive.

## Code Examples

### Example 1: Default Included Files (`invert: false`)

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"

const ctx = await vign.scan({
	target: makeGit(),
	invert: false,
})

console.log(ctx.paths.has("src/index.ts")) // true
console.log(ctx.paths.has("node_modules/")) // false
```

### Example 2: Finding Ignored Files Only (`invert: true`)

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"

const ctx = await vign.scan({
	target: makeGit(),
	invert: true,
})

// Returns ignored build artifacts and node_modules
for (const [path, match] of ctx.paths.entries()) {
	console.log(`Ignored file: ${path} (by ${match.source?.path || "internal rule"})`)
}
```

### Example 3: Full Annotated Status Map (`invert: 2`)

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"

const ctx = await vign.scan({
	target: makeGit(),
	invert: 2,
})

for (const [path, match] of ctx.paths.entries()) {
	if (match.ignored) {
		console.log(`[IGNORED] ${path} -> Rule: ${match.pattern}`)
	} else {
		console.log(`[INCLUDED] ${path}`)
	}
}
```

## Related Wiki Pages

- [Target Git](Target-Git)
- [How to Use Stream](How-to-use-stream)
- [Home](Home)
