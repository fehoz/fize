# koqor

koqor exists because ehlohost hygiene on email addresses and headers kept going wrong in our scripts.

koqor - ehlohost hygiene for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, header lines must be folded under 998 characters.

## Running it

```sh
python -m koqor sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted.

## Sample output

```
koqor [note] address #1: internationalized addresses need SMTPUTF8 support end to end
koqor [pass] address #2: header lines must be folded under 998 characters
koqor [repair] address #3: a valid syntax says nothing about whether the mailbox exists
koqor [pass] address #4: plus addressing (user+tag) is supported by many providers bu
koqor [note] address #5: the local part is case-sensitive by spec but almost never in
koqor [pass] address #6: display names with commas must be quoted
koqor [note] address #7: internationalized addresses need SMTPUTF8 support end to end
koqor [note] address #8: header lines must be folded under 998 characters
koqor [note] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

koqor only handles ehlohost hygiene for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
