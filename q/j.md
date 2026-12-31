# futiv

I wrote futiv after the third time sysctl overview in Dockerfiles broke a release; it is one Python file.

futiv - sysctl overview for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m futiv sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
futiv [pass] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
futiv [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
futiv [pass] instruction #3: a .dockerignore file controls what reaches the build context
futiv [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
futiv [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
futiv [pass] instruction #6: build arguments declared before FROM are only visible to FRO
futiv [note] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
futiv [repair] instruction #8: the latest tag is mutable and breaks reproducible builds
futiv [pass] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
