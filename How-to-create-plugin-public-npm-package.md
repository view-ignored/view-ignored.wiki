# How to Create a Public Target Plugin NPM Package

This guide explains how to create, test, lint, build, and publish a custom `view-ignored` target plugin as a public NPM package using Bun and TypeScript, taking **this repository** (`view-ignored`) as the exact template structure.

## Repository Template Structure

```
view-ignored-target-mytool/
├── src/
│   ├── index.ts          # Main package export (re-exports makeMyTool)
│   ├── mytool.ts         # Target implementation
│   ├── index.test.ts     # Unit tests using bun test
│   └── tsconfig.json     # Dev TypeScript config
├── .gitignore
├── .oxlintrc.json        # Oxlint config
├── .oxfmtrc.json         # Oxfmt config
├── .release-it.json      # Release-it config
├── bunfig.toml           # Bun environment config
├── package.json          # Package manifest & export map
├── README.md
└── wiki/                 # Documentation pages
```

## Step 1: `package.json` Setup

Follow `view-ignored`'s exact manifest structure with subpaths, TypeScript compat checks, `oxlint`, `oxfmt`, and `publint`:

```json
{
	"name": "view-ignored-target-mytool",
	"version": "1.0.0",
	"description": "Custom view-ignored target plugin for MyTool",
	"keywords": ["view-ignored", "target", "mytool", "ignore", "glob"],
	"license": "MIT",
	"type": "module",
	"main": "./out/index.js",
	"types": "./out/index.d.ts",
	"exports": {
		".": {
			"types": "./out/index.d.ts",
			"default": "./out/index.js"
		}
	},
	"publishConfig": {
		"access": "public"
	},
	"scripts": {
		"prerelease": "bun check && bun run test && bun run prod && bun run lint && bun run fmt --check && bun publint --pack npm --strict",
		"check": "bun tsc -p src --noEmit",
		"test": "bun test --timeout 5000 src",
		"prod": "rm -rf out && bun tsc -p src/tsconfig.prod.json --emitDeclarationOnly && bun tsc -p src/tsconfig.prod.json --removeComments -d false && oxfmt out",
		"lint": "bun run oxlint --type-aware",
		"fmt": "bun run oxfmt"
	},
	"peerDependencies": {
		"view-ignored": "^0.12.0"
	},
	"devDependencies": {
		"@types/bun": "latest",
		"@types/node": "latest",
		"oxfmt": "latest",
		"oxlint": "latest",
		"publint": "latest",
		"release-it": "latest",
		"typescript": "^5.7.3",
		"view-ignored": "^0.12.0"
	}
}
```

## Step 2: Target Implementation (`src/mytool.ts`)

Implement the `Target` interface using `view-ignored/patterns`:

```ts
import type { Target } from "view-ignored/targets"
import {
	type Extractor,
	extractGitignore,
	ruleTest,
	ruleCompile,
	type InternalRules,
	type GlobRule,
} from "view-ignored/patterns"

let cachedMyToolRule: GlobRule | null = null

export function makeMyTool(): Target {
	const extractors: Extractor[] = [
		{
			extract: extractGitignore,
			path: ".mytoolignore",
		},
	]

	// Pre-compile rules outside hot execution paths
	cachedMyToolRule ||= ruleCompile({
		compiled: null,
		excludes: true,
		list: [".mytool/", "*.tmp"],
	})

	const internal: InternalRules = {
		before: [cachedMyToolRule],
		after: [],
	}

	return {
		extractors,
		ignores: ruleTest,
		internalRules: internal,
		root: ".",
	}
}
```

## Step 3: Main Export (`src/index.ts`)

```ts
export { makeMyTool } from "./mytool.js"
```

## Step 4: Unit Testing (`src/index.test.ts`)

Write unit tests using Bun's test runner and `memfs`:

```ts
import { test, expect } from "bun:test"
import * as vign from "view-ignored/browser"
import { makeMyTool } from "./index.js"
import { createFsFromVolume, Volume } from "memfs"

test("makeMyTool includes valid files and excludes .mytoolignore patterns", async () => {
	const vol = Volume.fromJSON({
		"/app/.mytoolignore": "*.tmp\ncache/",
		"/app/src/index.ts": "console.log('hi')",
		"/app/temp.tmp": "data",
	})
	const customFs = createFsFromVolume(vol)

	const ctx = await vign.scan({
		target: makeMyTool(),
		cwd: "/app",
		fs: customFs,
	})

	expect(ctx.paths.has("src/index.ts")).toBe(true)
	expect(ctx.paths.has("temp.tmp")).toBe(false)
})
```

## Step 5: Verification & Publishing

Run full prerelease validation (type checking, test execution, prod build, oxlint, oxfmt, publint) before publishing:

```bash
bun run prerelease
bun pm publish --access public
```

## Related Wiki Pages

- [Target Custom](Target-Custom)
- [How to Contribute](How-to-contribute)
- [Home](Home)
