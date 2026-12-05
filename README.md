# tetap

Lint-style bom report checks for XML documents, implemented in TypeScript with zero dependencies.

Bom report checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about bom report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/tetap/releases) and [wiki](https://github.com/tahuq/tetap/wiki)

## The problem

Edge cases drive this project. Example one: whitespace between elements may or may not be significant. Example two: attribute order is not significant, so canonical form needs sorting.

## Setup

```sh
npm install github:tahuq/tetap
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx tetap sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N elements |

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- External entities can read local files if the parser resolves them (XXE).
- An XML declaration's encoding must match the actual bytes.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE). An XML declaration's encoding must match the actual bytes.

## Example run

```
[WARN] tetap element=1 whitespace between elements may or may not be significant
[FIXABLE] tetap element=2 attribute order is not significant, so canonical form needs 
[WARN] tetap element=3 CDATA sections and escaped text are equivalent after parsing
[OK] tetap element=4 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] tetap element=5 external entities can read local files if the parser resolve
[OK] tetap element=6 an XML declaration's encoding must match the actual bytes
[WARN] tetap element=7 whitespace between elements may or may not be significant
[WARN] tetap element=8 attribute order is not significant, so canonical form needs 
[WARN] tetap element=9 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
