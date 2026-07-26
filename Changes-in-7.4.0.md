# bndtools release 7.4.0

WIP

Release date: tba (see [Release page](https://github.com/bndtools/bnd/releases/tag/7.4.0) for changes)

- Installation: See the [Release](https://github.com/bndtools/bnd#installation-stable-releases) section of the README and the [Installation page](https://bndtools.org/installation.html) for where to find Bnd/Bndtools.
- [Contained PRs](https://github.com/bndtools/bnd/pulls?q=is%3Apr+is%3Amerged+merged%3A2026-06-04..2026-12-31+-label%3Adependencies+-author%3Aapp%2Fgithub-actions+)

## Changes

## [Security] Maven Repositories: Add Trusted Checksum Verification

- Introduces optional support for trusted checksum verification in the Maven repository providers (MavenBndRepository and BndPomRepository). The main goal is to ensure that downloaded artifacts can validated against a trusted checksum file, improving the integrity and security of repository operations. (https://github.com/bndtools/bnd/pull/7269)

## Misc

- [CLI] Add `repo deps` command to export Maven GAVs for dash-licenses (https://github.com/bndtools/bnd/pull/7275)
- [bndtools] Persist and manage workspace template fragment indexes (https://github.com/bndtools/bnd/pull/7284)
- Various bugfixes

