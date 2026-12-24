# rebaz

Lint-style branch stale checks for Git repositories, implemented in Python with zero dependencies.

Branch stale checks for Git repositories (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Shallow clones hide history that age checks depend on. That alone justifies a check. Add the fact that branch names can contain slashes, which look like paths.

## Setup

```sh
pip install git+https://github.com/tahuq/rebaz
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## Checks

- Merged branches are not always deleted on the remote.
- Tags can be lightweight or annotated, with different metadata.
- Commit dates and author dates differ after a rebase.
- Default branch names vary between main, master and others.

## Common questions

**Large inputs?**
It reads refs incrementally, so memory use stays low.

**Does it touch the original Git repositories?**
Never. Fixes, if requested, go to a new file.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest ref that shows the problem.

## Reference

Shallow clones hide history that age checks depend on. Branch names can contain slashes, which look like paths. Merged branches are not always deleted on the remote. Tags can be lightweight or annotated, with different metadata. Commit dates and author dates differ after a rebase. Default branch names vary between main, master and others.

## Example run

```
[FIXABLE] rebaz ref=1 shallow clones hide history that age checks depend on
[WARN] rebaz ref=2 branch names can contain slashes, which look like paths
[OK] rebaz ref=3 merged branches are not always deleted on the remote
[OK] rebaz ref=4 tags can be lightweight or annotated, with different metadat
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- No release yet.
