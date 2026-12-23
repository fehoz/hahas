# junon

junon finds LFS pointer files whose objects are missing from the local store or were never uploaded.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
The pointer commits and pushes while the content stays on one machine, so others get a download error or a tiny text file instead of the asset. It follows pushes from tools that skip hooks. The history looks complete, until somebody builds from a fresh clone.

## How it decides
It reads pointer object ids in range and checks for each object locally and in the upload log; each missing object is listed once with one path.

## Example
Input with the mistake:
```
version https://git-lfs.github.com/spec/v1
oid sha256:4d7a
size 1048576
```
The finding that `junon --range origin/main..HEAD .` prints:
```
assets/a.bin:2  LFS object 4d7a is not present
```

## Fix
Run git lfs push --all to the remote from a machine that has the file.

## Usage
```sh
junon --range origin/main..HEAD .
junon --all .
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--range REV` | commits to verify |
| `--all` | verify every pointer in history |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: junon
  run: junon --range origin/main..HEAD .
```

## Limits
Without contacting the server it can only judge local presence. Object contents are not re-hashed.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
