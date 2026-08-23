# Yarn Classic Target (Yarn v1)

The `makeYarnClassic()` target emulates legacy Yarn v1 (`yarn pack`).

## Source Code & Reference Links

- **Our Implementation**: [`src/targets/yarnClassic.ts`](https://github.com/view-ignored/view-ignored/tree/main/src/targets/yarnClassic.ts)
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

Diagnostic CLI command:

```bash
vign-diff yarn-classic
```

## Usage Example

```ts
import * as vign from "view-ignored"
import { makeYarnClassic } from "view-ignored/targets"

const ctx = await vign.scan({
	target: makeYarnClassic(),
})

console.log(ctx.paths.has("package.json")) // true
```

## Related Wiki Pages

- [Target Yarn](Target-Yarn)
- [Target NPM](Target-NPM)
- [Home](Home)
