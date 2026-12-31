# novim

novim exists because rdata grade on DNS records kept going wrong in our scripts.

novim - rdata grade for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

It is easy to assume this is solved. It is not: trailing dots make a name absolute; without one it may be completed with a search domain, while TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx novim sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
novim [pass] record #1: trailing dots make a name absolute; without one it may be co
novim [repair] record #2: TXT records longer than 255 bytes are split into several str
novim [repair] record #3: wildcard records do not match names that exist with other ty
novim [pass] record #4: a CNAME cannot coexist with other records at the same name
novim [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
novim [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
novim [repair] record #7: trailing dots make a name absolute; without one it may be co
novim [repair] record #8: TXT records longer than 255 bytes are split into several str
novim [note] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

novim only handles rdata grade for DNS records. Anything else is left to other tools.
