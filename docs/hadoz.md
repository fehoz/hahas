# hadoz

hadoz checks `pre-commit` hooks that run checks against the working tree instead of the staged content.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Unstaged edits can make a broken commit pass or a good one fail. The problem appears when someone stages part of a file. The hook's output looks authoritative, so a clean result does not prove the commit is sound.

## How it decides
It reports hook scripts that call linters or tests on paths without stashing unstaged changes or reading blobs from the index; calls through wrapper functions in the same file are followed.

## Example
Input with the mistake:
```
#!/bin/sh
ruff check .
```
The finding that `hadoz .githooks/pre-commit` prints:
```
pre-commit:2:1  hook checks working files, not the staged snapshot
```

## Fix
Export the index to a temporary directory or stash unstaged changes before checking. Restore the stashed changes even when a check fails.

## Usage
```sh
hadoz .githooks/pre-commit
hadoz --strict hooks/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report file lists not taken from diff --cached |
| `--commands LIST` | programs treated as checkers |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: hadoz
  run: hadoz .githooks/pre-commit
```

## Limits
Hook frameworks that already stash changes are not flagged. It does not run the hook to confirm behaviour.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
