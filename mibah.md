# mibah

mibah checks for branches and tags that share a name and make revision arguments ambiguous.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Commands resolve the tag first in many cases, so a checkout, diff or release script operates on the wrong commit after a warning that scripts discard. The clash arises when a release branch is named like its tag, and the wrong code may be shipped without anyone noticing.

## How it decides
It compares short names across local and remote branches and tags; both full and abbreviated forms are compared.

## Example
Input with the mistake:
```
git branch --list v3
git tag --list v3
```
The finding that `mibah .` prints:
```
refs/tags/v3:1  tag v3 has the same name as a branch
```

## Fix
Rename the branch or tag and use full ref names in scripts. Delete the remote copy of the old name as well.

## Usage
```sh
mibah .
mibah --include-remotes .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--include-remotes` | compare remote tracking branches too |
| `--format json` | emit findings as JSON lines |
| `--ignore NAME` | accept a known pair |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: mibah
  run: mibah .
```

## Limits
Refs on remotes not yet fetched are unknown. Abbreviated commit ids that match names are not considered.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
