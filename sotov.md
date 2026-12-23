# sotov

sotov detects credentials embedded in remote URLs stored in repository configuration or scripts.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
A token written into the URL is kept in plain text in the config file, printed by remote -v and often copied into logs. Anyone with the folder or a backup gets access. It is added once to make a pipeline work, and it remains there long after the pipeline changed.

## How it decides
It inspects .git/config, .gitmodules and tracked scripts for URLs with a password or token in the authority part; plain user names without a secret are allowed by default.

## Example
Input with the mistake:
```
git remote add ci https://bot:s3cr3t@git.example.com/a.git
```
The finding that `sotov .` prints:
```
setup.sh:1:19  remote URL contains a password
```

## Fix
Use a credential helper or short lived tokens supplied at runtime. Revoke the exposed token immediately.

## Usage
```sh
sotov .
sotov --include-config .
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--include-config` | also read the local git config |
| `--strict` | report any user name in URLs |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: sotov
  run: sotov .
```

## Limits
Credential stores outside the repository are not examined. A leaked token still needs revoking.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
