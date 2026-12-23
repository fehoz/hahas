# labuj

labuj detects long-lived local or remote branches already merged into the main branch.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Stale names clutter listings, invite new work on an outdated base and hide which branches are active. They pile up where merging does not delete the source. Nobody owns cleaning them, and newcomers cannot tell which ones still matter.

## How it decides
It lists branches whose tip is reachable from the main branch and is older than the limit; the current branch and protected names are excluded.

## Example
Input with the mistake:
```
git branch -r --merged main
  origin/feature/login
```
The finding that `labuj --older-than 30d .` prints:
```
origin/feature/login:1  merged and untouched for 90 days
```

## Fix
Delete the branch after confirming that nobody still needs it. Schedule this review so the list stays short.

## Usage
```sh
labuj --older-than 30d .
labuj --main trunk .
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--older-than AGE` | minimum age to report |
| `--main NAME` | branch used as reference |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: labuj
  run: labuj --older-than 30d .
```

## Limits
Squash merged branches are not reachable from main and are missed. It only reports and never deletes.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
