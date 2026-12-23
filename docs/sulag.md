# sulag

sulag lints commit subjects that are placeholders such as "wip", "fix" or "asdf" on the main branch.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
History stops explaining why code changed, which slows debugging and makes reverts risky. The messages slip in when work in progress is merged without squashing. Reviewers judge the diff and ignore the commit list, so later readers must open every diff to learn anything.

## How it decides
It compares the trimmed subject of each commit in range with a word list and minimum length; matching ignores case and trailing punctuation.

## Example
Input with the mistake:
```
git log --oneline
3f2a9c1 wip
```
The finding that `sulag --range origin/main..HEAD .` prints:
```
3f2a9c1:1  subject "wip" does not describe the change
```

## Fix
Reword or squash the commits before merging. State what changed and why in the new message.

## Usage
```sh
sulag --range origin/main..HEAD .
sulag --min-words 3 .
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--range REV` | commits to examine |
| `--min-words N` | shortest accepted subject |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: sulag
  run: sulag --range origin/main..HEAD .
```

## Limits
It cannot judge whether a long message is accurate. Merge commits are skipped by default.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
