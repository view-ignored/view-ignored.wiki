# VSCE Target (VS Code Extension CLI)

The `makeVSCE()` target from [`@view-ignored/target-vsce`](https://npmx.dev/package/@view-ignored/target-vsce) emulates the file matching algorithm of the VS Code Extension CLI (`vsce package` / `@vscode/vsce`).

## Installation

```bash
bun add view-ignored @view-ignored/target-vsce
```

## Source Code & Reference Links

- **Our Implementation**: [`packages/target-vsce/src/index.ts`](https://github.com/view-ignored/targets/blob/main/packages/target-vsce/src/index.ts) and [`vsceManifest.ts`](https://github.com/view-ignored/targets/blob/main/packages/target-vsce/src/vsceManifest.ts)
- **Original VSCE Implementation**: [`@vscode/vsce`](https://github.com/microsoft/vscode-vsce)
- **VS Code Extension**: [view-ignored/vscode](https://github.com/view-ignored/vscode)

## Original Algorithm & CLI Logic

The `vsce package` tool requires standard workspace fields (`name`, `version`, and `engines.vscode` in `package.json`):

- Reads `.vscodeignore` patterns.
- Falls back to `.gitignore` when `.vscodeignore` is absent.
- Automatically ignores non-production templates, administrative Markdown directories (`.github`), linter configuration templates, and testing rigs.

## How `view-ignored` Emulates VSCE

- Validates `engines.vscode` in `package.json`.
- Registers `.vscodeignore` extractor with fallback to `.gitignore`.
- Applies predefined VSCE default blocklists and mandatory package files.

## Verification CLI Command

To verify `view-ignored` results against native `vsce`:

```bash
vsce ls
```

## Usage Example

```ts
import * as vign from "view-ignored"
import { makeVSCE } from "@view-ignored/target-vsce"

const ctx = await vign.scan({
	target: makeVSCE(),
})

console.log(ctx.paths.has("package.json")) // true
console.log(ctx.paths.has(".vscodeignore")) // false (ignored by default)
```

## Related Wiki Pages

- [Option `target`](Option-target)
- [Home](Home)
