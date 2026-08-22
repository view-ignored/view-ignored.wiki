# How to Pack an NPM Tarball

This guide demonstrates how to use `view-ignored` with `makeNPM("publish")` to create a valid NPM package archive (`.tgz`) identical to the output of `npm pack`.

## Why Use `view-ignored` for Tarball Packing?

Standard glob engines or naive directory walkers often include unnecessary build files or miss mandatory files (like entrypoints or `bundledDependencies`). `view-ignored` precisely emulates `npm-packlist`, ensuring:

- Mandatory package files (`package.json`, `README*`, `LICENSE*`) are included.
- `package.json` entry points (`main`, `module`, `bin`, `browser`) are included.
- `files` array inclusions and `.npmignore` / `.gitignore` rules are respected.
- Default exclusions (`node_modules`, VCS directories, lockfiles, debug logs) are applied.
- `skipInternal: true` speeds up scans by skipping `.git` directory reads.

## Step-by-Step Implementation with `tar` / `node-tar`

### 1. Install Dependencies

```bash
bun add view-ignored tar
```

### 2. Scanning and Packing Code Example

```ts
import * as vign from "view-ignored"
import { makeNPM } from "view-ignored/targets"
import tar from "tar"

async function packNpmTarball(cwd: string = process.cwd(), outputPath: string = "package.tgz") {
	// 1. Scan directory using NPM publish target
	const ctx = await vign.scan({
		target: makeNPM("publish"),
		cwd,
		dirs: false, // Return only files (directories are created implicitly by tar)
		skipInternal: true, // Speed up scan
	})

	// 2. Extract list of included file paths
	const filePaths = Array.from(ctx.paths.keys())
	console.log(`Packing ${filePaths.length} files into ${outputPath}...`)

	// 3. Create tar archive
	await tar.create(
		{
			gzip: true,
			file: outputPath,
			cwd,
			prefix: "package", // NPM standard tar root directory prefix
		},
		filePaths,
	)

	console.log("Tarball created successfully!")
}

packNpmTarball()
```

## Handling Bundled Dependencies (`mode: "bundle"`)

If your package uses `bundledDependencies` / `bundleDependencies` and you want to include sub-dependency files inside `node_modules/`, use `makeNPM("bundle")`:

```ts
const ctx = await vign.scan({
	target: makeNPM("bundle"),
	dirs: false,
})
```

## Related Wiki Pages

- [Target NPM](Target-NPM)
- [Option dirs](Option-dirs)
- [Option skipInternal](Option-skipInternal)
- [Home](Home)
