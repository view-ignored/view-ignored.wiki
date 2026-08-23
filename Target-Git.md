# Git Target

The `makeGit()` target emulates Git's native file status and ignore rules resolution algorithm according to the official Git specification.

## Source Code & Reference Links

- **Our Implementation**: [`src/targets/git.ts`](https://github.com/view-ignored/view-ignored/tree/main/src/targets/git.ts) and [`src/targets/gitConfig.ts`](https://github.com/view-ignored/view-ignored/tree/main/src/targets/gitConfig.ts)
- **Original Git Implementation**:
  - Git's `dir.c`: [git/dir.c](https://github.com/git/git/blob/master/dir.c) (specifically `setup_standard_excludes`)
  - Git's `wildmatch.c`: [git/wildmatch.c](https://github.com/git/git/blob/master/wildmatch.c)

## Original Algorithm & CLI Logic

Git resolves file status by walking directories from `/` (the system root) and evaluating rules in order of precedence:

1. **Built-in defaults**: Hardcoded repository metadata ignores (e.g., `.git/`).
2. **Global configuration rules**:
   - Parsed from system-wide `.gitconfig` or user configs (`~/.gitconfig`, `$XDG_CONFIG_HOME/git/config`).
   - Custom ignore files specified by the `core.excludesfile` variable (falling back to `$XDG_CONFIG_HOME/git/ignore` or `~/.config/git/ignore`).
3. **Repository-specific info/exclude**: Local configuration overrides inside `.git/info/exclude`.
4. **Per-directory `.gitignore` files**: Parsed hierarchically during directory traversal from root down to subdirectories.
5. **System settings**: Respects `core.ignorecase` to toggle case-insensitive glob matching across all extractors.

## How `view-ignored` Emulates Git

- Searches upwards from `cwd` to locate the `.git` repository directory.
- Reads `.git/config` and global git configurations to extract `core.ignorecase` and `core.excludesfile`.
- Dynamically toggles case-insensitive extractor mode when `core.ignorecase` is enabled.
- Parses `.gitignore` files at every directory level, supporting character classes, bracket expressions, leading slashes, trailing slashes, and escaped exclamation marks (`\!` for non-negated literal `!` starting file patterns).
- Automatically skips `.git/` internal repository metadata.

## Verification CLI Command

To verify `view-ignored` results against native Git on your system:

```bash
git ls-files --others --exclude-standard --cached
```

Or run the built-in diagnostic CLI tool:

```bash
vign-diff git
```

## Usage Examples

### Basic Git Scan

```ts
import * as vign from "view-ignored"
import { makeGit } from "view-ignored/targets"

const ctx = await vign.scan({
	target: makeGit(),
})

console.log(ctx.paths.has(".git/HEAD")) // false (ignored by internal rules)
console.log(ctx.paths.has("src/index.ts")) // true (included)
```

### Inspecting Match Origins

```ts
const match = ctx.paths.get("src/index.ts")
if (match) {
	console.log("Ignored:", match.ignored)
	console.log("Source path:", match.source?.path) // e.g., ".gitignore"
	console.log("Pattern:", match.pattern) // e.g., "*.log"
}
```

### Fast Git Scan with `skipInternal`

```ts
const ctx = await vign.scan({
	target: makeGit(),
	skipInternal: true, // Skips reading .git directory contents for maximum speed
})
```

## Related Wiki Pages

- [Option `skipInternal`](Option-skipInternal)
- [Target Custom](Target-Custom)
- [Home](Home)
