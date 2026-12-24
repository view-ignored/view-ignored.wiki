# Scan Option: `fs`

The `fs` option allows providing a custom filesystem adapter interface.

## Type Signature & Default

```ts
fs?: FsAdapter
```

Where `FsAdapter` is defined as:

```ts
export interface FsAdapter {
	readdir: typeof fs.readdir
	readFile: typeof fs.readFile
	stat: typeof fs.stat
}
```

- **Default**: `node:fs` module in Node.js/Bun environments.

## What It Does

`fs` decouples `view-ignored` from Node's built-in `node:fs` module. By providing a custom `fs` implementation, you can run `view-ignored` in browsers, in-memory filesystems (`memfs`), Electron apps (`original-fs`), or wrapped virtual filesystem layers.

## Why Use / Why Not Use

### Why Use

- **Browser Compatibility**: Required when importing from `view-ignored/browser` or `view-ignored/browser/scan` to avoid Node `node:fs` imports.
- **In-Memory Testing**: Perfect for unit testing against virtual filesystems using `memfs` or `volume`.
- **Custom Caching / Logging**: Intercept filesystem reads or stats for diagnostic profiling.

### Why Not Use

- Standard Node.js or Bun server scripts (the built-in default `node:fs` is automatically used).

## Code Examples

### Example 1: Browser / In-Memory Scan (`memfs`)

```ts
import * as vign from "view-ignored/browser"
import { makeGit } from "@view-ignored/target-git"
import { createFsFromVolume, Volume } from "memfs"

const vol = Volume.fromJSON({
	"/project/.gitignore": "node_modules\n*.log",
	"/project/package.json": '{"name":"demo"}',
	"/project/src/index.ts": 'console.log("hello")',
})

const customFs = createFsFromVolume(vol)

const ctx = await vign.scan({
	target: makeGit(),
	cwd: "/project",
	fs: customFs,
})

console.log(ctx.paths.has("src/index.ts")) // true
console.log(ctx.paths.has("node_modules/")) // false
```

### Example 2: Electron `original-fs` Adapter

```ts
import * as vign from "view-ignored/browser"
import { makeGit } from "@view-ignored/target-git"
import { readdir, readFile, stat } from "original-fs"

const customFs = { readdir, readFile, stat }

const ctx = await vign.scan({
	target: makeGit(),
	cwd: process.cwd(),
	fs: customFs,
})
```

## Related Wiki Pages

- [Option cwd](Option-cwd)
- [Target Git](Target-Git)
- [Home](Home)
