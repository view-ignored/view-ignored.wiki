# Target Plugin Packages & Architecture

Target plugins extend `view-ignored` with custom target rules, extractors, and manifest parsers for specialized toolchains or frameworks.

The built-in targets are maintained as `@view-ignored/target-*` packages in the [`view-ignored/targets`](https://github.com/view-ignored/targets) monorepo. Use them as references when you build your own package.

## Creating Target Plugins with `@view-ignored/create`

To create a new target plugin package, use the generator package `@view-ignored/create` (binary `vign-create`).

```bash
# Using bunx
bunx @view-ignored/create <target-name>

# Using npx / npm create
npx @view-ignored/create <target-name>
npm create @view-ignored <target-name>
```

The generator scaffolds a standalone repository following the official package naming convention: `@view-ignored/target-<name>`.

### Generated Plugin Structure

The scaffolded project includes:
- Direct implementation of the `Target` interface.
- Pre-configured TypeScript build and testing setup.
- Integration test setup for validating against `view-ignored` core.

## Publishing Plugin Packages

Once developed and tested, target plugin packages can be published to NPM or JSR as standalone packages (e.g. `@view-ignored/target-docker` or `@scope/view-ignored-target-custom`).

## Related Wiki Pages

- [Target Custom](Target-Custom)
- [How to Contribute](How-to-contribute)
- [Home](Home)
