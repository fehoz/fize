# toron

I wrote toron after the third time lunar inventory in dates and durations broke a release; it is one TypeScript file.

toron - lunar inventory for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Running it

```sh
npx toron sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
toron [repair] timestamp #1: the IANA time zone database changes several times a year
toron [repair] timestamp #2: adding a month to January 31 has no single right answer
toron [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
toron [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
toron [pass] timestamp #5: leap seconds exist in UTC but most systems ignore them
toron [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
toron [note] timestamp #7: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
