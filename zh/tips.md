# xidag

xidag is a Python utility that inspects TLS certificates for thumbprint quota issues and returns a precise exit code.

xidag - thumbprint quota for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xidag sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. PEM bundles can hold certificates in any order, but servers expect leaf first. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
xidag [pass] certificate #1: PEM bundles can hold certificates in any order, but servers 
xidag [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
xidag [note] certificate #3: intermediate certificates must be sent by the server; client
xidag [note] certificate #4: public certificate lifetimes are capped and keep getting sho
xidag [repair] certificate #5: wildcards cover exactly one label, not sub-subdomains
xidag [pass] certificate #6: clock skew on a client makes a fresh certificate look not-ye
xidag [repair] certificate #7: PEM bundles can hold certificates in any order, but servers 
xidag [pass] certificate #8: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
