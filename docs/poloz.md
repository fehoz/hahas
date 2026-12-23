# poloz

poloz detects commits authored with placeholder or machine-local email addresses.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Addresses such as user@laptop.local or you@example.com cannot be matched to a person, so attribution, signing and contribution rules fail. They come from unconfigured machines and containers. The commit looks normal in a short log, and fixing it later means rewriting published history.

## How it decides
It inspects author and committer addresses for missing domains, local suffixes and documentation examples; reserved noreply forms offered by hosting services are accepted.

## Example
Input with the mistake:
```
Author: root <root@devbox.localdomain>
```
The finding that `poloz --range HEAD~50..HEAD .` prints:
```
1c8d0aa:1  author email uses a machine local domain
```

## Fix
Configure user.email and amend the commits before they are shared. A server side rule can prevent recurrence.

## Usage
```sh
poloz --range HEAD~50..HEAD .
poloz --allow-domain example.org .
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--allow-domain DOMAIN` | accepted domains |
| `--require-domain DOMAIN` | only this domain may appear |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: poloz
  run: poloz --range HEAD~50..HEAD .
```

## Limits
It cannot confirm that a real looking address belongs to anyone. Rewriting published commits is left to the team.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
