# mamer

I wrote mamer after the third time cpus tally in Dockerfiles broke a release; it is one Python file.

mamer - cpus tally for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Running it

```sh
python -m mamer sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: each RUN line creates a layer, so cleanup in a later line does not shrink the image, while ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context.

## Sample output

```
mamer [repair] instruction #1: each RUN line creates a layer, so cleanup in a later line do
mamer [note] instruction #2: ADD auto-extracts local tar archives while COPY does not
mamer [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
mamer [pass] instruction #4: build arguments declared before FROM are only visible to FRO
mamer [repair] instruction #5: the latest tag is mutable and breaks reproducible builds
mamer [pass] instruction #6: a .dockerignore file controls what reaches the build context
mamer [note] instruction #7: each RUN line creates a layer, so cleanup in a later line do
mamer [note] instruction #8: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
