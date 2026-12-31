# tafig

I wrote tafig after the third time civil glance in dates and durations broke a release; it is one TypeScript file.

tafig - civil glance for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while the IANA time zone database changes several times a year.

## Running it

```sh
npx tafig sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.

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

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
tafig [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
tafig [pass] timestamp #2: the IANA time zone database changes several times a year
tafig [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
tafig [repair] timestamp #4: adding a month to January 31 has no single right answer
tafig [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
tafig [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
tafig [note] timestamp #7: leap seconds exist in UTC but most systems ignore them
tafig [note] timestamp #8: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

tafig only handles civil glance for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
