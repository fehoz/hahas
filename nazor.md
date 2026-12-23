# nazor

nazor audits `.gitmodules` entries and gitlinks that do not match each other.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
A gitlink without a module entry makes clone report that no URL was found, and a stale entry confuses tools. It happens when a submodule folder is added or removed by hand. The diff shows only one side of the change, so the inconsistency survives review and merges.

## How it decides
It compares mode 160000 entries in the tree with the paths declared in .gitmodules; both directions of mismatch are reported with the path.

## Example
Input with the mistake:
```
160000 commit a1b2c3 vendor/tool
# .gitmodules has no entry
```
The finding that `nazor .` prints:
```
vendor/tool:1  gitlink has no url in .gitmodules
```

## Fix
Add the submodule properly with git submodule add, or remove the gitlink. Commit the module file and the pointer together.

## Usage
```sh
nazor .
nazor --ref HEAD .
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--ref REV` | tree to inspect |
| `--strict` | also compare declared names with paths |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: nazor
  run: nazor .
```

## Limits
Nested submodules are checked only when initialised. Remote availability is not tested.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
