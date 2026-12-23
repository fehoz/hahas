# zogit

zogit finds shell scripts in a repository without an enforced LF line ending attribute.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Contributors on Windows with automatic conversion check the scripts out with carriage returns, and running them in a container or Linux fails with an interpreter not found message. The repository content is fine, which makes the error puzzling, and the person affected assumes the container is broken.

## How it decides
It selects files with a shebang or .sh extension and requires a matching eol=lf or -text attribute; makefile fragments are included when listed by pattern.

## Example
Input with the mistake:
```
# .gitattributes has no rule
entrypoint.sh
```
The finding that `zogit .` prints:
```
entrypoint.sh:1  no eol=lf attribute for a script
```

## Fix
Add *.sh text eol=lf to .gitattributes and renormalise. Ask contributors to check out the files again.

## Usage
```sh
zogit .
zogit --patterns '*.sh,bin/*' .
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--patterns LIST` | extra script paths |
| `--strict` | require the rule for Dockerfiles and Makefiles |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: zogit
  run: zogit .
```

## Limits
It does not read each contributor's core.autocrlf setting. Scripts generated at build time are not covered.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
