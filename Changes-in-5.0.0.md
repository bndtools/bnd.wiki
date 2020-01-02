# Bnd/Bndtools 5.0.0

## Bndtools

* Bndtools is built to run on Eclipse 2018-12 or later. So Bndtools 5.0 may not run on older versions of Eclipse.
* [Windows tips page](https://bnd.bndtools.org/chapters/650-windows.html)
* Added a Bndtools package explorer with search bar

## Bndtools m2e

* Bndtools m2e is built to run on Eclipse m2e 1.10.0 (m2e version used in Eclipse 2018-12) or later. So Bndtools m2e 5.0 may not run on older versions of Eclipse or Eclipse m2e.

## Bnd

* Moved `version_cleanup` macro farther down the stack so it can be used in bndrun files, [read](https://bnd.bndtools.org/macros/version_cleanup.html)
* Make it possible to emulate contracts when you don't have any contract on the classpath
* Allow the CDI container to process interfaces
* Providing the `osgi.service capability` for the `@ServiceProvider` annotation
* Added [-resolve (beforelaunch|manual|auto)](https://bnd.bndtools.org/instructions/resolve.html) option for resolving: 
well as do an automatic update to latest version.
* Embedded activators are now started in a started framework, in 4.3 they unfortunately got started in an inited framework

## Bnd Command Line

* Added `bnd eclipse sync` command. This copies the cnf/.settings to all projects
* Added `bnd mbr` command that can provide update information to a `MavenBndRepository` plugin `.mvn` files as 

## Documentation

## Bnd Maven Plugins

* Bump slf4j-simple from 1.7.29 to 1.7.30 in /maven
* Implicit repo, repos of maven dependencies not considered

##  Bnd Gradle Plugins

* The Bnd Gradle plugins now require a minimum of Gradle 5.1 for Java 8 to Java 12 and Gradle 6.0 for Java 13.
* Use dependency's jars for compilation
* Replace use of deprecated ExternalDependency.setForce method

## Backward compatibility

* Bndtools is built to run on Eclipse 2018-12 or later. So Bndtools 5.0 may not run on older versions of Eclipse.
* The Bnd Gradle plugins no longer work on versions of Gradle less than 5.1.

## Known Issues

* Windows 10 users: [Windows 10 Defender significantly slows down Eclipse](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443), reason being Windows 10 Defender scanning the JAR files. The problem has been reported to Microsoft [here](https://aka.ms/AA67uk5). Until then, a workaround to this problem is to add Eclipse root directory to Windows 10 Defender’s exclusion list, detailed steps are shared [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443#c28). 

    Note: This is not just an Eclipse issue on Windows 10. 

    See also [Bnd Tips for Windows users](https://bnd.bndtools.org/chapters/650-windows.html).