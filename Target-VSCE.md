# VSCE Target (VS Code Extension CLI)

The `makeVSCE()` target emulates the file matching algorithm of the VS Code Extension CLI (`vsce package` / `@vscode/vsce`).

## Source Code & Reference Links

- **Our Implementation**: [`src/targets/vsce.ts`](https://github.com/Mopsgamer/view-ignored/tree/main/src/targets/vsce.ts) and [`src/targets/vsceManifest.ts`](https://github.com/Mopsgamer/view-ignored/tree/main/src/targets/vsceManifest.ts)
- **Original VSCE Implementation**: [`@vscode/vsce`](https://github.com/microsoft/vscode-vsce)
- **VS Code Extension**: [Mopsgamer/view-ignored-vscode](https://github.com/Mopsgamer/view-ignored-vscode)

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

Diagnostic CLI command:

```bash
vign-diff vsce
```

## Usage Example

```ts
import * as vign from "view-ignored"
import { makeVSCE } from "view-ignored/targets"

const ctx = await vign.scan({
	target: makeVSCE(),
})

console.log(ctx.paths.has("package.json")) // true
console.log(ctx.paths.has(".vscodeignore")) // false (ignored by default)
```

## Related Wiki Pages

- [Option `target`](Option-target)
- [Home](Home)
