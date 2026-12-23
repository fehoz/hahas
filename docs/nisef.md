# nisef

nisef audits repositories for annotated tags missing on releases where only lightweight tags exist.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Lightweight tags carry no tagger, date or message and are ignored by git describe by default and not sent by push --follow-tags. Versions reported by builds become wrong. Both kinds look the same in a tag list, so the difference is found only when versions look wrong.

## How it decides
It lists version-like tags and reports those that point directly to a commit; pre-release suffixes are treated as part of the version.

## Example
Input with the mistake:
```
git cat-file -t v2.1.0
commit
```
The finding that `nisef .` prints:
```
v2.1.0:1  release tag is lightweight
```

## Fix
Create release tags with git tag -a or -s. Push tags explicitly or with the follow option.

## Usage
```sh
nisef .
nisef --pattern 'v*' .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--pattern GLOB` | tags treated as releases |
| `--require-signed` | demand signed tags |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: nisef
  run: nisef .
```

## Limits
Moving an already published tag can confuse consumers, so old ones may be best left alone. Signature trust is not verified.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
