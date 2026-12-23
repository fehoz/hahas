# peboh

peboh detects hooks placed in `.git/hooks` or a shared folder that are never enabled for other clones.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Files under the Git directory are not versioned, and a tracked hooks folder does nothing until core.hooksPath or an installer points at it. Teams believe checks run for everyone. Bad commits arrive from machines where nothing was set up, and protection that was assumed simply does not exist.

## How it decides
It looks for a tracked hooks directory and verifies that a documented setup step sets the path or installs the hooks; package scripts that install hooks count as setup.

## Example
Input with the mistake:
```
.githooks/pre-commit
# no setup script sets core.hooksPath
```
The finding that `peboh .` prints:
```
.githooks/pre-commit:1  hook folder is tracked but never activated
```

## Fix
Add a setup step that runs git config core.hooksPath .githooks and enforce the same checks in CI.

## Usage
```sh
peboh .
peboh --hooks-dir .githooks .
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--hooks-dir DIR` | folder holding shared hooks |
| `--setup FILE` | file expected to install them |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: peboh
  run: peboh .
```

## Limits
It cannot read the configuration of other people's clones. Hook managers with their own installers are recognised only by name of file.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
