# Deno Target

The `makeDeno()` target from [`@view-ignored/target-deno`](https://npmx.dev/package/@view-ignored/target-deno) emulates file selection for Deno package publishing (`deno publish`).

## Installation

```bash
bun add view-ignored @view-ignored/target-deno
```

## Source Code & Reference Links

- **Our Implementation**: [`packages/target-deno/src/index.ts`](https://github.com/view-ignored/targets/blob/main/packages/target-deno/src/index.ts)
- **Original Deno Implementation**: [denoland/deno](https://github.com/denoland/deno)

## Original Algorithm & CLI Logic

Deno's publishing system behaves similarly to JSR, but searches sequentially for configuration manifests in the workspace root:

1. `deno.json`
2. `deno.jsonc`
3. `jsr.json`
4. `jsr.jsonc`

It extracts `publish.include` / `include` and `publish.exclude` / `exclude` configurations from whichever manifest is found first.

## How `view-ignored` Emulates Deno

- Scans sequentially for `deno.json`, `deno.jsonc`, `jsr.json`, or `jsr.jsonc`.
- Compiles publish and exclude rules from the detected manifest.
- Applies standard VCS exclusions (`.git`).

## Verification CLI Command

To verify `view-ignored` results against native Deno:

```bash
deno publish --dry-run
```

## Usage Example

```ts
import * as vign from "view-ignored"
import { makeDeno } from "@view-ignored/target-deno"

const ctx = await vign.scan({
	target: makeDeno(),
})

console.log(ctx.paths.has("deno.json")) // true
```

## Related Wiki Pages

- [Target JSR](Target-JSR)
- [Home](Home)
