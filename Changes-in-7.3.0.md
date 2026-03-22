# bndtools release 7.3.0

## Important changes

* moving Sonatype deployments to external skripts (due to compatibility with bnd cli, gradle and maven suppport.

## detailed changes 

TODO....

### Declarative Service (DS) changes
- Ignore "Activate" annotations on super constructors 
  - https://github.com/bndtools/bnd/pull/7077
- Stricter DS validation of no-arg constructors
  - https://github.com/bndtools/bnd/pull/7082
  - Docs: https://github.com/bndtools/bnd/pull/7086

## Misc

- Bnd-ScheduledExecutor spawns unlimited RemoteWorkspaceServer threads
  - https://github.com/bndtools/bnd/pull/7062
- Add --nested flag to xref for Bundle-ClassPath analysis
  - https://github.com/bndtools/bnd/pull/7068
- CLI: Fix win32 CLI build due to line length limitation in javac compilation 
  - https://github.com/bndtools/bnd/pull/7074
- New: Bundle Graph view
  - https://github.com/bndtools/bnd/pull/7106
- Fix `VersionRange.isRange()`
  - https://github.com/bndtools/bnd/pull/7126
- MavenBndRepository: Add support for `pom.xml` as index file as an alternative to the 1-GAV-per-line text file
  - https://github.com/bndtools/bnd/pull/7137
- Analyzer: Add AnalysisPlugin interface, allowing plugins to receive callbacks about analysis decisions—especially the reasoning behind version range choices for package imports. 
  - https://github.com/bndtools/bnd/pull/7095