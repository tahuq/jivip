# jivip

Lint-style gps strip scan checks for image metadata, implemented in Python with zero dependencies.

Gps strip scan checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about gps strip scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/jivip/releases) and [wiki](https://github.com/tahuq/jivip/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/jivip
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m jivip sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 4 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tags |

## The problem

Edge cases drive this project. Example one: EXIF date-times have no time zone unless the offset tags are present. Example two: metadata can leak location and device details when images are shared.

## Checks

- Resizing tools often drop metadata silently.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- XMP and IPTC can hold conflicting values for the same field.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[WARN] jivip tag=1 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] jivip tag=2 metadata can leak location and device details when images ar
[FIXABLE] jivip tag=3 resizing tools often drop metadata silently
[WARN] jivip tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] jivip tag=5 XMP and IPTC can hold conflicting values for the same field
[OK] jivip tag=6 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] jivip tag=7 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
