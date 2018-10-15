# Commit messages best practices

The overall format is the following for the first line.

`ACTION: [namespace] COMMIT_MSG`

It's mainly following [gitchangelog](https://github.com/vaab/gitchangelog) default configuration to ensure generation of readable ChangeLog (which are published on [http://www.misp-project.org/Changelog.txt](http://www.misp-project.org/Changelog.txt))

and followed by a space then a complete description of the changes (as optional).

## Action

- `chg` is for refactor, small improvement, cosmetic changes...
- `fix` is for bug fixes
- `new` is for new features, big improvement

## Namespace

- `[misp-galaxy]`
- `[misp-taxonomy]`
- `[misp-noticelist]`
- `[misp-warninglists]`
- `[misp-object]`
- `[stix 1 import]`
- `[stix 2 import]`
- `[stix 1 export]`
- `[stix 2 export]`
- `[misp-modules]`
- `[validation]`
- `[ACL]`
- `[Export]`
- `[Feed Caching]`
- `[Distribution Graph]`
- `[i18n`
- `[doc]`
- `[tools]`
- `[config]`