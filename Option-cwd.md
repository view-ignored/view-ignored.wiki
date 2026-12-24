# Scan Option: `cwd`

The `cwd` option sets the current working directory from which directory traversal starts and relative output paths are calculated.

## Type Signature & Default

```ts
cwd?: string
```

- **Default**: `unixify(process.cwd())`

## What It Does

`cwd` anchors the root directory of the scan. All returned paths in `ctx.paths` will be relative to this `cwd`. It is automatically normalized to Unix-style forward slashes (`/`).

## Why Use / Why Not Use

### Why Use

- When scanning repositories or packages located outside the current Node.js process working directory.
- In monorepo tools where subpackages need to be scanned individually.
- In browser or memory filesystem environments where `process.cwd()` is undefined or not applicable.

### Why Not Use

- When scanning the exact project directory where the Node.js process is currently executing (the default `process.cwd()` is sufficient).

## Code Examples

### Example 1: Scanning a Subfolder as Root

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"

const ctx = await vign.scan({
	target: makeGit(),
	cwd: "/path/to/my-repo/packages/subpackage",
})

// All returned paths are relative to /path/to/my-repo/packages/subpackage
console.log(ctx.paths.has("src/index.ts"))
```

### Example 2: Monorepo Workspaces Iteration

```ts
import * as vign from "view-ignored"
import { makeNPM } from "@view-ignored/target-npm"

const packages = ["packages/core", "packages/cli", "packages/utils"]

for (const pkg of packages) {
	const ctx = await vign.scan({
		target: makeNPM("publish"),
		cwd: `${process.cwd()}/${pkg}`,
	})
	console.log(`Package ${pkg} has ${ctx.paths.size} included entries.`)
}
```

### Example 3: Automatic Windows Path Normalization

Windows backslashes in `cwd` are automatically converted to Unix forward slashes:

```ts
const ctx = await vign.scan({
	target: makeGit(),
	cwd: "C:\\Users\\dev\\project",
})
// cwd is treated as "C:/Users/dev/project"
```

### Example 4: Browser Memory FS (`memfs`)

```ts
import * as vign from "view-ignored/browser"
import { makeGit } from "@view-ignored/target-git"

const ctx = await vign.scan({
	target: makeGit(),
	cwd: "/virtual-project",
	fs: customMemfsAdapter,
})
```

## Related Wiki Pages

- [Option within](Option-within)
- [Option fs](Option-fs)
- [Home](Home)
