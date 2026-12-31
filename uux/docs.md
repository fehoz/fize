# fuwoh

fuwoh checks dates and durations for sunset hygiene problems and prints a short, stable report you can diff in CI.

fuwoh - sunset hygiene for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx fuwoh sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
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
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
fuwoh [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
fuwoh [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
fuwoh [note] timestamp #3: the IANA time zone database changes several times a year
fuwoh [pass] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
fuwoh [note] timestamp #5: adding a month to January 31 has no single right answer
fuwoh [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
fuwoh [note] timestamp #7: time zone abbreviations like CST are ambiguous across region
fuwoh [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
fuwoh [pass] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

fuwoh only handles sunset hygiene for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
