# Bnd/Bndtools 5.3.0

## Bndtools

* The resolver now gives some (imperfect) feedback on progress during the resolution process.
* The context-sensitive launching for OSGi JUnit tests now works better - in particular, it will now properly launch test methods that have parameters.
* Fixes/improvements for the quick fix processor:
   * The versioning policy is now configurable via the Bndtools preferences page for the workspace. You can set it to use either "earliest" (no version attribute) or "latest" (`version=latest`) when adding bundles to the `-buildpath` or `-testpath`.
   * Suggestions will now also include classes that belong to your own projects' bundles (previously these were omitted due to a bug).
   * Fixed a stack overflow bug on self-referential types (eg, `class MyClass<T extends MyClass<T>> {}`).
   * Added handling for a few more cases of errors caused by missing types.
* Better error reporting for misconfigured bnd workspaces (eg, missing `bnd.bnd` file in a project, missing `cnf`, etc).
* Fixed a bug where non-bundle jars were sometimes listed twice in the repository view.
* A "pin" option is added to the BndTools Explorer view.
* When editing a bnd file, hovering over a macro will show the expansion of the macro.

## Bnd

* Properly creates the `bnd.hashes` attribute in-memory for bundles in your workspace (enables workspace bundles to be suggested by QuickFix processor).
* Update the EE models to make sure the `java.` packages are available to the resolver when resolving bundles which import `java.` packages.
* Numerous fixes and improvements for resolving.
* Emit service capabilities for DS Factory Components.
* The [`-export-apiguardian`](https://bnd.bndtools.org/instructions/export-apiguardian.html) instruction now processes `package-info.class`.
* Several thread-safety fixes.
* Fixed handling of ZIP file extra field support.
* The [`MavenBndRepository`](https://bnd.bndtools.org/plugins/maven.html) can be configured to release javadoc and sources artifacts to the local repo using the `force` attribute on the [`-maven-release`](https://bnd.bndtools.org/instructions/maven-release.html) instruction.
* The [`MavenBndRepository`](https://bnd.bndtools.org/plugins/maven.html) can be configured to GPG sign artifacts when released using the `sign` clause on the [`-maven-release`](https://bnd.bndtools.org/instructions/maven-release.html) instruction.
* The [`findproviders`](https://bnd.bndtools.org/macros/findproviders.html) macro has been extended to enable control over whether the workspace is searched for providers.
* [`bndversion`](https://bnd.bndtools.org/macros/bndversion.html) macro is added which returns the version of Bnd.
* Improved class loading for Bnd plugins.
* Processor `aarch64` is now recognized for Apple Silicon Macs.
* Fixed [`-include`](https://bnd.bndtools.org/instructions/include.html) from remote locations on workspace level (e.g. `cnf/build.bnd` or `cnf/ext/*.bnd`).
* Added `STATIC` and `INNER` query types to the [`classes`](https://bnd.bndtools.org/macros/classes.html) macro. 

## Documentation

* Documented [`-maven-dependencies`](https://bnd.bndtools.org/instructions/maven-dependencies.html) and [`-maven-scope`](https://bnd.bndtools.org/instructions/maven-scope.html) instructions which add `<dependency>` information to the generated [pom](https://bnd.bndtools.org/instructions/pom.html). These instructions have been supported since 4.2.0 but were not documented.
* The [`-dsannotations-options`](https://bnd.bndtools.org/instructions/dsannotations-options.html) instruction `inherit` option documentation is expanded.

## Bnd Maven Plugins

* The Bnd Maven plugins require a minimum of Maven 3.1.1.
* The [`-runee`](https://bnd.bndtools.org/instructions/runee.html) inference has been updated to use the `java.specification.version` system property instead of the `java.version` system property when inferring the EE.

##  Bnd Gradle Plugins

* The Bnd Gradle plugins require a minimum of Gradle 5.3 for Java 8 to Java 12, Gradle 6.0 for Java 13, Gradle 6.3 for Java 14, and Gradle 6.7 for Java 15.
* Replaced use of Gradle API which has been deprecated and scheduled for removal in a future version of Gradle.
* For Bnd Workspace support, the `test` task inputs now include the `jar` task outputs of the projects named in the [`-dependson`](https://bnd.bndtools.org/instructions/dependson.html) Bnd instruction. This means test cases can rely upon the jars built by the [`-dependson`](https://bnd.bndtools.org/instructions/dependson.html) projects.
* Added [`resultsDirectory`](https://github.com/bndtools/bnd/tree/master/biz.aQute.bnd.gradle#resultsdirectory) property to [`TestOSGiTask`](https://github.com/bndtools/bnd/tree/master/biz.aQute.bnd.gradle#create-a-task-of-the-testosgi-type) task type.

## Backward compatibility

* Bndtools is built to run on Eclipse 2018-12 or later. So it may not run on older versions of Eclipse.
* The Bnd Gradle plugins no longer work on versions of Gradle less than 5.3.

## Known Issues

* [#4574](https://github.com/bndtools/bnd/issues/4574) An NPE in the Bndtools JarEditor. This can be worked around by deleting the hidden `BndtoolsJAREditorTempFiles` project and restarting Eclipse. 
* On more recent versions of Eclipse, there is a problem with the undo history for the Bnd editor on `.bnd` and `.bndrun` files ([#4433](https://github.com/bndtools/bnd/issues/4433)).
* Windows 10 users: [Windows 10 Defender significantly slows down Eclipse](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443), reason being Windows 10 Defender scanning the JAR files. The problem has been reported to Microsoft [here](https://aka.ms/AA67uk5). Until then, a workaround to this problem is to add Eclipse root directory to Windows 10 Defender’s exclusion list, detailed steps are shared [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443#c28). 

    Note: This is not just an Eclipse issue on Windows 10. 

    See also [Bnd Tips for Windows users](https://bnd.bndtools.org/chapters/650-windows.html).
