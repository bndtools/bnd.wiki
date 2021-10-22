# Bnd/Bndtools 6.1.0

See the [Release](https://github.com/bndtools/bnd#release) section of the README for where to find Bnd/Bndtools.

## Bndtools

* Fixed undo functionality for Bnd and Bndrun text editor views.

## Bndtools m2e

* Fixed context launching regression in 6.0.0 (In versions prior to 6.0.0, you could launch a test/run configured using the bnd maven plugins by right-clicking anywhere on the project. In 6.0.0 there was a regression and this functionality was lost - you have to right-click on the `.bndrun` file itself to get the Bnd launcher menu items.)

## Bnd

* New `vcompare`, `vmax`, and `vmin` macros for version comparison.

## Bnd Command Line

* TBD.

## Documentation

* Minor documentation improvements and bug fixes.

## Bnd Maven Plugins

* TBD.

##  Bnd Gradle Plugins

* TBD.

## Backward compatibility

* Bndtools is built to run on Eclipse 2020-06 (4.16) or later. So Bndtools may not run on older versions of Eclipse.
* Bndtools m2e is built to run on Eclipse m2e 1.16.0 or later. So Bndtools m2e  may not run on older versions of Eclipse m2e.
* The Bnd Maven plugins require a minimum of Maven 3.3.9.
* The Bnd Gradle plugins require a minimum of Gradle 6.7 for Java 8 to Java 15, and Gradle 7.0 for Java 16.
* The Bnd Gradle plugins and tasks underwent a large update in 6.0 to modernize their implementations and prepare for Gradle 7 and newer Gradle idioms. All Bnd Gradle task properties are now Gradle Properties and should generally be set using an assignment in your build script. A number of previously deprecated task properties have been removed. The conventions are now deprecated and replaced by extensions. See above for more details.

## Known Issues

* Windows 10 users: [Windows 10 Defender significantly slows down Eclipse](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443), reason being Windows 10 Defender scanning the JAR files. The problem has been reported to Microsoft [here](https://aka.ms/AA67uk5). Until then, a workaround to this problem is to add Eclipse root directory to Windows 10 Defender’s exclusion list, detailed steps are shared [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443#c28). 

    Note: This is not just an Eclipse issue on Windows 10. 

    See also [Bnd Tips for Windows users](https://bnd.bndtools.org/chapters/650-windows.html).
