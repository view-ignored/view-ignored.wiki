# Yarn Target (Yarn Berry v2+)

The `makeYarn()` target from [`@view-ignored/target-yarn`](https://npmx.dev/package/@view-ignored/target-yarn) emulates the workspace packaging behavior of modern Yarn (Berry v2+).

## Installation

```bash
bun add view-ignored @view-ignored/target-yarn
```

## Source Code & Reference Links

- **Our Implementation**: [`packages/target-yarn/src/index.ts`](https://github.com/view-ignored/targets/blob/main/packages/target-yarn/src/index.ts)
- **Original Yarn Implementation**: [`@yarnpkg/plugin-pack`](https://github.com/yarnpkg/berry/tree/master/packages/plugin-pack)

## Original Algorithm & CLI Logic

Modern Yarn uses `@yarnpkg/plugin-pack` to package workspaces:

- Applies case-insensitive matching rules to package manifests and standard documentation (`README*`, `LICENSE*`, `CHANGELOG*`).
- Extracts ignore lists from `.npmignore` and fallback `.gitignore` files.
- Prevents packaging of Yarn workspace metadata (such as `.yarnrc.yml`, `.yarn`, output `.tgz` files, and `.pnpm-store`).
- Respects `files` field when present in `package.json`.

## How `view-ignored` Emulates Yarn

- Maps Berry's exact exclude and include lists.
- Parses entry fields (`main`, `module`, `bin`, `browser`).
- Performs case-insensitive rule extraction across local ignore manifests.

## Verification CLI Command

To verify `view-ignored` results against Yarn Berry:

```bash
yarn pack --dry-run
```

## Usage Example

```ts
import * as vign from "view-ignored"
import { makeYarn } from "@view-ignored/target-yarn"

const ctx = await vign.scan({
	target: makeYarn(),
})

console.log(ctx.paths.has(".yarnrc.yml")) // false (ignored)
console.log(ctx.paths.has("package.json")) // true
```

## Related Wiki Pages

- [Target Yarn Classic](Target-Yarn-Classic)
- [Target NPM](Target-NPM)
- [Home](Home)
