# meguf

meguf checks for reverted commits that were later reintroduced by a merge without the revert being reverted.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Git considers the reverted commits already merged, so merging the branch again does not bring the changes back. A feature silently stays missing from the release. The merge succeeds without any conflict, and the missing feature is noticed only by users.

## How it decides
It finds revert commits on main whose originals are ancestors of a branch being merged again; both single and repeated reverts are tracked.

## Example
Input with the mistake:
```
git log --oneline main
abc Revert "Add payments"
```
The finding that `meguf --branch feature/pay .` prints:
```
abc:1  merging feature/pay again will not restore reverted changes
```

## Fix
Revert the revert first, or recreate the commits on a fresh branch. Confirm the expected files differ from main before merging.

## Usage
```sh
meguf --branch feature/pay .
meguf --range v1..main .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--branch NAME` | branch about to be merged |
| `--range REV` | history searched for reverts |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: meguf
  run: meguf --branch feature/pay .
```

## Limits
Reverts written by hand without the standard message are not recognised. Partial reverts need inspection.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
