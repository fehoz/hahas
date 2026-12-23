# pubuv

pubuv checks scripts that run `git push --force` without `--force-with-lease`.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
A plain forced push overwrites commits that others added since the last fetch, and their work disappears from the branch. Automation does this without anyone watching. The script works well while only one person pushes, often without anyone realising until much later.

## How it decides
It scans tracked scripts and aliases for forced pushes, including plus prefixed refspecs; aliases defined in tracked configuration are expanded.

## Example
Input with the mistake:
```
git push --force origin "$BRANCH"
```
The finding that `pubuv scripts/` prints:
```
publish.sh:1:10  force push can discard others' commits
```

## Fix
Use --force-with-lease, ideally with an expected object id. A rejected push then prompts you to fetch first.

## Usage
```sh
pubuv scripts/
pubuv --protect main,release .
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--protect LIST` | branches where any force is an error |
| `--strict` | require an explicit lease value |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: pubuv
  run: pubuv scripts/
```

## Limits
A background fetch can weaken a bare lease. Commands typed interactively are not covered.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
