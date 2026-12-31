# relax

relax exists because colorway outline on color values kept going wrong in our scripts.

relax - colorway outline for color values, in Python


## Links

- [Releases](https://github.com/fehoz/fize/releases) and [wiki](https://github.com/fehoz/fize/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/fize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m relax sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, hex colors come in 3, 4, 6 and 8 digit forms.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
relax [note] color #1: named CSS colors differ slightly from X11 names with the sam
relax [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
relax [repair] color #3: alpha may be written as 0-1 or as a percentage
relax [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
relax [repair] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
relax [pass] color #6: sRGB values are gamma-encoded, so averaging them darkens the
relax [note] color #7: named CSS colors differ slightly from X11 names with the sam
relax [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
