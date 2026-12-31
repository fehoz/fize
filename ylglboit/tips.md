# saxuj

I wrote saxuj after the third time tablehdr overview in TOML files broke a release; it is one Python file.

saxuj - tablehdr overview for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Running it

```sh
python -m saxuj sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed tables are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
saxuj [pass] table #1: local date-times carry no offset and are easy to misread as 
saxuj [note] table #2: dotted keys and table headers can define the same table in c
saxuj [repair] table #3: a table cannot be defined twice, even with the same keys
saxuj [repair] table #4: inline tables cannot span multiple lines in TOML 1.0
saxuj [repair] table #5: integers are 64-bit, so larger values must be strings
saxuj [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
saxuj [repair] table #7: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
