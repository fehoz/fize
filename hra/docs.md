# noduf

I wrote noduf after the third time giga outline in measured quantities broke a release; it is one TypeScript file.

noduf - giga outline for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx noduf sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
noduf [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
noduf [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
noduf [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
noduf [pass] quantity #4: dimensionless ratios still need a stated base to compare
noduf [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
noduf [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
noduf [pass] quantity #7: floating-point rounding makes repeated unit conversion drift
noduf [pass] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

noduf only handles giga outline for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
