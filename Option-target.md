# Scan Option: `target`

The `target` option specifies the target matcher rules and extractor configurations used during directory scanning.

## Type Signature & Default

```ts
target: Target
```

- **Required**: Yes
- **Default**: None (Must be explicitly provided)

## What It Does

`target` defines the rule sets, extractor functions (for `.gitignore`, `.npmignore`, `.vscodeignore`, `package.json`, etc.), and root traversal path. It tells `view-ignored` which tool's ignore semantics to emulate (e.g. Git, NPM, Bun, Yarn, VSCE, JSR, Deno, or Custom).

Built-in targets are separate packages. Install `view-ignored` and the target package you need, for example:

```bash
bun add view-ignored @view-ignored/target-git
```

## Why Use / Why Not Use

### Why Use

- Mandatory option for every scan.
- Allows precise emulation of specific tool ignore behaviors without launching heavy CLI binaries.

### Why Not Use

- Cannot be omitted. Choose the target matching your specific tool ecosystem or task.

## Code Examples

### Example 1: Standard Git Target Scan

```ts
import * as vign from "view-ignored"
import { makeGit } from "@view-ignored/target-git"

const ctx = await vign.scan({
	target: makeGit(),
})
```

### Example 2: NPM Publish Target Scan

```ts
import * as vign from "view-ignored"
import { makeNPM } from "@view-ignored/target-npm"

const ctx = await vign.scan({
	target: makeNPM("publish"),
})
```

### Example 3: NPM Bundle Target Scan (Includes `bundledDependencies`)

```ts
import * as vign from "view-ignored"
import { makeNPM } from "@view-ignored/target-npm"

const ctx = await vign.scan({
	target: makeNPM("bundle"),
})
```

### Example 4: Custom Docker Target Scan

```ts
import * as vign from "view-ignored"
import { makeDocker } from "./customDockerTarget"

const ctx = await vign.scan({
	target: makeDocker(),
})
```

## Related Wiki Pages

- [Target Git](Target-Git)
- [Target NPM](Target-NPM)
- [Target Custom](Target-Custom)
- [Home](Home)
