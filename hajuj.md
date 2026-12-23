# hajuj

hajuj finds `.mailmap` entries that are malformed or map addresses that never occur in history.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
A broken mapping leaves one person listed as several contributors in shortlog and blame summaries. Credit and ownership reports are wrong. The file is edited rarely and nobody verifies its effect, sometimes for years before anyone questions the numbers.

## How it decides
It parses every mapping form and compares the old names and addresses with those present in the log; comment lines and blank lines are skipped.

## Example
Input with the mistake:
```
Jane Doe <jane@example.com> jane@old.example.com
```
The finding that `hajuj .mailmap` prints:
```
.mailmap:1:29  old address is missing angle brackets
```

## Fix
Write both addresses in angle brackets using the documented order. Run git shortlog afterwards to confirm the grouping.

## Usage
```sh
hajuj .mailmap
hajuj --strict .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report unmapped duplicate names |
| `--range REV` | history used for matching |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: hajuj
  run: hajuj .mailmap
```

## Limits
It cannot decide that two identities are the same person. Mappings for future commits appear unused.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
