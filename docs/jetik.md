# jetik

jetik checks for `fixup!` and `squash!` commits that reach a protected branch.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
These markers ask for an interactive rebase to fold them into an earlier commit, and merging them leaves half steps in history where some commits do not build. They appear when the rebase is forgotten. The pull request diff looks finished, leaving reviewers of the final log confused about intent.

## How it decides
It reports commits in the range whose subject starts with a fixup, squash or amend marker; revert commits are not treated as markers.

## Example
Input with the mistake:
```
git log --oneline
9be01d4 fixup! Add parser
```
The finding that `jetik --range main..feature .` prints:
```
9be01d4:1  unsquashed fixup commit
```

## Fix
Run git rebase with --autosquash before merging. Block the merge until the range is clean.

## Usage
```sh
jetik --range main..feature .
jetik --branch release .
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--range REV` | commits to examine |
| `--branch NAME` | protected branch to compare against |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: jetik
  run: jetik --range main..feature .
```

## Limits
Markers that were reworded are not recognised. It does not test whether each commit builds.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
