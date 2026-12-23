# cenoh

cenoh checks for directories committed as embedded repositories by accident.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Adding a folder that contains its own .git records only a commit pointer, so the files never enter the outer repository. Clones show an empty directory. The add command prints a hint that is easy to ignore, and collaborators cannot recover the content from the history.

## How it decides
It finds gitlinks with no submodule configuration whose working directory holds a repository; the finding names the folder and the recorded commit.

## Example
Input with the mistake:
```
git add third_party/widget
# third_party/widget/.git exists
```
The finding that `cenoh .` prints:
```
third_party/widget:1  folder was added as an embedded repository
```

## Fix
Remove the gitlink, then vendor the files or register a real submodule. Tell collaborators to pull and confirm the files appear.

## Usage
```sh
cenoh .
cenoh --strict .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report ignored nested repositories |
| `--format json` | emit findings as JSON lines |
| `--ignore PATH` | skip a path |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: cenoh
  run: cenoh .
```

## Limits
On a fresh clone the nested directory is gone, so only the gitlink remains as evidence. Worktrees are excluded.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
