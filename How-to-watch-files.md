# How to Watch Files for Changes

When building persistent file-watching services, development servers, hot-module replacement engines, or IDE extensions, you need to combine an initial directory scan with live file system event listeners.

This guide demonstrates how to pair `view-ignored` with file watcher libraries (such as [`chokidar`](https://github.com/paulmillr/chokidar) or Node's native `fs.watch`) using `matcherContextAddPath` and `matcherContextRemovePath`.

## Complete File Watcher Example (`chokidar`)

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"
import { matcherContextAddPath, matcherContextRemovePath } from "view-ignored/patterns"
import chokidar from "chokidar"

const options = {
	target: makeGit(),
	cwd: process.cwd(),
}

// 1. Initial baseline scan performed once at watcher startup
const ctx = await vign.scan(options)

console.log(`Initial scan complete. ${ctx.paths.size} entries tracked.`)

// 2. Initialize chokidar watcher (ignoring initial scan since vign.scan already indexed the directory)
const watcher = chokidar.watch(".", {
	ignoreInitial: true,
	persistent: true,
})

// 3. File addition event: direct incremental path addition
watcher.on("add", async (path) => {
	console.log(`[File Created] ${path}`)
	await matcherContextAddPath(ctx, options as any, path)
})

// 4. File deletion event: direct path removal
watcher.on("unlink", async (path) => {
	console.log(`[File Deleted] ${path}`)
	await matcherContextRemovePath(ctx, options as any, path)
})

// 5. File change event: remove and re-add to re-evaluate rules
watcher.on("change", async (path) => {
	console.log(`[File Modified] ${path}`)
	await matcherContextRemovePath(ctx, options as any, path)
	await matcherContextAddPath(ctx, options as any, path)
})

// 6. Directory addition event: directory paths MUST end with a trailing slash
watcher.on("addDir", async (path) => {
	const dirPath = path.endsWith("/") ? path : `${path}/`
	console.log(`[Dir Created] ${dirPath}`)
	await matcherContextAddPath(ctx, options as any, dirPath)
})

// 7. Directory deletion event
watcher.on("unlinkDir", async (path) => {
	const dirPath = path.endsWith("/") ? path : `${path}/`
	console.log(`[Dir Deleted] ${dirPath}`)
	await matcherContextRemovePath(ctx, options as any, dirPath)
})
```

## Important Considerations for File Watching

### 1. Directory Slashes

Directory paths passed to `matcherContextAddPath` / `matcherContextRemovePath` **must end with a trailing slash** (e.g. `"src/components/"`). Ensure your watcher appends a slash when handling directory events (`addDir` / `unlinkDir`).

### 2. File Modification Best Practice

When a file's content changes (`change` event), call `matcherContextRemovePath` first, followed by `matcherContextAddPath`. This ensures idempotency and keeps total file counters in `ctx.total` synchronized.

### 3. File Renames

To handle a file or folder rename event:

```ts
await matcherContextRemovePath(ctx, options, "old-filename.ts")
await matcherContextAddPath(ctx, options, "new-filename.ts")
```

### 4. Automatic Ignore-Source Updates

When an ignore configuration file (such as `.gitignore`, `.npmignore`, or `package.json`) is modified or created, `matcherContextAddPath` automatically rescans its directory to refresh compiled rules and update status maps for all affected files in that folder tree.

## Related Wiki Pages

- [How to Use Incremental Updates](How-to-use-incremental)
- [How to Use Stream](How-to-use-stream)
- [Target Git](Target-Git)
- [Home](Home)
