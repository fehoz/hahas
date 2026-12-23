# mukos

mukos checks `.gitignore` files for patterns with a trailing comment on the same line, which Git treats as part of the pattern.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Git recognises comments only when the hash begins the line, so `build/ # output` matches nothing useful. The directory stays untracked or gets committed by the next add. The line looks annotated and correct to every reader, so the mistake is rarely found by reading it.

## How it decides
It reads each non-comment line and reports an unescaped hash preceded by whitespace. Escaped hashes at the start of names are accepted; lines that start with a hash are treated as ordinary comments.

## Example
Input with the mistake:
```
node_modules/
dist/ # build output
```
The finding that `mukos .` prints:
```
.gitignore:2:7  text after # is part of the pattern, so dist/ is not ignored
```

## Fix
Move the comment to its own line above the pattern. Confirm the result with git check-ignore before committing.

## Usage
```sh
mukos .
mukos --strict .gitignore docs/.gitignore
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report trailing text in exclude files |
| `--fix-preview` | show the split lines |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: mukos
  run: mukos .
```

## Limits
File names that really contain a space and hash are rare and need suppression. It does not test which files the pattern was meant to hide.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
