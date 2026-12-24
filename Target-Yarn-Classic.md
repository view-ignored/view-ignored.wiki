# Yarn Classic Target (Yarn v1)

The `makeYarnClassic()` target from [`@view-ignored/target-yarn-classic`](https://npmx.dev/package/@view-ignored/target-yarn-classic) emulates legacy Yarn v1 (`yarn pack`).

## Installation

```bash
bun add view-ignored @view-ignored/target-yarn-classic
```

## Source Code & Reference Links

- **Our Implementation**: [`packages/target-yarn-classic/src/index.ts`](https://github.com/view-ignored/targets/blob/main/packages/target-yarn-classic/src/index.ts)
- **Original Yarn Classic Implementation**: [`yarnpkg/yarn`](https://github.com/yarnpkg/yarn)

## Original Algorithm & CLI Logic

Legacy Yarn v1 evaluates package files with specific case-insensitive logic:

- Reads `.yarnignore`, `.npmignore`, and `.gitignore` case-insensitively.
- Applies standard built-in packing exclusions (VCS directories, logs, lockfiles).
- Evaluates a standard case-insensitive allow-list for documentation, license templates, change logs, and `package.json` entrypoints.

## How `view-ignored` Emulates Yarn Classic

- Matches Classic's built-in exclude list.
- Performs case-insensitive rule extraction across `.yarnignore`, `.npmignore`, and `.gitignore`.
- Ensures identical rule evaluation as legacy Yarn v1.

## Verification CLI Command

To verify `view-ignored` results against Yarn v1:

```bash
yarn pack --dry-run
```

## Usage Example

```ts
import * as vign from "view-ignored"
import { makeYarnClassic } from "@view-ignored/target-yarn-classic"

const ctx = await vign.scan({
	target: makeYarnClassic(),
})

console.log(ctx.paths.has("package.json")) // true
```

## Related Wiki Pages

- [Target Yarn](Target-Yarn)
- [Target NPM](Target-NPM)
- [Home](Home)
