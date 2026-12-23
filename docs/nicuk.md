# nicuk

nicuk finds merge commits that introduce changes present in neither parent.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Edits made while resolving a merge hide inside the merge commit, where ordinary review of the branch never shows them. Bugs and unwanted changes enter this way. The history view displays only a merge message, although the change itself was never reviewed anywhere.

## How it decides
It re-runs each merge of the parents and compares the result with the recorded tree; differences in whitespace alone are still shown.

## Example
Input with the mistake:
```
git show --remerge-diff 7c1e
+    debug = True
```
The finding that `nicuk --range main~100..main .` prints:
```
7c1e:1  merge adds lines found in neither parent
```

## Fix
Put such edits in a separate reviewed commit after the merge. This keeps every change visible in ordinary history.

## Usage
```sh
nicuk --range main~100..main .
nicuk --strict .
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--range REV` | merges to examine |
| `--strict` | include resolved conflict hunks |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: nicuk
  run: nicuk --range main~100..main .
```

## Limits
Legitimate conflict resolutions also differ from both parents and need judgement. Octopus merges are skipped.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
