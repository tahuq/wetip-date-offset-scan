# Using wetip-date-offset-scan

This usage guide shows how to run wetip-date-offset-scan on image metadata, from a one-off date offset scan check to a step in a CI job.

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
