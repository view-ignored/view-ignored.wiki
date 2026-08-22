# Scan Option: `signal`

The `signal` option accepts a standard JavaScript `AbortSignal` to trigger mid-flight cancellation during parallel directory scanning.

## Type Signature & Default

```ts
signal?: AbortSignal | null
```

- **Default**: `undefined`

## What It Does

`signal` registers an `abort` event listener across directory traversal functions and file read tasks in `scanParallel`. When `abort()` is triggered on the associated `AbortController`:

- Active directory walking halts immediately.
- Pending filesystem calls and callbacks reject/abort instantly.
- Memory and processing cycles are freed.

## Why Use / Why Not Use

### Why Use

- **User Cancellation**: Web apps or IDE extensions where users switch tabs or cancel operations.
- **Timeouts**: Web server endpoints or CLI tools enforcing operation time limits.
- **Streaming Cancellation**: Stopping long stream reads when consumer stops reading.

### Why Not Use

- Simple, short-lived batch scripts where cancellation logic is unnecessary.

## Code Examples

### Example 1: Cancellation via Timeout

```ts
import * as vign from "view-ignored"
import { makeGit } from "view-ignored/targets"

const controller = new AbortController()
// Abort after 500ms
setTimeout(() => controller.abort(), 500)

try {
	const ctx = await vign.scan({
		target: makeGit(),
		signal: controller.signal,
	})
} catch (err) {
	if (controller.signal.aborted) {
		console.log("Scan was aborted due to timeout!")
	}
}
```

### Example 2: Express HTTP Route Cancellation

```ts
import express from "express"
import * as vign from "view-ignored"
import { makeGit } from "view-ignored/targets"

const app = express()

app.get("/scan", async (req, res) => {
	const controller = new AbortController()

	// Abort if client disconnects
	req.on("close", () => controller.abort())

	try {
		const ctx = await vign.scan({
			target: makeGit(),
			signal: controller.signal,
		})
		res.json(Array.from(ctx.paths.keys()))
	} catch (err) {
		res.status(500).end()
	}
})
```

### Example 3: Stream Cancellation with `scanStream`

```ts
import * as vign from "view-ignored/stream"
import { makeNPM } from "view-ignored/targets"

const controller = new AbortController()
const stream = vign.scanStream({
	target: makeNPM("publish"),
	signal: controller.signal,
})

stream.addEventListener("dirent", ({ detail }) => {
	if (detail.path === "stop-condition.txt") {
		controller.abort()
	}
})

stream.start()
```

## Related Wiki Pages

- [How to Use Stream](How-to-use-stream)
- [Option skipInternal](Option-skipInternal)
- [Home](Home)
