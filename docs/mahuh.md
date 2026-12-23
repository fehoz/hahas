# mahuh

mahuh checks `.git-blame-ignore-revs` for ids that are abbreviated, unknown or not configured for use.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
The file needs full object names, and a short or stale id makes blame stop with an error for anyone who configured it. Reformatting commits rebased before merge leave stale ids behind. The list is rarely tested, so the person who added it seldom learns of the problem.

## How it decides
It verifies that every non-comment line is a full id of a commit reachable from the current branch; trailing comments on an id line are also reported.

## Example
Input with the mistake:
```
# reformat
1a2b3c4
```
The finding that `mahuh .` prints:
```
.git-blame-ignore-revs:2:1  abbreviated id, a full object name is required
```

## Fix
Record the full id of the commit as it exists on the main branch. Update the list after the merge rather than before.

## Usage
```sh
mahuh .
mahuh --file .git-blame-ignore-revs .
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--file PATH` | location of the list |
| `--strict` | require a comment above each id |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: mahuh
  run: mahuh .
```

## Limits
Whether a commit only reformats code is not verified. Users must still set blame.ignoreRevsFile.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
