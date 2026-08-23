# Bun Target

The `makeBun()` target emulates Bun's native package packing engine (`bun pm pack`).

## Source Code & Reference Links

- **Our Implementation**: [`src/targets/bun.ts`](https://github.com/view-ignored/view-ignored/tree/main/src/targets/bun.ts)
- **Original Bun Engine**: [oven-sh/bun](https://github.com/oven-sh/bun) (Rust package manager packer)

## Original Algorithm & CLI Logic

Bun's native implementation of `bun pm pack` mimics NPM's packing behavior but with subtle differences:

- Validates the manifest (`package.json`).
- Enforces hardcoded inclusions (`package.json`, standard documentation like `README`, `LICENSE`, `COPYING`, and `bin` file paths).
- Excludes lockfiles (`bun.lock`, `bun.lockb`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`) and system environments by default.
- Processes `.npmignore` and fallback `.gitignore` files.

## How `view-ignored` Emulates Bun

- Reads `package.json` to extract `bin` configurations and package entrypoints.
- Enforces specific hardcoded defaults mapped inside Bun's Rust packer engine.
- Matches ignore manifests and handles lockfile exclusions.

## Verification CLI Command

To verify `view-ignored` results against native Bun on your system:

```bash
bun pm pack --dry-run
```

Diagnostic CLI command:

```bash
vign-diff bun
```

## Usage Example

```ts
import * as vign from "view-ignored"
import { makeBun } from "view-ignored/targets"

const ctx = await vign.scan({
	target: makeBun(),
})

console.log(ctx.paths.has("package.json")) // true
console.log(ctx.paths.has("bun.lockb")) // false
```

## Related Wiki Pages

- [Target NPM](Target-NPM)
- [How to Create a Target Plugin Package](How-to-create-plugin-public-npm-package)
- [Home](Home)
