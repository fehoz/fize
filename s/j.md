# xapin

xapin is a TypeScript utility that inspects version strings for unpinned breakdown issues and returns a precise exit code.

xapin - unpinned breakdown for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xapin sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: build metadata after + is ignored for precedence. Also, leading zeros in numeric fields are invalid.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
xapin [repair] version #1: build metadata after + is ignored for precedence
xapin [pass] version #2: leading zeros in numeric fields are invalid
xapin [pass] version #3: numeric pre-release identifiers compare numerically, others 
xapin [pass] version #4: a leading v is common in tags but not part of the semver gra
xapin [pass] version #5: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xapin only handles unpinned breakdown for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
