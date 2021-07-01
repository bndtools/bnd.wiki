# Bnd/Bndtools 6.0.0

## Bndtools

* Bndtools is built to run on Eclipse 2020-06 (4.16) or later. This was changed from Eclipse 2018-12 (4.10) in the last release. So Bndtools 6.0 may not run on older versions of Eclipse.

## Bndtools m2e

* Bndtools m2e is built to run on Eclipse m2e 1.16.0 or later. This was changed from Eclipse m2e 1.10.0 in the last release. So Bndtools m2e 6.0 may not run on older versions of Eclipse m2e.

## Bnd

* property naming prefix in `cnf/ext/*.bnd` changes - If an property name is already declared elsewhere, the file name will now be used as a namespace. In previous versions it has been used as a prefix. Before `-plugin:` in `cnf/ext/text.bnd` became `test.-plugin:`, now it will be `-plugin.test:`.

## Bnd Command Line

* TBD

## Documentation

* TBD

## Bnd Maven Plugins

* The Bnd Maven plugins now require a minimum of Maven 3.3.9. This was changed from Maven 3.1.1 in the last release.

##  Bnd Gradle Plugins

* The Bnd Gradle plugins and tasks now support Gradle 7.
* The Bnd Gradle plugins and tasks underwent a large update to modernize their implementations and prepare for Gradle 7 and newer Gradle idioms. Most all Bnd Gradle task properties are now Gradle Properties and should generally by set using an assignment in your build script. So, using the `Export` task as an example, set the `exporter` property with `exporter = 'my.exporter'` rather than `exporter 'my.exporter'`. With the change to use Gradle Properties, the latter example is no longer possible as Gradle expects the `exporter(String)` method which does not exist. So you may need to update your build scripts to use assignment for setting task properties.
* Added [`outputBndrun`](https://github.com/bndtools/bnd/tree/master/biz.aQute.bnd.gradle#outputbndrun) property to the [`Resolve`](https://github.com/bndtools/bnd/tree/master/biz.aQute.bnd.gradle#create-a-task-of-the-resolve-type) task type. This allows the resolve operation to write the resolution to an output bndrun file which can then be used as input to another task such as a [`TestOSGi`](https://github.com/bndtools/bnd/tree/master/biz.aQute.bnd.gradle#create-a-task-of-the-testosgi-type) task. Because the Bnd Gradle tasks use Gradle Properties, the connection of the `outputBndrun` output property of a `Resolve` task to the `bndrun` input property of a `TestOSGi` task, for example `bndrun = resolveTask.flatMap { it.outputBndrun }`, enables Gradle to know that the `Resolve` task must be executed before the `TestOSGi` task.
* The Bnd Gradle plugins require a minimum of Gradle 6.1 for Java 8 to Java 13, Gradle 6.3 for Java 14, Gradle 6.7 for Java 15, and Gradle 7.0 for Java 16.

## Backward compatibility

* Bndtools is built to run on Eclipse 2020-06 (4.16) or later. So Bndtools 6.0 may not run on older versions of Eclipse.
* Bndtools m2e is built to run on Eclipse m2e 1.16.0 or later. So Bndtools m2e 6.0 may not run on older versions of Eclipse m2e.
* The Bnd Maven plugins require a minimum of Maven 3.3.9.
* The Bnd Gradle plugins no longer work on versions of Gradle less than 6.1.
* The Bnd Gradle plugins and tasks underwent a large update to modernize their implementations and prepare for Gradle 7 and newer Gradle idioms. Most all Bnd Gradle task properties are now Gradle Properties and should generally by set using an assignment in your build script. So, using the `Export` task as an example, set the `exporter` property with `exporter = 'my.exporter'` rather than `exporter 'my.exporter'`. With the change to use Gradle Properties, the latter example is no longer possible as Gradle expects the `exporter(String)` method which does not exist. So you may need to update your build scripts to use assignment for setting task properties.

## Known Issues

* Windows 10 users: [Windows 10 Defender significantly slows down Eclipse](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443), reason being Windows 10 Defender scanning the JAR files. The problem has been reported to Microsoft [here](https://aka.ms/AA67uk5). Until then, a workaround to this problem is to add Eclipse root directory to Windows 10 Defender’s exclusion list, detailed steps are shared [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443#c28). 

    Note: This is not just an Eclipse issue on Windows 10. 

    See also [Bnd Tips for Windows users](https://bnd.bndtools.org/chapters/650-windows.html).


