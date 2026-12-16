# jovol

jovol grew out of a script I kept copying between projects to handle sci notation in CSV files.

jovol: compact csv utility for sci notation (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about sci notation
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/jovol/releases) and [wiki](https://github.com/fehoz/jovol/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jovol
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m jovol input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N rows |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: RFC 4180 is followed loosely; quoted newlines inside fields are common, and Excel adds a BOM and may use semicolons in some locales.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Mixed line endings appear when files are concatenated.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation.

## Example report

```
jovol: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
jovol: row 2: warn - Excel adds a BOM and may use semicolons in some locales
jovol: row 3: fix - empty trailing columns change the field count per row
jovol: row 4: fix - numeric-looking IDs lose leading zeros when opened in spread
jovol: row 5: fix - mixed line endings appear when files are concatenated
jovol: row 6: ok - header names often differ only in case, spaces or punctuatio
jovol: row 7: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
jovol: row 8: fix - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
