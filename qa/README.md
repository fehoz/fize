# vuguv

vuguv is a TypeScript utility that inspects version strings for advisory hotspot issues and returns a precise exit code.

vuguv - advisory hotspot for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vuguv sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## What it catches

- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid.

## Sample output

```
vuguv [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
vuguv [note] version #2: numeric pre-release identifiers compare numerically, others 
vuguv [note] version #3: build metadata after + is ignored for precedence
vuguv [repair] version #4: a leading v is common in tags but not part of the semver gra
vuguv [repair] version #5: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vuguv only handles advisory hotspot for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

vuguv only handles advisory hotspot for version strings. Anything else is left to other tools.
