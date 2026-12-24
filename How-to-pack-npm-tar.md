# How to Pack an NPM Tarball

This guide shows how to use `view-ignored` with `makeNPM("publish")`
and [`modern-tar`](https://npmx.dev/package/modern-tar) to build `.tgz` package archives.

## Why Use `view-ignored`?

NPM packing has subtle edge cases and precedence quirks.
`view-ignored` handles all NPM quirks while keeping a tiny footprint:

- **Tiny size**: Tiny dependency-free footprint compared to `npm-packlist` or `ignore-walk`.
- **All NPM quirks**: Respects mandatory files (`package.json`, `README*`, `LICENSE*`), entrypoints (`main`, `module`, `bin`, `types`), `files` patterns, `.npmignore`/`.gitignore` precedence, and `bundledDependencies`.
- **Fast**: Parallel directory walking and zero-allocation matching.

## Method 1: Directory Scan (`vign.scan`)

```bash
bun add view-ignored @view-ignored/target-npm modern-tar
```

```ts
import { createWriteStream } from "node:fs"
import { pipeline } from "node:stream/promises"
import { createGzip } from "node:zlib"
import * as vign from "view-ignored"
import { makeNPM } from "@view-ignored/target-npm"
import { packTar, type TarSource } from "modern-tar/fs"

async function packNpmTarball(cwd = process.cwd(), outputPath = "package.tgz") {
	const ctx = await vign.scan({
		target: makeNPM("publish"),
		cwd,
		dirs: false,
	})

	const sources: TarSource[] = Array.from(ctx.paths.keys()).map((file) => ({
		type: "file",
		source: file,
		target: `package/${file}`,
	}))

	const tarStream = packTar(sources, { cwd })
	await pipeline(tarStream, createGzip(), createWriteStream(outputPath))
}

packNpmTarball()
```

## Method 2: Streaming (`vign.scanStream`)

For large codebases, collect files on the fly with `scanStream`:

```ts
import { createWriteStream } from "node:fs"
import { pipeline } from "node:stream/promises"
import { createGzip } from "node:zlib"
import * as vign from "view-ignored/stream"
import { makeNPM } from "@view-ignored/target-npm"
import { packTar, type TarSource } from "modern-tar/fs"

async function streamNpmTarball(cwd = process.cwd(), outputPath = "package.tgz") {
	const stream = vign.scanStream({
		target: makeNPM("publish"),
		cwd,
		dirs: false,
	})

	const sources: TarSource[] = []

	stream.addEventListener("dirent", ({ detail }) => {
		if (!detail.match.ignored && !detail.isDir) {
			sources.push({
				type: "file",
				source: detail.path,
				target: `package/${detail.path}`,
			})
		}
	})

	await stream.start()

	const tarStream = packTar(sources, { cwd })
	await pipeline(tarStream, createGzip(), createWriteStream(outputPath))
}

streamNpmTarball()
```

## Related Wiki Pages

- [Target NPM](Target-NPM)
- [Option dirs](Option-dirs)
- [Home](Home)
