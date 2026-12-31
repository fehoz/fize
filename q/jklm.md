# tarim

tarim checks URLs for wss baseline problems and prints a short, stable report you can diff in CI.

tarim - wss baseline for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tarim sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
tarim [pass] URL #1: query parameter order is not significant to most servers but
tarim [note] URL #2: default ports (80, 443) are usually dropped in canonical for
tarim [note] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
tarim [repair] URL #4: internationalized domain names are compared in punycode form
tarim [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
tarim [repair] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
tarim [pass] URL #7: query parameter order is not significant to most servers but
tarim [note] URL #8: default ports (80, 443) are usually dropped in canonical for
tarim [note] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
