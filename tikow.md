# tikow

tikow checks whether personal editor and operating system files are tracked, such as `.DS_Store`, swap files or `Thumbs.db`.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
These files change for reasons unrelated to the project, causing noisy diffs and merge conflicts, and some reveal local paths or directory listings. They slip in through a broad add command. Reviewers scroll past binary entries, although nobody intends to review them.

## How it decides
It lists tracked paths and compares names with a catalogue of editor and system artefacts; matching covers any depth below the repository root.

## Example
Input with the mistake:
```
git ls-files
.DS_Store
src/.main.py.swp
```
The finding that `tikow .` prints:
```
src/.main.py.swp:1  editor swap file is tracked
```

## Fix
Remove the files from the index with git rm --cached and ignore them. Set a global ignore file for personal tooling too.

## Usage
```sh
tikow .
tikow --allow .vscode/settings.json .
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--allow PATH` | shared editor settings to keep |
| `--strict` | include IDE project folders |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: tikow
  run: tikow .
```

## Limits
Only names in the catalogue are recognised. Their presence in older commits is not reported.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
