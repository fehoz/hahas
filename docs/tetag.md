# tetag

tetag checks `.gitmodules` for submodule URLs using SSH or local paths that other users and build servers cannot fetch.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Cloning with submodules fails for anyone without the same key or directory, while the author's machine keeps working. The failure shows up in a fresh pipeline or a new contributor's first hour. The URL was copied from a personal remote, and the error message points at authentication rather than the file.

## How it decides
It reads each url value and classifies the scheme, flagging scp-like syntax, ssh and absolute file paths; relative URLs are resolved against the parent and accepted.

## Example
Input with the mistake:
```
[submodule "lib"]
  path = lib
  url = git@git.example.com:team/lib.git
```
The finding that `tetag .gitmodules` prints:
```
.gitmodules:3:3  submodule lib requires SSH access
```

## Fix
Use an HTTPS or relative URL. Run git submodule sync in existing clones afterwards.

## Usage
```sh
tetag .gitmodules
tetag --allow-ssh .
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--allow-ssh` | accept SSH for private teams |
| `--strict` | require relative URLs for same host modules |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: tetag
  run: tetag .gitmodules
```

## Limits
Access rights are not tested. URL rewrites in users' configuration can make SSH addresses work.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
