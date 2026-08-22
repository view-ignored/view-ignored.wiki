# NPM Target

The `makeNPM(mode)` target emulates the file selection algorithm used by `npm pack` and the official [`npm-packlist`](https://github.com/npm/npm-packlist) package.

## Source Code & Reference Links

- **Our Implementation**: [`src/targets/npm.ts`](https://github.com/Mopsgamer/view-ignored/tree/main/src/targets/npm.ts) and [`src/targets/npmManifest.ts`](https://github.com/Mopsgamer/view-ignored/tree/main/src/targets/npmManifest.ts)
- **Original NPM Implementation**: [`npm-packlist`](https://github.com/npm/npm-packlist)

## Target Modes

`makeNPM` accepts a `mode` parameter:

| Mode                    | Description                                                                                                                                                                    | Use Case                                            |
| :---------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------- |
| `"publish"` _(default)_ | Applies full NPM packing rules: forced inclusions, `files` allow-list, `.npmignore`/`.gitignore` precedence, and default exclusions (`.git`, `node_modules`, lockfiles, logs). | Building production npm tarballs (`.tgz`).          |
| `"bundle"`              | Omits default exclusions so `bundledDependencies`/`bundleDependencies` subfolders inside `node_modules/` remain included.                                                      | Creating tar archives with bundled dependencies.    |
| `"list"`                | Lists package files without applying publish-specific exclusions.                                                                                                              | Auditing files or building directory listing tools. |

## Original Algorithm & CLI Logic

The official `npm pack` command runs a priority-based resolution algorithm:

1. **Strictly Included (Forced Inclusions)**:
   - `package.json`
   - Primary documentation: `README`, `LICENSE`, `LICENCE`, `COPYING` (with any extension like `.md`, `.txt`).
   - Entrypoint fields specified in `package.json`: `main`, `module`, `browser`, `bin` (string or object targets).
2. **Inverted Allow-List (`files` array)**:
   - If `package.json` contains a `files` array, NPM operates in an inverted matching mode, allowing only paths matching `files` patterns plus mandatory files.
3. **Conditional Exclude Rules**:
   - If no `files` field is defined, NPM extracts ignore rules from `.npmignore` files.
   - If `.npmignore` is absent, it falls back to `.gitignore`.
4. **Strictly Excluded (Default Blocklist)**:
   - Hardcoded ignores: `node_modules`, VCS directories (`.git`, `.svn`, `.hg`, `CVS`), lockfiles (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`, `bun.lockb`), `.npmrc`, debug logs (`npm-debug.log`), OS files (`.DS_Store`), swap files, etc.

## How `view-ignored` Emulates NPM

- Parses root `package.json` to extract package details (`name`, `version`, `main`, `module`, `browser`, `bin`, `files`, `bundleDependencies`).
- Automatically handles sub-dependency folders under `bundledDependencies`.
- Emulates symbolic link behavior for followed bundled dependencies via `followSymlinks`.
- Maps forced inclusions and executes priority-ordered cascading glob rules.

## Verification CLI Command

To verify `view-ignored` results against native NPM on your system:

```bash
npm pack --dry-run
```

Diagnostic CLI command:

```bash
vign-diff npm
```

## Usage Examples

### Scanning for Package Publishing

```ts
import * as vign from "view-ignored"
import { makeNPM } from "view-ignored/targets"

const ctx = await vign.scan({
	target: makeNPM("publish"),
})

console.log(ctx.paths.has("package.json")) // true
console.log(ctx.paths.has("node_modules/")) // false
```

### Bundled Dependencies Scan

```ts
const ctx = await vign.scan({
	target: makeNPM("bundle"),
})
```

## Related Wiki Pages

- [How to Pack an NPM Tarball](How-to-pack-npm-tar)
- [Option `target`](Option-target)
- [Home](Home)
