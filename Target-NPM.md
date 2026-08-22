# How to Pack an NPM Tarball

This guide demonstrates how to use `view-ignored` with `makeNPM("publish")` (or `makeNPM()`) to create a valid NPM package archive (`.tgz`) identical to the output of `npm pack`.

## Why Use `view-ignored` for Tarball Packing?

Standard glob engines or naive directory walkers often include unnecessary build files or miss mandatory files (like entrypoints or `bundledDependencies`). `view-ignored` precisely emulates `npm-packlist`, ensuring:

- Mandatory package files (`package.json`, `README*`, `LICENSE*`) are included.
- `package.json` entry points (`main`, `module`, `bin`, `browser`) are included.
- `files` array inclusions and `.npmignore` / `.gitignore` rules are respected.
- `bundledDependencies` / `bundleDependencies` inside `node_modules/` are automatically detected and included.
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
import * as tar from "tar"

async function packNpmTarball(cwd: string = process.cwd(), outputPath: string = "package.tgz") {
	// 1. Scan directory using NPM target (defaults to mode "publish")
	const ctx = await vign.scan({
		target: makeNPM("publish"), // or simply makeNPM()
		cwd,
		dirs: false, // Return only files (directories are created implicitly by tar)
		skipInternal: true, // Speed up scan by ignoring .git contents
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
			prefix: "package", // Standard NPM tar root directory prefix ("package/")
		},
		filePaths,
	)

	console.log("Tarball created successfully!")
}

packNpmTarball()
```

## Related Wiki Pages

- [Target NPM](Target-NPM)
- [Option dirs](Option-dirs)
- [Option skipInternal](Option-skipInternal)
- [Home](Home)
