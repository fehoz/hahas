# zajot

zajot finds commits that change both vendored or generated code and hand-written source together.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Large generated diffs bury the few real edits, reviewers skim them, and reverting one part drags the other. It happens when a regeneration runs during feature work. The commit message mentions only the feature, although reviewers expect a small and focused change.

## How it decides
It classifies paths through linguist-generated attributes and folder lists, then reports commits containing both kinds; renames inside generated folders count as generated.

## Example
Input with the mistake:
```
M src/api.py
M vendor/lib/big.js
```
The finding that `zajot --range origin/main..HEAD .` prints:
```
4af2:1  commit mixes vendored and hand written changes
```

## Fix
Split the generated update into its own commit. Regenerate from a clean tree before committing.

## Usage
```sh
zajot --range origin/main..HEAD .
zajot --generated 'gen/**' .
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--generated GLOB` | paths treated as generated |
| `--min-lines N` | ignore small generated changes |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: zajot
  run: zajot --range origin/main..HEAD .
```

## Limits
Some changes must update both atomically to keep the build working. Classification depends on the configured paths.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
