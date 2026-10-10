# `vign-diff` Diagnostic CLI Tool

`vign-diff` is a TS script file and CLI utility designed to check ignore rules by comparing `view-ignored` scan output directly against real system tools.

It's available only under repo's  `scripts` directory. It's not public!

## Command Overview

```bash
bun scripts/vign-diff.ts [command] <target> [flags]
```

### Commands

- **`diff`** _(default)_: Compares `view-ignored` results against native system CLI execution output, reporting any discrepancies.
- **`list`** / **`ls`**: Lists all included files resolved by `view-ignored` for a specific target with execution timings (`µs` / `ms`).

### Supported Targets

`git`, `npm`, `bun`, `yarn`, `yarn-classic`, `vsce`, `jsr`, `deno`, or **`all`** (scans all supported targets).

## Command Line Flags

| Flag              | Short | Description                                                                                  |
| :---------------- | :---- | :------------------------------------------------------------------------------------------- |
| `--issue`         | `-i`  | Opens a pre-filled GitHub issue in browser if discrepancies are detected.                    |
| `--verbose`       | `-V`  | Prints raw JSON diff report.                                                                 |
| `--help`          | `-h`  | Displays help message and flag options.                                                      |
| `--version`       | `-v`  | Displays current package version.                                                            |
| `--cmd <cmd>`     | `-c`  | Overrides the default command used for CLI comparisons.                                      |
| `--cmd-set <set>` | `-s`  | Chooses an alternative command set (e.g. `untracked`, `tracked`, `ignored`, `json`, `text`). |
| `--mode <mode>`   | `-m`  | Specifies target mode for NPM-like packers (`publish`, `bundle`, `list`).                    |
| `--depth <num>`   | —     | Sets maximum directory recursion depth limit.                                                |
| `--dirs`          | —     | Include or exclude directory paths in scan.                                                  |
| `--invert`        | —     | Sets rule inverting (`true`, `false`, or `2`).                                               |

## Usage Examples

### 1. Basic Git Behavior Check

Compare `view-ignored` against system Git output:

```bash
bun scripts/vign-diff.ts git
```

### 2. Check Untracked Files Only

```bash
bun scripts/vign-diff.ts git -s untracked
```

### 3. List Package Files for NPM Target

```bash
bun scripts/vign-diff.ts list npm
```

### 4. Run Diagnostics Across All Installed Tools

```bash
bun scripts/vign-diff.ts all -i
```

## How `vign-diff` Works

1. Spawns system CLI command (e.g., `git ls-files --others --exclude-standard --cached` or `npm pack --dry-run --json`).
2. Runs `view-ignored` target scanner (`makeGit()`, `makeNPM()`, etc.) concurrently.
3. Compares file sets and pinpoints missing files or unexpectedly included files.
4. If `--issue` is set, constructs a GitHub issue URL pre-filled with the target, environment details, and discrepancy payload.

## Related Wiki Pages

- [Target Git](Target-Git)
- [Target NPM](Target-NPM)
- [How to Contribute](How-to-contribute)
- [Home](Home)
