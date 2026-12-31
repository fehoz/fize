# hirag

I wrote hirag after the third time resolver scorecard in DNS records broke a release; it is one TypeScript file.

hirag - resolver scorecard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

It is easy to assume this is solved. It is not: TXT records longer than 255 bytes are split into several strings, while a CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hirag sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types.

## Sample output

```
hirag [note] record #1: TXT records longer than 255 bytes are split into several str
hirag [pass] record #2: a CNAME cannot coexist with other records at the same name
hirag [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
hirag [note] record #4: SPF allows at most 10 DNS lookups during evaluation
hirag [note] record #5: trailing dots make a name absolute; without one it may be co
hirag [pass] record #6: wildcard records do not match names that exist with other ty
hirag [repair] record #7: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
