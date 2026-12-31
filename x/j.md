# gavas

gavas exists because slim quota on Dockerfiles kept going wrong in our scripts.

gavas - slim quota for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, a .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gavas sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
gavas [repair] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
gavas [repair] instruction #2: a .dockerignore file controls what reaches the build context
gavas [repair] instruction #3: build arguments declared before FROM are only visible to FRO
gavas [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
gavas [repair] instruction #5: ADD auto-extracts local tar archives while COPY does not
gavas [note] instruction #6: the latest tag is mutable and breaks reproducible builds
gavas [pass] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
