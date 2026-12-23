# zocul

zocul finds file names stored with decomposed Unicode that collide with composed forms on macOS.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Two byte sequences that look identical can both be tracked, or a name can appear permanently modified or untracked after checkout. It depends on the platform that created the file. The difference is invisible in every listing, and attempts to fix it on one machine undo another.

## How it decides
It normalises each tracked path to composed form and reports non-normalised names and duplicates; both directory and file components are normalised.

## Example
Input with the mistake:
```
docs/cafe\u0301.md
docs/caf\u00e9.md
```
The finding that `zocul .` prints:
```
docs/caf\u00e9.md:1  two tracked names differ only in Unicode normalisation
```

## Fix
Keep one file, rename it to the composed form and commit. Set core.precomposeunicode consistently on macOS clones.

## Usage
```sh
zocul .
zocul --form NFC .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--form NAME` | expected normalisation form |
| `--strict` | report any non-ASCII name |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: zocul
  run: zocul .
```

## Limits
The core.precomposeunicode setting changes local behaviour and is not read. File contents are not examined.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
