# suwuw

suwuw detects `git clean -fdx` or `reset --hard` in scripts that may run in a developer's working copy.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
These commands erase untracked files, local configuration and uncommitted work without any prompt. A helper written for a build server is later run by hand. The name of the script suggests harmless preparation, destroying hours of work that cannot be recovered from Git.

## How it decides
It reports destructive Git commands not guarded by a check for a continuous integration environment or a confirmation; both long and short option spellings are matched.

## Example
Input with the mistake:
```
git reset --hard
git clean -fdx
```
The finding that `suwuw tools/` prints:
```
build.sh:2:1  clean -fdx deletes untracked and ignored files
```

## Fix
Guard the commands behind an explicit confirmation or run them only in disposable checkouts. Print what would be removed with a dry run first.

## Usage
```sh
suwuw tools/
suwuw --guard-var CI build.sh
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--guard-var NAME` | variable that marks a safe environment |
| `--strict` | include checkout -- and restore |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: suwuw
  run: suwuw tools/
```

## Limits
Guards written in unusual ways may not be recognised. Aliases defined outside the repository are unseen.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
