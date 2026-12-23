# zivas

zivas lints `.gitattributes` files that fail to mark binary formats, leaving them open to line ending conversion.

It is one of the checks for Git repositories specified in the hahas collection.

## Why
Git guesses whether a file is text, and a forced text rule or an unlucky header can lead it to rewrite bytes on checkout. Images and archives become corrupt on some platforms. The repository works on the machine that added the file, while the original author cannot reproduce the damage.

## How it decides
It finds tracked files with binary extensions that are covered by a text or eol rule and lack binary or -text; later attribute lines override earlier ones when judging.

## Example
Input with the mistake:
```
* text eol=crlf
# repository also tracks logo.png
```
The finding that `zivas .` prints:
```
.gitattributes:1:1  logo.png is treated as text by this rule
```

## Fix
Add lines such as *.png binary after the general rule. Restore damaged files from a good copy and recommit.

## Usage
```sh
zivas .
zivas --extensions png,pdf,zip .
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--extensions LIST` | formats treated as binary |
| `--strict` | require explicit entries for every binary type |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: zivas
  run: zivas .
```

## Limits
Extensionless binaries are detected only by a content sample. Files already corrupted are not repaired.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
