# haruc

haruc lints `.gitignore` files containing Windows-style backslash path separators.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Patterns use forward slashes, and a backslash escapes the next character, so `logs\debug` matches a file called logsdebug. The intended files remain visible to add. The pattern looks right to someone on Windows, so the rule silently fails for everyone on the team.

## How it decides
It reports backslashes followed by ordinary characters in pattern lines; character class brackets are left out of the judgement.

## Example
Input with the mistake:
```
bin\\Debug\\
obj\\
```
The finding that `haruc .gitignore` prints:
```
.gitignore:1:4  backslash does not separate directories
```

## Fix
Write patterns with forward slashes. Then confirm with git check-ignore on a sample file.

## Usage
```sh
haruc .gitignore
haruc --strict .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also check .gitattributes patterns |
| `--fix-preview` | show the slashed pattern |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: haruc
  run: haruc .gitignore
```

## Limits
Deliberate escapes of special characters are allowed. Patterns in global ignore files are not read.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
