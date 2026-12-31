# mopod

I wrote mopod after the third time unescape listing in URLs broke a release; it is one Python file.

mopod - unescape listing for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m mopod sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
mopod [repair] URL #1: query parameter order is not significant to most servers but
mopod [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
mopod [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
mopod [note] URL #4: internationalized domain names are compared in punycode form
mopod [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
mopod [note] URL #6: percent-encoding is case-insensitive in hex digits but many 
mopod [repair] URL #7: query parameter order is not significant to most servers but
mopod [repair] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
mopod [repair] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

mopod only handles unescape listing for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
