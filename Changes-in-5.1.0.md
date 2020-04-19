# Bnd/Bndtools 5.1.0

## Bndtools

* Bndtools is built to run on Eclipse 2018-12 or later. So Bndtools 5.0 may not run on older versions of Eclipse.

## Bndtools m2e

* Bndtools m2e is built to run on Eclipse m2e 1.10.0 (m2e version used in Eclipse 2018-12) or later. So Bndtools m2e 5.0 may not run on older versions of Eclipse or Eclipse m2e.

## Bnd

* P2Repository now supports the 'packed' format (pack200) _if_ the using a JDK which includes the `unpack200` command. Bnd uses the `unpack200` command to support the pack200 format.
* Bnd made significant improvements to Bundle indexing. 
  * Bnd now includes `bundle-symbolic-name` and `bundle-version` attributes on package capabilities to allow these attributes to be interrogated by the filter expressions of requirements.
  * Bnd now includes all attributes on the wiring namespace capabilities to allow these attributes to be interrogated by the filter expressions of requirements. See [Attribute Matching][1].
  * Bnd now handles the `mandatory` directive on wiring namespace capabilities when matching requirements to capabilities. See [Mandatory Attributes][2].

## Bnd Command Line

* TBD

## Documentation

* TBD

## Bnd Maven Plugins

* TBD

##  Bnd Gradle Plugins

* The Bnd Gradle plugins now require a minimum of Gradle 5.1 for Java 8 to Java 12 and Gradle 6.0 for Java 13.

## Backward compatibility

* Bndtools is built to run on Eclipse 2018-12 or later. So Bndtools 5.0 may not run on older versions of Eclipse.
* The Bnd Gradle plugins no longer work on versions of Gradle less than 5.1.
* The `-runvm` instruction takes a comma-separated list of arguments to pass to the VM launch. Due to poor processing of this instruction, Bndtools previously accepted space-separated arguments when launching in Eclipse. Improvements to the processing of the `-runvm` instruction to better handle arguments with embedded spaces and double quote characters means that a space-separated `-runvm` value will be treated as a single argument rather than multiple arguments. Please ensure the `-runvm` (and `-runprogramargs`) instructions are specified with comma-separated arguments. Use of space-separated argument on `-runvm` can lead to failure to launch the VM. See <https://github.com/bndtools/bnd/issues/3869>.

## Known Issues

* Windows 10 users: [Windows 10 Defender significantly slows down Eclipse](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443), reason being Windows 10 Defender scanning the JAR files. The problem has been reported to Microsoft [here](https://aka.ms/AA67uk5). Until then, a workaround to this problem is to add Eclipse root directory to Windows 10 Defender’s exclusion list, detailed steps are shared [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443#c28). 

    Note: This is not just an Eclipse issue on Windows 10. 

    See also [Bnd Tips for Windows users](https://bnd.bndtools.org/chapters/650-windows.html).


[1]: https://osgi.org/specification/osgi.core/7.0.0/framework.module.html#i2480178
[2]: https://osgi.org/specification/osgi.core/7.0.0/framework.module.html#i2515263
