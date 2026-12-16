# vuriv

This repository holds vuriv, a dependency-free Python helper that makes fk check on SQL statements predictable.

vuriv: compact sql utility for fk check (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about fk check
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/vuriv/releases) and [wiki](https://github.com/fehoz/vuriv/wiki)

## Usage

```sh
python -m vuriv input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, comments can hide parts of a statement from naive splitters. Second, keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/vuriv
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- String literals may contain semicolons.
- A trailing semicolon is optional in some clients and required in others.
- NULL comparisons need IS NULL, not =.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
vuriv: statement 1: fix - comments can hide parts of a statement from naive splitters
vuriv: statement 2: warn - keywords are case-insensitive but identifiers may not be
vuriv: statement 3: ok - string literals may contain semicolons
vuriv: statement 4: fix - a trailing semicolon is optional in some clients and require
vuriv: statement 5: fix - NULL comparisons need IS NULL, not =
vuriv: statement 6: ok - identifier quoting differs between dialects (double quotes, 
vuriv: statement 7: ok - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
