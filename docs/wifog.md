# wifog

wifog finds `pre-push` hooks that ignore the refs supplied on standard input.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Such a hook checks the currently checked out branch even when another branch or tag is being pushed. Unverified commits reach the remote while the hook reports success. Ordinary pushes of the current branch hide the flaw, and the gap is discovered only after a bad push.

## How it decides
It inspects pre-push scripts for any reading of standard input before using revision ranges based on HEAD; use of read, cat or a stdin redirect counts.

## Example
Input with the mistake:
```
#!/bin/sh
git diff --name-only origin/main...HEAD | xargs lint
```
The finding that `wifog .githooks/pre-push` prints:
```
pre-push:2:1  hook uses HEAD and ignores the refs being pushed
```

## Fix
Read local ref, local sha, remote ref and remote sha from input and check those ranges.

## Usage
```sh
wifog .githooks/pre-push
wifog --strict hooks/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require handling of deleted branches |
| `--format json` | emit findings as JSON lines |
| `--ignore FILE` | skip a hook |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: wifog
  run: wifog .githooks/pre-push
```

## Limits
Hooks in compiled form are not analysed. Server side verification is outside its scope.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
