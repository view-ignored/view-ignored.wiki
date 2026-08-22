# Scan Option: `skipInternal`

The `skipInternal` option enables fast skipping of entire directories matched by internal target rules (such as `.git/`, `node_modules/`, or build outputs) without opening or traversing their contents.

## Type Signature & Default

```ts
skipInternal?: boolean
```

- **Default**: `false`

## What It Does

When `skipInternal` is enabled, if a directory matches a target's internal ignore rules (e.g. `.git` or `node_modules`), `view-ignored` immediately skips `readdir` calls on that directory. This yields massive execution speedups on large codebases.

## Why Use / Why Not Use

### Why Use

- **Maximum Scanning Speed**: Essential for fast packaging, tarball creation, or CLI operations on repositories containing massive `.git` history folders or huge `node_modules` subtrees.
- Recommended for most production scanning workloads where contents of internal blocklist folders do not need to be counted.

### Why Not Use

- **Do NOT use if**:
  1. You need complete total file/dir counts (`totalFiles`, `totalDirs`) inside ignored internal folders.
  2. The target overrides internal patterns or uses inverted matching (`invert: true`).

> [!NOTE]
> `skipInternal` will **never** affect `MatcherContext.totalMatchedFiles`.

## Code Examples

### Example 1: Fast Git Repository Scan

```ts
import * as vign from "view-ignored"
import { makeGit } from "view-ignored/targets"

const ctx = await vign.scan({
	target: makeGit(),
	skipInternal: true,
})
```

### Example 2: Fast NPM Package Tarball Scan

```ts
import * as vign from "view-ignored"
import { makeNPM } from "view-ignored/targets"

const ctx = await vign.scan({
	target: makeNPM("publish"),
	skipInternal: true,
})
```

## Related Wiki Pages

- [Option target](Option-target)
- [How to Pack NPM Tar](How-to-pack-npm-tar)
- [Home](Home)
