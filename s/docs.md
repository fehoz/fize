# ziguc

ziguc is a TypeScript utility that inspects version strings for zeroone breakdown issues and returns a precise exit code.

ziguc - zeroone breakdown for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx ziguc sample.semver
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
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, leading zeros in numeric fields are invalid.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence.

## Sample output

```
ziguc [repair] version #1: pre-release versions sort before the release with the same c
ziguc [repair] version #2: leading zeros in numeric fields are invalid
ziguc [pass] version #3: numeric pre-release identifiers compare numerically, others 
ziguc [note] version #4: caret ranges treat 0.x versions differently from 1.x and abo
ziguc [pass] version #5: a leading v is common in tags but not part of the semver gra
ziguc [repair] version #6: build metadata after + is ignored for precedence
ziguc [pass] version #7: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

ziguc only handles zeroone breakdown for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
