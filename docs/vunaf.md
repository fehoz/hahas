# vunaf

vunaf lints feature branches containing merge commits from the main branch in projects that require linear history.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Repeated back merges tangle the graph, make bisecting harder and are rejected by servers that demand linear history at the last moment. They come from pulling with default settings. The diff against main looks clean, leaving the author to redo the branch under time pressure.

## How it decides
It lists merge commits between the merge base and the branch tip; merges among feature commits are also listed.

## Example
Input with the mistake:
```
git log --merges origin/main..HEAD
e45 Merge branch 'main' into feature
```
The finding that `vunaf --base origin/main .` prints:
```
e45:1  merge from main inside a feature branch
```

## Fix
Rebase the branch onto main and set pull.rebase for the future. Push the result with a lease after rebasing.

## Usage
```sh
vunaf --base origin/main .
vunaf --allow 1 .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--base REV` | branch the work started from |
| `--allow N` | merges tolerated |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: vunaf
  run: vunaf --base origin/main .
```

## Limits
Some teams prefer merging and should disable the check. Rebasing shared branches needs coordination.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
