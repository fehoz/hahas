# zarus

zarus lints `.lfsconfig` and attribute rules where LFS-tracked patterns have files stored as ordinary blobs.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
A file added before the tracking rule, or by a client without the LFS filter, stays in normal history at full size. The repository grows although the team believes large files are handled. The working copy looks identical either way, even though the team believes large files are handled.

## How it decides
It matches tracked paths against filter=lfs attributes and checks that each blob is a pointer file; pointer format is recognised by its version line.

## Example
Input with the mistake:
```
*.psd filter=lfs diff=lfs merge=lfs -text
# art.psd blob is 40 MB of image data
```
The finding that `zarus .` prints:
```
art.psd:1  matched by an LFS rule but stored as a regular blob
```

## Fix
Renormalise the file so it is committed as a pointer. Verify with git lfs ls-files afterwards.

## Usage
```sh
zarus .
zarus --ref HEAD .
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--ref REV` | tree to inspect |
| `--history` | check all commits |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: zarus
  run: zarus .
```

## Limits
Existing history keeps the large blob until rewritten. Rules in global attributes are not seen.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
