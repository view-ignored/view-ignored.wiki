# `vign-diff` Diagnostic CLI Tool

`vign-diff` is a built-in diagnostic CLI utility designed to hunt for bugs and verify ignore rules by comparing `view-ignored` scan output directly against real system command-line tools (such as native Git, NPM, Bun, Yarn, VSCE, JSR, or Deno).

## Command Overview

```bash
vign-diff [command] <target> [flags]
```

### Commands

- **`diff`** _(default)_: Compares `view-ignored` results against native system CLI execution output, reporting any discrepancies.
- **`list`** / **`ls`**: Lists all included files resolved by `view-ignored` for a specific target with high-precision execution timings (`µs` / `ms`).

### Supported Targets

`git`, `npm`, `bun`, `yarn`, `yarn-classic`, `vsce`, `jsr`, `deno`, or **`all`** (scans all supported targets).

## Command Line Flags

| Flag              | Short | Description                                                                                  |
| :---------------- | :---- | :------------------------------------------------------------------------------------------- |
| `--issue`         | `-i`  | Automatically opens a pre-filled GitHub issue in browser if discrepancies are detected.      |
| `--verbose`       | `-V`  | Prints raw JSON diff report.                                                                 |
| `--help`          | `-h`  | Displays help message and flag options.                                                      |
| `--version`       | `-v`  | Displays current package version.                                                            |
| `--cmd <cmd>`     | `-c`  | Overrides the default command used for CLI comparisons.                                      |
| `--cmd-set <set>` | `-s`  | Chooses an alternative command set (e.g. `untracked`, `tracked`, `ignored`, `json`, `text`). |
| `--mode <mode>`   | `-m`  | Specifies target mode for NPM-like packers (`publish`, `bundle`, `list`).                    |
| `--depth <num>`   | —     | Sets maximum directory recursion depth limit.                                                |
| `--dirs`          | —     | Include or exclude directory paths in scan.                                                  |
| `--skip-internal` | —     | Enables or disables skipping internal blocklist entries (`.git`, `node_modules`).            |
| `--invert`        | —     | Sets rule inverting (`true`, `false`, or `2`).                                               |

## Usage Examples

### 1. Basic Git Behavior Check

Compare `view-ignored` against system Git output:

```bash
vign-diff git
```

### 2. Check Untracked Files Only

```bash
vign-diff git -s untracked
```

### 3. List Package Files for NPM Target

```bash
vign-diff list npm
```

### 4. Run Diagnostics Across All Installed Tools & Auto-Open Issue on Discrepancy

```bash
vign-diff all -i
```

### 5. Running from Local Build in Repo

```bash
bun run dev
bun out/cli/vign-diff.js git
```

## How `vign-diff` Works

1. Spawns system CLI command (e.g., `git ls-files --others --exclude-standard --cached` or `npm pack --dry-run --json`).
2. Runs `view-ignored` target scanner (`makeGit()`, `makeNPM()`, etc.) in parallel.
3. Compares file sets and pinpoints missing files or unexpectedly included files.
4. If `--issue` is set, constructs a GitHub issue URL pre-filled with the exact target, environment status, and JSON discrepancy payload.

## Related Wiki Pages

- [Target Git](Target-Git)
- [Target NPM](Target-NPM)
- [How to Contribute](How-to-contribute)
- [Home](Home)
