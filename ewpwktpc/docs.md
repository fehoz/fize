# neqag

I wrote neqag after the third time hijri rollup in dates and durations broke a release; it is one TypeScript file.

neqag - hijri rollup for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx neqag sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, the IANA time zone database changes several times a year.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
neqag [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
neqag [note] timestamp #2: the IANA time zone database changes several times a year
neqag [note] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
neqag [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
neqag [note] timestamp #5: adding a month to January 31 has no single right answer
neqag [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
neqag [pass] timestamp #7: leap seconds exist in UTC but most systems ignore them
neqag [pass] timestamp #8: the IANA time zone database changes several times a year
neqag [note] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
