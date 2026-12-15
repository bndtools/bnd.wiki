## Context

PR https://github.com/bndtools/bnd/pull/7591 adds the bnd CLI command `bnd diagnose`. It runs checks on a bnd workspace or its projects to find
anomalies, bad practices or optimization potential. Each check is a sub-command. A check only reports its
findings and changes nothing. The first check is `unreferencedbundles`: it lists the bundles in the
repositories that nothing in the workspace references.

This issue collects ideas for more checks, so we can discuss which are worth building and in what order.

## Motivation

bnd already detects many problems, but some are only reported when `-pedantic` is set. `-pedantic` has to be
set in `build.bnd` or `bnd.bnd`, and it applies to every build, so most people never turn it on. Its warnings
stay invisible, although several of them are valuable.

`bnd diagnose` could make such findings visible on demand: once, on the command line or in CI (with `--fail`),
without changing any configuration file and without making every build noisy.

## Proposed checks

### 1. Warnings bnd already detects with `-pedantic`

The detection code already exists. A check only has to switch pedantic on for its own run and collect the
warnings.

| Check | What it shows | Where bnd detects it today |
|---|---|---|
| `unusedbuildpath` | `-buildpath` entries that no class of the project uses. The counterpart of Maven's `dependency:analyze` "declared but unused". | `Project`: "Unreferenced class path entries" |
| `unversionedimports` | `Import-Package` entries without a version range, because the package was not found on the `-buildpath` (often a transitive dependency) | `Analyzer`: "Imports that lack version ranges due to not being found in any bundle on the -buildpath" |
| `exportversions` | Exported packages without their own version, which therefore get the bundle version. This breaks semantic versioning of packages. | `Builder`: "Used bundle version %s for exported package %s" / "No export version for exported package %s" |
| `propertyconflicts` | Properties defined in several places (`cnf/ext`, `build.bnd`, `bnd.bnd`, includes) that silently override each other | `PropertyConflictTracker` |
| `duplicateproperties` | The same key twice in one `.bnd` file; the last one wins without a warning | `PropertiesParser` |
| `pedantic` | A general check: build all projects in memory with pedantic on and report only the warnings that pedantic adds | all of the above, plus `Verifier`, `OSGiHeader`, `Macro`, ... |

The general `pedantic` check is cheap to build and covers everything at once. Separate checks give clearer
output, a separate `--fail` and better docs. One way: start with `pedantic`, and later make the most valuable
parts, such as `unusedbuildpath`, their own checks.

### 2. Repository and dependency hygiene

These fit next to `unreferencedbundles`.

| Check | What it shows |
|---|---|
| `duplicatebundles` | The same Bundle-SymbolicName in several repositories, or in several versions. Which one wins depends on the order of the repositories, which is a common source of "works for me". |
| `outdatedbundles` | Referenced versions that are older than what the repositories offer, like `mvn versions:display-dependency-updates` |
| `floatingversions` | `version=latest`, snapshot versions or open version ranges in `-buildpath` and bndruns, which make builds not reproducible |
| `missingreferences` | References that resolve to nothing: `-buildpath` or `-runbundles` entries naming a bundle or version that no repository has. Today this only shows up as an error when building or resolving that one project. |
| `inconsistentversions` | The same bundle in different versions across the bndruns of one workspace, for example app and test runtimes drifting apart |
| `unusedrepositories` | Repositories from which nothing is referenced at all. Builds directly on the `unreferencedbundles` analysis. |
| `deadblacklist` | `-runblacklist` entries matching no bundle in any repository: leftover configuration |

### 3. bndrun health

| Check | What it shows |
|---|---|
| `staleresolutions` | `-runbundles` that differ from what the resolver would produce now, because the repositories or `-runrequires` changed since the last resolve |
| `eemismatch` | `-runee` older than the Java version (`osgi.ee`) the `-runbundles` require, or older than the `javac.target` of the projects |
| `splitpackages` | The same package exported by several bundles in one runtime |

### 4. Workspace configuration

| Check | What it shows |
|---|---|
| `fixupmessages` | Which warnings and errors `-fixupmessages` currently hides. Suppressions tend to outlive the reason for them. |
| `deprecated` | Use of deprecated instructions or headers, with the replacement |
| `cycles` / `buildorder` | Project dependency cycles, and `-dependson` entries that are not needed |

## Suggested order

1. **`unusedbuildpath`**: very useful, the detection already exists, and it fits next to `unreferencedbundles`
   (unused on the project side, unused on the repository side).
2. **`pedantic`**: one check that makes all the hidden pedantic warnings visible at once.
3. **`duplicatebundles`**: cheap (reads only the repositories, no build needed) and explains confusing build
   differences.

## Design considerations

- **Different costs.** Some checks only read configuration and repositories (`duplicatebundles`,
  `floatingversions`, `fixupmessages`) and take seconds. Some need a build in memory (`unusedbuildpath`,
  `pedantic`, `exportversions`). Some need the resolver (`staleresolutions`), which can take minutes on a
  large workspace. Each check's description should say which kind it is.
- **No side effects.** A check must not write build output, resolve results or other files, so it is safe to
  run anywhere.
- **Same options everywhere.** Each check should support `--format text|json`, `--fail` and, where it makes
  sense, `--ignore`, so all checks behave the same in CI.
- **A quick health check.** Later, `bnd diagnose` without a sub-command could run all the cheap checks
  together instead of only listing the available checks.

## Open questions

- Which of these checks are worth building, and which are better left to the existing commands
  (`bnd baseline`, `bnd resolve`, `bnd verify`)?
- One general `pedantic` check, separate checks, or both?
- Should findings have a severity (for example info / warning / error), so `--fail` can be limited to the
  serious ones?
- Should bndtools show the same findings, for example via the shared code in `biz.aQute.resolve.analysis`?
