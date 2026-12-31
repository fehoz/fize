# qenuc

qenuc is a TypeScript utility that inspects dates and durations for agenda layout issues and returns a precise exit code.

qenuc - agenda layout for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx qenuc sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
qenuc [pass] timestamp #1: the IANA time zone database changes several times a year
qenuc [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
qenuc [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
qenuc [pass] timestamp #4: adding a month to January 31 has no single right answer
qenuc [pass] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
qenuc [repair] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
qenuc [repair] timestamp #7: the IANA time zone database changes several times a year
qenuc [pass] timestamp #8: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qenuc only handles agenda layout for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
