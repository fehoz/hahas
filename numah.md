# numah

numah checks `.gitattributes` patterns ending in a slash, which never apply text or diff attributes to the files inside.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Unlike ignore files, attribute files do not treat a directory pattern as covering its contents. Line ending, diff or large file rules written this way simply do nothing, and files are committed untreated. The syntax works in .gitignore, so both authors and reviewers expect the same behaviour here.

## How it decides
It reads each attribute line and reports patterns with a trailing slash. Lines that only set export attributes are skipped, since archive creation does consider directory entries.

## Example
Input with the mistake:
```
docs/ text eol=lf
assets/ binary
```
The finding that `numah .` prints:
```
.gitattributes:1:1  docs/ does not match any file inside the directory
```

## Fix
Write the pattern as docs/** so that it matches every file below the folder. Confirm with git check-attr on one file.

## Usage
```sh
numah .
numah --strict .gitattributes
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report export attributes on directory patterns |
| `--fix-preview` | show the rewritten pattern |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: numah
  run: numah .
```

## Limits
Attributes set in global or repository local files are not read. It does not judge whether the chosen attribute suits the files that would then match.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
