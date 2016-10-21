# Bnd 3.4.0

For Bndtools 3.4.0 changes, see <https://github.com/bndtools/bndtools/wiki/Changes-in-3.4.0>.

## TBD

## Bnd Gradle Plugin Changes

### New tasks in the Bnd Gradle Plugin for Workspace builds

* The `check` task used to hold the actions to run the OSGi JUnit tests. It was not a good idea to put those actions directly on the `check` task as other plugins also add tasks which `check` will depend upon. So a new `testOSGi` task is added which holds the actions to run OSGi JUnit tests and the `check` task depends on `testOSGi`. So executing the `check` task will still run OSGi JUnit test.
* New `resolve.`_name_ tasks, one per bndrun file in the project, are added. These tasks resolve the _name_.bndrun file and updates the -`runbundles` instruction in the file. The new `resolve` task depends upon all the `resolve.`_name_ tasks.
* The `run.`_name_ tasks, one per bndrun file in the project, runs the _name_.bndrun file.

## Bnd Maven Plugin Changes

### bnd-maven-plugin

* You can now use `Bundle-Version` in the bnd configuration to set the version of the bundle. The default bundle version is the project version.

### bnd-testing-maven-plugin

* TBD

## Other Notable Changes

* Bnd now uses slf4j throughout to log. The replaces internal trace methods which could be configured to write to stdout.
* Bnd now used version 1.10 of the Apache Felix Resolver.

## Backwards compatibility

* In the Bnd Gradle Plugin for Workspace builds, the actions to run OSGi JUnit tests have been moved from the `check` task to the new `testOSGi` task. This should mostly be transparent unless your build scripts configure the `check` task for the OSGi JUnit test execution. That configuration will now need to be made to the `testOSGi` task.
* Bnd 4.0, planned for 2017, will move to Java 8 as the base runtime. 
* The Bnd DS, metatype and versioning annotations are deprecated and support for them will be removed in Bnd 4.0. Please make plans to migrate to the OSGi Release 6 specified annotations which now offer more features than the bnd annotations.
* The `OSGiRepository` replaces the `aQute.bnd.deployer.repository.FixedIndexRepo` repository plugin which will be deprecated in the future. Please migrate to the `OSGiRepository` repository plugin.
* The `MavenBndRepository` replaces the `aQute.bnd.deployer.repository.aether.AetherRepository` repository plugin which is now deprecated. Please migrate to the `MavenBndRepository` repository plugin.

## Known Issues

* None at this time.

