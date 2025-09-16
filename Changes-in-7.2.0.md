Start of 7.2.0. This page is Work in Progress.

# Bnd/Bndtools 7.2.0

See the [Release](https://github.com/bndtools/bnd#using-the-latest-development-snapshot-build-of-bndbndtools) section of the README and the [Installation page](https://bndtools.org/installation.html) for where to find Bnd/Bndtools.

Code base requieres Java 17 (_breaking if you are coming from bnd <=6.4.x_)

- [See Pull Requests](https://github.com/bndtools/bnd/pulls?q=is%3Apr+is%3Amerged+updated%3A2024-11-13..2025-12-29+-label%3Adependencies+sort%3Aupdated-desc) (Without Github Actions PRs [here](https://github.com/bndtools/bnd/pulls?q=is%3Apr+is%3Amerged+updated%3A2024-11-13..2025-12-29+-label%3Adependencies+-author%3Aapp%2Fgithub-actions+sort%3Aupdated-desc++), only breaking changes [here](https://github.com/bndtools/bnd/pulls?q=is%3Apr+is%3Amerged+updated%3A2024-11-13..2025-12-29+-label%3Adependencies+label%3Abreakingchange+sort%3Aupdated-desc+))
  - TBD update the URL date range

## Bndtools

* TBD
* TODO Describe new Warning when using `-include`. See [-include: Show warning on counter-intuitive overwriting of properties ](https://github.com/bndtools/bnd/pull/6493#issuecomment-2708356861)
* TODO mention [new pedantic warning on duplicate properties in same .bnd file](https://github.com/bndtools/bnd/pull/6501)

### Bugfixes

* TBD


## Bndtools m2e

## Bnd

* TBD

## Bnd Command Line

* TBD

## Documentation

* TBD

## Bnd Maven Plugins

* TBD

##  Bnd Gradle Plugins

## Backward compatibility

* All Bnd artifacts are built to run on Java 17 or later.
* Bndtools is built to run on Eclipse 4.25 (2022-09) or later. So Bndtools may not run on older versions of Eclipse.
* Bndtools m2e is built to run on Eclipse m2e 2.0.5 or later. So Bndtools m2e  may not run on older versions of Eclipse m2e.
* The Bnd Maven plugins require a minimum of Maven 3.3.9. The `bnd-generate-maven-plugin`'s poorly named goal `bnd-generate` has been renamed `generate`
* The Bnd Gradle plugins require a minimum of Gradle 7.3.
* The Bnd Gradle plugins and tasks underwent an update for 7.0. A number of previously deprecated conventions have been removed.

## Known Issues

* Windows 10 users: [Windows 10 Defender significantly slows down Eclipse](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443), reason being Windows 10 Defender scanning the JAR files. The problem has been reported to Microsoft [here](https://aka.ms/AA67uk5). Until then, a workaround to this problem is to add Eclipse root directory to Windows 10 Defender’s exclusion list, detailed steps are shared [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443#c28). 

    Note: This is not just an Eclipse issue on Windows 10. 

    See also [Bnd Tips for Windows users](https://bnd.bndtools.org/chapters/650-windows.html).


# Git log

```
* TBD

```



