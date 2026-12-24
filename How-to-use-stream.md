# How to Use `scanStream`

`view-ignored` provides high-performance streaming via `scanStream` to process massive directory trees with minimal memory overhead.

## API Overview

```ts
import * as vign from "view-ignored"
// or import * as vign from "view-ignored/stream"
// or import * as vign from "view-ignored/browser/stream"
import { makeGit } from "@view-ignored/target-git"

const stream = vign.scanStream(options)
```

### Event Listeners

- **`"dirent"`**: Emitted whenever a directory entry (file or folder) is evaluated. The `event.detail` object contains:
  - `path`: Path relative to `cwd`.
  - `match`: `RuleMatch` object explaining status and rule origin.
  - `isDir`: Boolean indicating if entry is a directory.
- **`"end"`**: Emitted when traversal completes. `event.detail` contains the full `MatcherContext`.

> [!IMPORTANT]
> You **must** call `await stream.start()` after registering your event listeners to begin directory traversal.

## Code Example: Standard Node.js / Bun Stream

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"

const stream = vign.scanStream({
	target: makeGit(),
})

let count = 0

// Listen for individual directory entries
stream.addEventListener("dirent", (event) => {
	const { path, match, isDir } = event.detail
	if (!match.ignored) {
		count++
		console.log(`[${isDir ? "DIR" : "FILE"}] ${path}`)
	}
})

// Listen for completion
stream.addEventListener(
	"end",
	({ detail: ctx }) => {
		console.log(`Scan finished. Found ${count} included entries.`)
		console.log(`Total matched files: ${ctx.total.get(".")?.totalMatchedFiles}`)
	},
	{ once: true },
)

// Start the stream processing
await stream.start()
```

## Streaming with `AbortSignal` Cancellation

```ts
import * as vign from "view-ignored/stream"
import { makeNPM } from "@view-ignored/target-npm"

const controller = new AbortController()
const stream = vign.scanStream({
	target: makeNPM("publish"),
	signal: controller.signal,
})

stream.addEventListener("dirent", ({ detail }) => {
	if (detail.path === "stop-condition.txt") {
		console.log("Found stop condition file, aborting scan stream!")
		controller.abort()
	}
})

await stream.start()
```

## Browser Streaming with Custom FS

```ts
import * as vign from "view-ignored/browser/stream"
import { makeGit } from "@view-ignored/target-git"

const stream = vign.scanStream({
	target: makeGit(),
	cwd: "/",
	fs: myCustomBrowserFsAdapter,
})

stream.addEventListener("dirent", (e) => {
	console.log("Browser entry:", e.detail.path)
})

await stream.start()
```

## Related Wiki Pages

- [Option signal](Option-signal)
- [Option fs](Option-fs)
- [Home](Home)
