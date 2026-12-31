# xelej

xelej is a Python utility that inspects TOML files for timezone baseline issues and returns a precise exit code.

xelej - timezone baseline for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

Background. Dotted keys and table headers can define the same table in conflicting ways. On top of that, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m xelej sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
xelej [pass] table #1: dotted keys and table headers can define the same table in c
xelej [repair] table #2: integers are 64-bit, so larger values must be strings
xelej [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
xelej [repair] table #4: a table cannot be defined twice, even with the same keys
xelej [pass] table #5: local date-times carry no offset and are easy to misread as 
xelej [note] table #6: inline tables cannot span multiple lines in TOML 1.0
xelej [note] table #7: dotted keys and table headers can define the same table in c
xelej [repair] table #8: integers are 64-bit, so larger values must be strings
xelej [note] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xelej only handles timezone baseline for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
