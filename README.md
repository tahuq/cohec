# cohec

Use cohec when you want perm keep on archives to fail loudly in CI instead of quietly in production.

Perm keep checks for archives (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

What goes wrong in practice: the central directory at the end of a zip is the authoritative index; and separately, entries with ../ in the name can write outside the target directory (zip slip).

## Setup

```sh
pip install git+https://github.com/tahuq/cohec
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m cohec sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N entrys |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- A small archive can expand to a huge size (decompression bombs).
- Timestamps in zip have two-second resolution and no time zone.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.


## Not supported

No automatic repair of broken entrys; they are listed instead.

## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not. A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[WARN] cohec entry=1 the central directory at the end of a zip is the authoritati
[FIXABLE] cohec entry=2 entries with ../ in the name can write outside the target di
[OK] cohec entry=3 tar stores Unix permissions and owners that zip usually does
[OK] cohec entry=4 a small archive can expand to a huge size (decompression bom
[OK] cohec entry=5 timestamps in zip have two-second resolution and no time zon
[OK] cohec entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] cohec entry=7 the central directory at the end of a zip is the authoritati
[WARN] cohec entry=8 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- No release yet.
