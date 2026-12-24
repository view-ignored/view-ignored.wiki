# JSR Target

The `makeJSR()` target from [`@view-ignored/target-jsr`](https://npmx.dev/package/@view-ignored/target-jsr) emulates the file selection algorithm of JSR package publishing (`jsr publish`).

## Installation

```bash
bun add view-ignored @view-ignored/target-jsr
```

## Source Code & Reference Links

- **Our Implementation**: [`packages/target-jsr/src/index.ts`](https://github.com/view-ignored/targets/blob/main/packages/target-jsr/src/index.ts) and [`jsrManifest.ts`](https://github.com/view-ignored/targets/blob/main/packages/target-jsr/src/jsrManifest.ts)
- **Original JSR/Deno Implementation**: [denoland/deno](https://github.com/denoland/deno)

## Original Algorithm & CLI Logic

JSR's publishing pipeline reads `jsr.json` or `jsr.jsonc`:

- Evaluates configuration fields `publish.include` / `include` and `publish.exclude` / `exclude`.
- When inclusion rules are present, JSR acts as an inverted allow-list (only files matching `include` patterns are published).
- Always skips VCS metadata (`.git`), hidden system files, and local OS configurations.

## How `view-ignored` Emulates JSR

- Parses `jsr.json` or `jsr.jsonc`.
- Validates configuration keys (`publish.include`, `publish.exclude`, `include`, `exclude`).
- Dynamically toggles target list matching modes based on manifest contents.

## Verification CLI Command

To verify `view-ignored` results against native JSR:

```bash
npx jsr publish --dry-run
# or
deno publish --dry-run
```

## Usage Example

```ts
import * as vign from "view-ignored"
import { makeJSR } from "@view-ignored/target-jsr"

const ctx = await vign.scan({
	target: makeJSR(),
})

console.log(ctx.paths.has("jsr.json")) // true
```

## Related Wiki Pages

- [Target Deno](Target-Deno)
- [Home](Home)
