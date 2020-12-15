# Bnd/Bndtools 5.3.0

## Bndtools

* TBD

## Bndtools m2e

* TBD

## Bnd

* TBD

## Bnd Command Line

* TBD

## Documentation

* Documented [-maven-dependencies](https://bnd.bndtools.org/instructions/maven-dependencies.html) and [-maven-scope](https://bnd.bndtools.org/instructions/maven-scope.html) instructions which add `<dependency>` information to the generated [pom](https://bnd.bndtools.org/instructions/pom.html). These instructions have been supported since 4.2.0 but were not documented.

## Bnd Maven Plugins

* The Bnd Maven plugins require a minimum of Maven 3.1.1.
* The -runee inference has been updated to use the `java.specification.version` system property instead of the `java.version` system property when inferring the EE.

##  Bnd Gradle Plugins

* The Bnd Gradle plugins require a minimum of Gradle 5.3 for Java 8 to Java 12, Gradle 6.0 for Java 13, Gradle 6.3 for Java 14, and Gradle 6.7 for Java 15.

## Backward compatibility

* Bndtools is built to run on Eclipse 2018-12 or later. So Bndtools 5.0 may not run on older versions of Eclipse.
* The Bnd Gradle plugins no longer work on versions of Gradle less than 5.3.

## Known Issues

* Windows 10 users: [Windows 10 Defender significantly slows down Eclipse](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443), reason being Windows 10 Defender scanning the JAR files. The problem has been reported to Microsoft [here](https://aka.ms/AA67uk5). Until then, a workaround to this problem is to add Eclipse root directory to Windows 10 Defender’s exclusion list, detailed steps are shared [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443#c28). 

    Note: This is not just an Eclipse issue on Windows 10. 

    See also [Bnd Tips for Windows users](https://bnd.bndtools.org/chapters/650-windows.html).


[1]: https://osgi.org/specification/osgi.core/7.0.0/framework.module.html#i2480178
[2]: https://osgi.org/specification/osgi.core/7.0.0/framework.module.html#i2515263
