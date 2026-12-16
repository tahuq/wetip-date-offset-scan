# wetip-date-offset-scan

A tiny Python checker: date offset scan for image metadata, readable in one sitting.

Date offset scan checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about date offset scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wetip-date-offset-scan/releases) and [wiki](https://github.com/tahuq/wetip-date-offset-scan/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/wetip-date-offset-scan
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m wetip-date-offset-scan sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: metadata can leak location and device details when images are shared; and separately, resizing tools often drop metadata silently.

## Checks

- EXIF date-times have no time zone unless the offset tags are present.
- EXIF orientation means stored pixels may be rotated relative to display.
- XMP and IPTC can hold conflicting values for the same field.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run

```
[WARN] wetip-date-offset-scan tag=1 metadata can leak location and device details when images ar
[WARN] wetip-date-offset-scan tag=2 resizing tools often drop metadata silently
[WARN] wetip-date-offset-scan tag=3 EXIF date-times have no time zone unless the offset tags are
[OK] wetip-date-offset-scan tag=4 EXIF orientation means stored pixels may be rotated relative
[WARN] wetip-date-offset-scan tag=5 XMP and IPTC can hold conflicting values for the same field
[OK] wetip-date-offset-scan tag=6 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] wetip-date-offset-scan tag=7 metadata can leak location and device details when images ar
[FIXABLE] wetip-date-offset-scan tag=8 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
