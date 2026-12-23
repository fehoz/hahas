# cogeh

cogeh checks tracked path names that Windows cannot create, such as `aux.txt`, names with colons or trailing spaces.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Checkout fails for Windows contributors with an invalid path error and leaves the working tree incomplete. The files are perfectly legal on the system that created them. Nobody on the team notices until a new platform joins, at which point renaming needs care and coordination.

## How it decides
It tests each path component against reserved device names, forbidden characters and trailing dot or space rules; components are compared without regard to letter case.

## Example
Input with the mistake:
```
docs/aux.md
logs/12:00.txt
```
The finding that `cogeh .` prints:
```
docs/aux.md:1  aux is a reserved device name on Windows
```

## Fix
Rename the files to portable names. Add a server side rule to stop recurrence.

## Usage
```sh
cogeh .
cogeh --max-path 260 .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--max-path N` | also report paths longer than this |
| `--ref REV` | tree to inspect |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: cogeh
  run: cogeh .
```

## Limits
Long path support depends on local settings. Case collisions are a separate matter.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
