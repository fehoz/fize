# coxoh

coxoh exists because inf recap on TOML files kept going wrong in our scripts.

coxoh - inf recap for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

The short version: integers are 64-bit, so larger values must be strings. Also, a table cannot be defined twice, even with the same keys.

## Running it

```sh
python -m coxoh sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
coxoh [repair] table #1: integers are 64-bit, so larger values must be strings
coxoh [repair] table #2: a table cannot be defined twice, even with the same keys
coxoh [note] table #3: inline tables cannot span multiple lines in TOML 1.0
coxoh [pass] table #4: dotted keys and table headers can define the same table in c
coxoh [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
coxoh [pass] table #6: local date-times carry no offset and are easy to misread as 
coxoh [pass] table #7: integers are 64-bit, so larger values must be strings
coxoh [repair] table #8: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

coxoh only handles inf recap for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

coxoh only handles inf recap for TOML files. Anything else is left to other tools.
