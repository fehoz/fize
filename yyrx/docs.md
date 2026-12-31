# hozus

hozus checks TOML files for strings health problems and prints a short, stable report you can diff in CI.

hozus - strings health for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

It is easy to assume this is solved. It is not: dotted keys and table headers can define the same table in conflicting ways, while inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hozus sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
hozus [note] table #1: dotted keys and table headers can define the same table in c
hozus [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
hozus [repair] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
hozus [repair] table #4: a table cannot be defined twice, even with the same keys
hozus [repair] table #5: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
