# gagaz

gagaz detects ignore rules that hide files the build needs, such as lockfiles or a source directory named `build`.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
A broad unanchored pattern matches at any depth, so a source folder or lockfile is silently left out of commits. The author's copy still has the files. Failures appear on the build server or a new clone, where the error message rarely mentions the ignore file.

## How it decides
It matches ignore patterns against a list of important file names and against paths referenced by build manifests; negations that already rescue a file clear the finding.

## Example
Input with the mistake:
```
build
*.lock
```
The finding that `gagaz .` prints:
```
.gitignore:2:1  *.lock hides Cargo.lock in this project
```

## Fix
Anchor patterns with a leading slash and negate files that must be committed. Clone into an empty folder to confirm the build works.

## Usage
```sh
gagaz .
gagaz --protect package-lock.json,go.sum .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--protect LIST` | file names that must never be ignored |
| `--strict` | report unanchored directory names |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: gagaz
  run: gagaz .
```

## Limits
It cannot know every file a build reads. Intentionally uncommitted lockfiles need an exemption.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
