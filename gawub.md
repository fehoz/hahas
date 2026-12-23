# gawub

gawub audits server `pre-receive` or `update` hooks that fail to handle the all-zero object id of new or deleted refs.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Creating or deleting a branch passes forty zeros as one side, so a range command errors and the push is rejected, or checks are skipped. It happens only on the first push of a branch. Hook tests usually push to an existing one, and developers see a confusing fatal message about revisions.

## How it decides
It reports hooks that build old..new ranges without comparing either value with the zero id; both shell and simple scripted hooks are parsed.

## Example
Input with the mistake:
```
while read old new ref; do
  git rev-list $old..$new
done
```
The finding that `gawub hooks/update` prints:
```
pre-receive:2:3  range fails when old or new is the zero id
```

## Fix
Branch on the zero id and use rev-list with --not --all for new refs. Test by creating and deleting a scratch branch.

## Usage
```sh
gawub hooks/update
gawub --strict hooks/pre-receive
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also require SHA-256 length zero ids |
| `--format json` | emit findings as JSON lines |
| `--quiet` | summary only |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: gawub
  run: gawub hooks/update
```

## Limits
Ranges computed by external programs are not inspected. It does not verify the policy the hook enforces.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
