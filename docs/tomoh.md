# tomoh

tomoh audits tracked build artefacts and dependency folders such as `node_modules`, `__pycache__` or `target`.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Generated content bloats every clone, conflicts on each merge and can override what a fresh build would produce. It usually arrives in an early commit before an ignore file exists. Later contributors assume it is meant to be there, and history stays large even after the files are removed.

## How it decides
It scans tracked paths for directories and extensions that build tools generate and reports their total size; totals are grouped by the top folder that matched.

## Example
Input with the mistake:
```
git ls-files
web/node_modules/left/index.js
```
The finding that `tomoh .` prints:
```
web/node_modules:1  dependency directory is committed
```

## Fix
Untrack the directory, add it to .gitignore and let the build restore it. Rewriting old history is a separate decision for the team.

## Usage
```sh
tomoh .
tomoh --min-size 1M .
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--min-size SIZE` | ignore very small matches |
| `--allow PATH` | vendored folders kept on purpose |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: tomoh
  run: tomoh .
```

## Limits
Some ecosystems commit vendored dependencies by design. It does not compare artefacts with what a build would produce.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
