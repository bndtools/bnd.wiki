# Bnd/Bndtools 7.2.1

- Status: Released 7.2.1
- Release date: 2025/01/12

7.2.1 is a patch release for issues discovered after release of [7.2.0](https://github.com/bndtools/bnd/wiki/Changes-in-7.2.0)

## Installation

See the [Installation (Stable Releases)](https://github.com/bndtools/bnd?tab=readme-ov-file#installation-stable-releases) section of the README and the [Installation page](https://bndtools.org/installation.html) for where to find Bnd/Bndtools.

## Changes

- contains changes in https://github.com/bndtools/bnd/issues/7026
- Git Diff: https://github.com/bndtools/bnd/compare/7.2.0...7.2.1

Most significant fix is added [Junit Platform 1.13+ Support](https://github.com/bndtools/bnd/pull/7000) (JUnit Jupiter and Platform to 5.14.2/1.14.2) which was a [Known Issue in 7.2.0](https://github.com/bndtools/bnd/wiki/Changes-in-7.2.0#known-issues). 
We hope this reduces some pain in the build scripts of projects who depend on bnd's JUnit integration (`biz.aQute.tester.junit-platform`).
Similar some dependencies where made optional in [‎org.bndtools.templating](https://github.com/bndtools/bnd/pull/7024/changes#diff-bc8072269f1f6593c3d60db5c4b659fdfd39fe71a0d3c9d5007a85b69809f2b7) which has been a problem for the Eclipse IDE project (since bnd is also used by Eclipse IDE).

Also the sonatype release support just added in 7.2.0 has been immediately deprecated again. Please don't use [the code](https://github.com/bndtools/bnd/commit/6f91fb62881e185f4c932f526d2c95ed01c6aedb) it in custom code.

## Known issues

See [Known Issues of bnd 7.2.0](https://github.com/bndtools/bnd/wiki/Changes-in-7.2.0#known-issues)

## Git log

```
Christoph Rueger (8):
      Remove test-bnd module from in-build pom.xml
      Remove unused jspecify and errorprone dependencies
      biz.aQute.bnd.annotation: compile with java 8
      skip reorderClause() for Bundle-NativeCode
      Deprecate biz.aQute.tester and biz.aQute.junit
      Handle non-JAR files in MavenRepo and repo macro
      Update release logging to use bndProject name
      build: Build Release 7.2.1.RC1

Peter Kirschner (5):
      Gradle plugin publishing
      fix naming of gradle_plugin_release
      fix issue #7030 - enable sonatype snapshot deployments
      Update sonatypeMode field documentation format
      limit sonatype snapshot deployments

copilot-swe-agent[bot] (1):
      Fix Junit Platform 1.13+ Support (JUnit Jupiter and Platform to 5.14.2/1.14.2)

dependabot[bot] (1):
      build(deps-dev): bump uri from 1.0.3 to 1.0.4 in /docs
```