# rihof

rihof finds `.gitattributes` entries naming merge or filter drivers that no tracked setup defines.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Drivers live in local configuration, so on other clones the attribute is ignored or a required filter fails. Files such as encrypted secrets may then be committed in clear text. The attribute file looks complete, so nobody suspects anything until a secret appears in history.

## How it decides
It collects merge=, diff= and filter= names and looks for matching configuration in setup scripts or documented includes; built in text and binary attributes are ignored.

## Example
Input with the mistake:
```
secrets.env filter=crypt diff=crypt
```
The finding that `rihof .` prints:
```
.gitattributes:1:13  filter crypt is not configured by any setup file
```

## Fix
Document and script the driver configuration, and mark essential filters as required. Add a check that fails when the driver is absent.

## Usage
```sh
rihof .
rihof --known lfs .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--known LIST` | drivers installed globally |
| `--setup FILE` | script expected to configure drivers |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: rihof
  run: rihof .
```

## Limits
It cannot read contributors' configuration. Built in merge drivers such as union are accepted.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
