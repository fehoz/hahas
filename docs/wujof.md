# wujof

wujof audits `.gitattributes` for `export-ignore` rules that omit files needed to build from a release archive.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Source archives made by git archive skip these paths, so a downloaded release fails to build although the repository works. Packagers hit it after publication. Developers never build from the archive themselves, because the release has already been announced by then.

## How it decides
It matches export-ignore patterns against files referenced by build manifests; negated patterns are honoured when matching.

## Example
Input with the mistake:
```
tests/ export-ignore
build.py export-ignore
```
The finding that `wujof .` prints:
```
.gitattributes:2:1  build.py is required by the build but excluded from archives
```

## Fix
Remove the attribute from files the build reads. Build once from an exported archive to confirm.

## Usage
```sh
wujof .
wujof --ref v1.0.0 .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--ref REV` | revision whose archive is modelled |
| `--required LIST` | paths that must be exported |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: wujof
  run: wujof .
```

## Limits
Dependencies discovered only at build time are not known. It does not run a build of the archive.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
