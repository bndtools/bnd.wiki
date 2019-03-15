# Bnd/Bndtools 4.3.0

## Bndtools

* TDB

## Bndtools M2e

* TBD

## Bnd

* HttpClient has been updated to support retry for connection timeouts and 5xx response codes. The default retry count is 3. HttpClient will delay between retry attempts. The default delay for the first retry is 1 second with the delay doubling for each subsequent retry.
* The MavenBndRepository got a bit of an overhaul:
  * The index file can now use Workspace macros and properties. This allows values set in the workspace to be used 
    in the index files and evaluated before processing by MavenBndRepository. Macros are applied per line so
    they only work for one GAV, you cannot specify a list of GAVs in a macro.
  * A new configuration property `source` can contain space/newline separated GAVs that are always added
    to the set. This allows you to specify the GAVs in the bnd file, reducing clutter and allowing the
    use of list macros
  * When used in Bndtools, bnd will now automatically try to attach the source of an OSGi bundle.
  * Adding and removing of bundles via the menu or drag and drop will now not destroy the format
    of the maven file. It will try to keep the file in the same format including comments.
  The features have been [documented](https://bnd.bndtools.org/plugins/maven.html).
* Launchpad is a new comprehensive testing framework integrated with the Workspace model of Bndtools. It
  has been [documented](https://bnd.bndtools.org/chapters/315-launchpad-testing.html).


## Bnd Command Line

* TBD

## Documentation

* TBD

## Bnd Maven Plugins

* TBD

##  Bnd Gradle Plugins

* TBD

## Backward compatibility

* TBD

## Known Issues

* None at this time.
