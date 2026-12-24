# Target NPM

The `makeNPM(mode)` target from [`@view-ignored/target-npm`](https://npmx.dev/package/@view-ignored/target-npm) emulates the file selection algorithm used by `npm pack` and the official [`npm-packlist`](https://github.com/npm/npm-packlist) package.

## Installation

```bash
bun add view-ignored @view-ignored/target-npm
```

## Source Code & Reference Links

- **Our Implementation**: [`packages/target-npm/src/index.ts`](https://github.com/view-ignored/targets/blob/main/packages/target-npm/src/index.ts), [`npmManifest.ts`](https://github.com/view-ignored/targets/blob/main/packages/target-npm/src/npmManifest.ts), and [`packagejson.ts`](https://github.com/view-ignored/targets/blob/main/packages/target-npm/src/packagejson.ts)
- **Original NPM Implementation**: [`npm-packlist`](https://github.com/npm/npm-packlist)

## Target Modes

`makeNPM` accepts an optional `mode` parameter:

| Mode                    | Description                                                                                                                                                                                                                                                                                                                  | Use Case                                                                             |
| :---------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------- |
| `"publish"` _(default)_ | Applies full NPM packing rules: mandatory file inclusions (`package.json`, `README*`, `LICENSE*`, `main`, `bin`, etc.), `files` array filtering, `.npmignore`/`.gitignore` priority, and default exclusions (`.git`, `node_modules`, lockfiles, logs). Automatically detects and recursively includes `bundledDependencies`. | Building production npm tarballs (`.tgz`) or replicating `npm pack` / `npm publish`. |
| `"list"`                | Lists package files without enforcing strict `package.json` manifest checks or publish-specific exclusions.                                                                                                                                                                                                                  | Auditing directory files or inspecting pattern rules in loose mode.                  |
| `"bundle"`              | Internal mode used by `view-ignored` during recursive scans of `bundledDependencies` inside `node_modules/` to bypass top-level `node_modules` exclusion rules.                                                                                                                                                              | Internal recursive sub-dependency scanning.                                          |

## Original Algorithm & Rules

The official `npm pack` command runs a priority-based resolution algorithm:

1. **Mandatory Inclusions (Forced Inclusions)**:
   - `package.json`
   - Primary documentation: `README`, `LICENSE`, `LICENCE`, `COPYING` (with any file extension like `.md`, `.txt`).
   - Entrypoint fields specified in `package.json`: `main`, `module`, `browser`, `bin` (string or object targets).
   - Dependencies specified in `bundledDependencies` / `bundleDependencies` inside `node_modules/`.
2. **`files` Array Allow-List**:
   - If `package.json` contains a `files` array, NPM operates in an inverted matching mode, allowing only paths matching `files` patterns plus mandatory files.
3. **Ignore Files**:
   - If no `files` field matches, NPM extracts ignore rules from `.npmignore` files.
   - If `.npmignore` is absent, it falls back to `.gitignore`.
4. **Default Exclusions (Blocklist)**:
   - Hardcoded ignores: `node_modules` (except bundled dependencies), VCS directories (`.git`, `.svn`, `.hg`, `CVS`), lockfiles (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`, `bun.lockb`), `.npmrc`, debug logs (`npm-debug.log`), OS files (`.DS_Store`), swap files, etc.

## How `view-ignored` Emulates NPM

- Parses root `package.json` to extract entrypoints (`main`, `module`, `browser`, `bin`), `files` patterns, and `bundledDependencies`.
- Automatically handles sub-dependency folders under `bundledDependencies`.
- Emulates symbolic link behavior for followed bundled dependencies via `followSymlinks`.
- Maps forced inclusions and executes priority-ordered cascading glob rules identically to `npm-packlist`.

## Verification CLI Command

To verify `view-ignored` results against native NPM on your system:

```bash
npm pack --dry-run
```

## Usage Example

```ts
import * as vign from "view-ignored"
import { makeNPM } from "@view-ignored/target-npm"

// Scan directory using NPM publish rules (default)
const ctx = await vign.scan({
	target: makeNPM("publish"), // or simply makeNPM()
})

console.log(ctx.paths.has("package.json")) // true
console.log(ctx.paths.has("node_modules/express/index.js")) // false (unless bundledDependencies includes express)
```

## Related Wiki Pages

- [How to Pack an NPM Tarball](How-to-pack-npm-tar)
- [Option target](Option-target)
- [Home](Home)
