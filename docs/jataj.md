# jataj

jataj checks ignore files for lines with unescaped trailing spaces or a leading byte order mark that alter matching.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Editors add invisible bytes that change the first pattern or confuse later tools comparing names. A rule then seems to be ignored for no reason. The file looks identical in most viewers, and hunting for the cause wastes surprising amounts of time.

## How it decides
It reads raw bytes and reports a BOM, escaped trailing blanks and tab characters inside patterns; both ignore files and info exclude files are read.

## Example
Input with the mistake:
```
.env\\ 
secrets/
```
The finding that `jataj .` prints:
```
.gitignore:1:5  escaped trailing space makes the pattern match ".env " only
```

## Fix
Delete the invisible characters and save the file without a byte order mark. Configure the editor to avoid adding the bytes again.

## Usage
```sh
jataj .
jataj --show-bytes .gitignore
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--show-bytes` | print offending bytes as escapes |
| `--format json` | emit findings as JSON lines |
| `--strict` | report any trailing whitespace |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: jataj
  run: jataj .
```

## Limits
Git strips plain trailing spaces itself, so those are warnings only in strict mode. Encodings other than UTF-8 are not handled.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
