# fopih

fopih checks YAML documents for dash overview problems and prints a short, stable report you can diff in CI.

fopih - dash overview for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

It is easy to assume this is solved. It is not: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1, while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx fopih sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:fehoz/fize
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
fopih [note] document #1: the Norway problem: unquoted NO, off and y become booleans u
fopih [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
fopih [repair] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
fopih [repair] document #4: tabs are not allowed for indentation, only spaces
fopih [note] document #5: a document can hold several streams separated by ---
fopih [pass] document #6: anchors and aliases can expand exponentially (the billion la
fopih [note] document #7: the Norway problem: unquoted NO, off and y become booleans u
fopih [note] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
fopih [repair] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fopih only handles dash overview for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
