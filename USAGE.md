# rebaz usage

Lint-style branch stale checks for Git repositories, implemented in Python with zero dependencies.

```sh
python -m rebaz sample.git
```

From code:

```python
from main import run

code = run(["--stop", "sample.git"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N refs |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
