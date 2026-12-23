# nukev

nukev audits shallow clone usage in scripts that later run history commands such as `describe`, `blame` or `merge-base`.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
With depth one the needed commits are absent, so version strings become empty, change detection lists everything or the command fails. Full clones on laptops work. The depth option was added to speed up a pipeline, and the problem appears only on the build service.

## How it decides
It pairs clone or fetch commands using --depth with later history dependent Git commands in the same script; comparisons against merge bases are also covered.

## Example
Input with the mistake:
```
git clone --depth 1 "$URL" src
cd src && git describe --tags
```
The finding that `nukev ci/build.sh` prints:
```
build.sh:2:11  describe needs history missing from a shallow clone
```

## Fix
Fetch enough history and tags, or use --filter=blob:none for a partial clone. Measure the fetch time before choosing a depth.

## Usage
```sh
nukev ci/build.sh
nukev --strict scripts/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report diff against other branches |
| `--commands LIST` | history dependent subcommands |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: nukev
  run: nukev ci/build.sh
```

## Limits
Depth set by the pipeline service outside the script is invisible. Tags fetched separately may satisfy describe.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
