# sizim

sizim checks Dockerfiles for swarm findings problems and prints a short, stable report you can diff in CI.

sizim - swarm findings for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m sizim sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
sizim [note] instruction #1: ADD auto-extracts local tar archives while COPY does not
sizim [pass] instruction #2: each RUN line creates a layer, so cleanup in a later line do
sizim [pass] instruction #3: a .dockerignore file controls what reaches the build context
sizim [note] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
sizim [repair] instruction #5: build arguments declared before FROM are only visible to FRO
sizim [note] instruction #6: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

sizim only handles swarm findings for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
