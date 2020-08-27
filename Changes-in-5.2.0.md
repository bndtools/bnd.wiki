# Bnd/Bndtools 5.1.0

## Bndtools

* Added an Insert sub-menu Context menu in the Bnd Editor Source page editor. It allows the user to select a plugin from a menu and that is then inserted in the bnd file. There are also sub-menus for inserting an instruction example, a macro or a header.
* Quick fixes no longer suggest adding a bundle to the build/test path if the _expanded_ class can already be found on the build/test path.

## Bndtools m2e

* Bndtools m2e is built to run on Eclipse m2e 1.10.0 (m2e version used in Eclipse 2018-12) or later. So Bndtools m2e 5.0 may not run on older versions of Eclipse or Eclipse m2e.

## Bnd

* Added support for OSGi R8 `Referenced` annotation.
* Added new Memoize implementation which only memoizes once a Predicate has accepted the underlying Supplier's value.
* Added unmodifiable List, Set, and Map implementations which work on Java 8 so we can enjoy the equivalent of the Java 9 Map.of, Set.of, and List.of style support.
* Macros now can parse parameters that are macros but whose expansion contains semicolons. These needed to be escaped. Each parameter is now parsed without expansion and then expanded separately.

## Bnd Command Line

* Added a possibility to specify the test case to run with: `bnd test [options] <testclass[:method]...>`

## Documentation

* TBD

## Bnd Maven Plugins

* TBD

##  Bnd Gradle Plugins

* The Bnd Gradle plugins now require a minimum of Gradle 5.1 for Java 8 to Java 12 and Gradle 6.0 for Java 13.

## Backward compatibility

* Bndtools is built to run on Eclipse 2018-12 or later. So Bndtools 5.0 may not run on older versions of Eclipse.
* The Bnd Gradle plugins no longer work on versions of Gradle less than 5.1.

## Known Issues

* Windows 10 users: [Windows 10 Defender significantly slows down Eclipse](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443), reason being Windows 10 Defender scanning the JAR files. The problem has been reported to Microsoft [here](https://aka.ms/AA67uk5). Until then, a workaround to this problem is to add Eclipse root directory to Windows 10 Defender’s exclusion list, detailed steps are shared [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443#c28). 

    Note: This is not just an Eclipse issue on Windows 10. 

    See also [Bnd Tips for Windows users](https://bnd.bndtools.org/chapters/650-windows.html).


[1]: https://osgi.org/specification/osgi.core/7.0.0/framework.module.html#i2480178
[2]: https://osgi.org/specification/osgi.core/7.0.0/framework.module.html#i2515263
