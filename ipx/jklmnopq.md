# jecot

jecot is a TypeScript utility that inspects DNS records for tlsa breakdown issues and returns a precise exit code.

jecot - tlsa breakdown for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

It is easy to assume this is solved. It is not: TXT records longer than 255 bytes are split into several strings, while trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx jecot sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name.

## Sample output

```
jecot [repair] record #1: TXT records longer than 255 bytes are split into several str
jecot [note] record #2: trailing dots make a name absolute; without one it may be co
jecot [note] record #3: wildcard records do not match names that exist with other ty
jecot [repair] record #4: TTLs are cached by resolvers, so lowering one takes effect o
jecot [note] record #5: SPF allows at most 10 DNS lookups during evaluation
jecot [repair] record #6: a CNAME cannot coexist with other records at the same name
jecot [repair] record #7: TXT records longer than 255 bytes are split into several str
jecot [repair] record #8: trailing dots make a name absolute; without one it may be co
jecot [repair] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
