# gixaj

gixaj is a TypeScript utility that inspects version strings for floating tally issues and returns a precise exit code.

gixaj - floating tally for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx gixaj sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
gixaj [repair] version #1: leading zeros in numeric fields are invalid
gixaj [note] version #2: a leading v is common in tags but not part of the semver gra
gixaj [pass] version #3: build metadata after + is ignored for precedence
gixaj [note] version #4: pre-release versions sort before the release with the same c
gixaj [repair] version #5: numeric pre-release identifiers compare numerically, others 
gixaj [repair] version #6: caret ranges treat 0.x versions differently from 1.x and abo
gixaj [repair] version #7: leading zeros in numeric fields are invalid
gixaj [note] version #8: a leading v is common in tags but not part of the semver gra
gixaj [repair] version #9: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

gixaj only handles floating tally for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
