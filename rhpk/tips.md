# xavet

xavet exists because sunset metrics on dates and durations kept going wrong in our scripts.

xavet - sunset metrics for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx xavet sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
xavet [pass] timestamp #1: the IANA time zone database changes several times a year
xavet [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
xavet [note] timestamp #3: time zone abbreviations like CST are ambiguous across region
xavet [note] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
xavet [repair] timestamp #5: adding a month to January 31 has no single right answer
xavet [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
xavet [repair] timestamp #7: the IANA time zone database changes several times a year
xavet [pass] timestamp #8: leap seconds exist in UTC but most systems ignore them
xavet [note] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xavet only handles sunset metrics for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
