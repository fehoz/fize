# gomen

I wrote gomen after the third time keypath checkup in TOML files broke a release; it is one Python file.

gomen - keypath checkup for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Running it

```sh
python -m gomen sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: inline tables cannot span multiple lines in TOML 1.0, while dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
gomen [pass] table #1: inline tables cannot span multiple lines in TOML 1.0
gomen [repair] table #2: dotted keys and table headers can define the same table in c
gomen [pass] table #3: integers are 64-bit, so larger values must be strings
gomen [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
gomen [note] table #5: a table cannot be defined twice, even with the same keys
gomen [pass] table #6: local date-times carry no offset and are easy to misread as 
gomen [repair] table #7: inline tables cannot span multiple lines in TOML 1.0
gomen [repair] table #8: dotted keys and table headers can define the same table in c
gomen [repair] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
