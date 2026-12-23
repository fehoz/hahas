# gocok

gocok detects tracked symbolic links that point outside the repository or to absolute paths.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
The link is broken on other machines, and tools that follow it may read or overwrite files elsewhere on the system. It usually comes from a convenience link on one developer's computer. The listing shows only the link name, so the risk is invisible during review.

## How it decides
It reads blobs with mode 120000 and resolves each target relative to the link location; targets that leave the tree through parent parts count.

## Example
Input with the mistake:
```
120000 config/local -> /home/dev/secrets
```
The finding that `gocok .` prints:
```
config/local:1  symlink points to an absolute path outside the tree
```

## Fix
Replace the link with a relative one inside the repository or with a setup step.

## Usage
```sh
gocok .
gocok --ref main .
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--ref REV` | tree to inspect |
| `--strict` | also report dangling relative links |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: gocok
  run: gocok .
```

## Limits
Chains through ignored directories are only partly resolved. Platforms without symlink support check the link out as text.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
