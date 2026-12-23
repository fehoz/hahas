# hahas

hahas is a collection of linter check specifications for Git repositories: ignore rules that miss, attribute mistakes, fragile hooks, misleading history and broken submodule or LFS setups.

## About
Maintainers and release engineers who look after shared repositories will find these checks useful. Git stores whatever it is given and rarely objects, so a wrong pattern, a missing execute bit or a stray file can travel to every clone before anyone notices. The pages examine ignore and attribute files, hook scripts, commit history, references, submodules, large file storage and repository settings that travel with the code. Several checks read the object database directly, while others only need the files at the current checkout.

## Conventions
Each result names a location, which is a file and line for configuration files or a commit identifier for history findings, followed by a message. Status 0 means the repository passed, status 1 means findings were printed, and status 2 means the directory is not a readable repository. Problems that leak data or break clones are errors and hygiene matters are warnings. History findings are listed newest first, file findings by path. Suppressions are kept in a small tracked list so that reviewers can see them.

A finding is one line, for example from `gagaz`:
```
.gitignore:2:1  *.lock hides Cargo.lock in this project
```

## How to read a check page
A page begins with the symptom you would meet in daily work and then states exactly what is inspected. Examples use short command or file fragments. Flags usually narrow the history range, which matters for speed on large repositories.

The example on the `gagaz` page starts from this input:
```
build
*.lock
```
and every check is specified with the same command form and exit codes:
```sh
gagaz .
echo $?   # 0 clean, 1 findings, 2 unreadable input
```

## Selected checks
- [gagaz](https://raw.githubusercontent.com/fehoz/hahas/main/gagaz.md)
- [gocok](https://raw.githubusercontent.com/fehoz/hahas/main/docs/gocok.md)
- [hadoz](https://raw.githubusercontent.com/fehoz/hahas/main/docs/hadoz.md)
- [junon](https://raw.githubusercontent.com/fehoz/hahas/main/junon.md)
- [nisef](https://raw.githubusercontent.com/fehoz/hahas/main/docs/nisef.md)
- [nukev](https://raw.githubusercontent.com/fehoz/hahas/main/nukev.md)
- [numah](https://raw.githubusercontent.com/fehoz/hahas/main/numah.md)
- [poloz](https://raw.githubusercontent.com/fehoz/hahas/main/docs/poloz.md)
- [rihof](https://raw.githubusercontent.com/fehoz/hahas/main/docs/rihof.md)
- [tetag](https://raw.githubusercontent.com/fehoz/hahas/main/docs/tetag.md)
- [wifog](https://raw.githubusercontent.com/fehoz/hahas/main/docs/wifog.md)
- [zarus](https://raw.githubusercontent.com/fehoz/hahas/main/zarus.md)
- [zivas](https://raw.githubusercontent.com/fehoz/hahas/main/zivas.md)

## Scope
Nothing here rewrites history, deletes references or contacts a hosting service. Branch protection, review rules and access permissions live on the server and are not inspected. Fixing a finding in past commits is a separate and deliberate operation left to the maintainer.

## FAQ
**Do the checks need the full history?**
Only the history checks do. A shallow clone limits them to the commits present, and they say so in the summary.

**Will a finding rewrite anything?**
No. Every check is read only and the suggested commands are left for you to run.

**Are bare repositories supported?**
History and reference checks work on bare repositories. Checks that read working tree files need a checkout.

## Status
The pages in this repository are specifications. They state what each check reports and why; no packaged release exists.

## License
MIT. See `LICENSE`.
