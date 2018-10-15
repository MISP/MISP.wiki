# Commit messages best practices

The overall format is the following for the first line.

`ACTION: [namespace] COMMIT_MSG`

It's mainly following [gitchangelog](https://github.com/vaab/gitchangelog) default configuration to ensure generation of readable ChangeLog (which are published on [http://www.misp-project.org/Changelog.txt](http://www.misp-project.org/Changelog.txt))

and followed by a space then a complete description of the changes (as optional).

## Action

- `chg` is for refactor, small improvement, cosmetic changes...
- `fix` is for bug fixes
- `new` is for new features, big improvement

## Namespaces

name_of_namespace|usage
-----------------|-----
`[misp-galaxy]`| Changes or creations of MISP [galaxies](https://www.misp-project.org/galaxy.html)
`[misp-taxonomy]`| Changes or creations of MISP [taxonomies](https://www.misp-project.org/taxonomies.html)
`[misp-noticelist]`| Changes or creations of MISP [noticelists](https://www.circl.lu/doc/misp/noticelists/)
`[misp-warninglists]`| Changes or creations of MISP [warninglists](https://www.circl.lu/doc/misp/warninglists/)
`[misp-object]`| Changes or creations of MISP [objects](https://www.misp-project.org/objects.html)
`[stix 1 import]`|
`[stix 2 import]`|
`[stix 1 export]`|
`[stix 2 export]`|
`[misp-modules]`| Changes or creations of MISP [modules](https://www.circl.lu/doc/misp/modules/)
`[validation]`|
`[ACL]`|
`[Export]`|
`[Feed Caching]`|
`[Distribution Graph]`|
`[i18n`| Changes or additions to the i18n efforts of the MISP project (new translations etc.)
`[doc]`| Changes or additions to the documentation efforts of MISP. Can be used for comments.
`[tools]`| Changes or creations of any MISP related tools
`[config]`| Changes or additions that touch on the configuration of MISP. Can be used to changed defaults.