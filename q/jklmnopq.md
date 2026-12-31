# buhaf

buhaf is a TypeScript utility that inspects measured quantities for foot rollup issues and returns a precise exit code.

buhaf - foot rollup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx buhaf sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
buhaf [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
buhaf [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
buhaf [pass] quantity #3: dimensionless ratios still need a stated base to compare
buhaf [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
buhaf [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
buhaf [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
buhaf [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
buhaf [note] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

buhaf only handles foot rollup for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
