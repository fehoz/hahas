# hazut

hazut finds `.gitignore` negation patterns that cannot work because a parent directory is already excluded.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Git does not descend into an ignored directory, so a later `!logs/keep.txt` has no effect. The file never appears in status and is missing from fresh clones. The exception line reads as if it obviously applies, and the failure surfaces only on a clean machine.

## How it decides
It evaluates each negated pattern against earlier exclusions of its ancestor directories across all ignore files; the finding names both the exclusion and the ineffective negation.

## Example
Input with the mistake:
```
logs/
!logs/keep.txt
```
The finding that `hazut .gitignore` prints:
```
.gitignore:2:1  cannot re-include logs/keep.txt while logs/ is excluded
```

## Fix
Ignore the directory contents with logs/* and then negate the wanted file. Verify with git check-ignore using the verbose option.

## Usage
```sh
hazut .gitignore
hazut --strict .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report negations that match no file |
| `--explain` | show which line excludes the parent |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: hazut
  run: hazut .gitignore
```

## Limits
Global excludes on a developer's machine are not considered. Files already tracked stay tracked regardless.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
