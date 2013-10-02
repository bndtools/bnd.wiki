bnd 2.2.0.REL [download][1] This page describes the changes since 2.1.0.REL.

Updated to commit e3dce61619 from  bnd 2.1.0.REL 80b8972cc3

* Improvements in the resolver
* Added remote searchable repositories interface (used for jpm)
* Baselining made solid and improved error reporting
* Added facilities to the error reporting to add file, location, context, header, etc
* Added macro that returns a used repository digest. This allows to uniquely identify to which repository content an artifact was compiled.
* Improvements in making generated jars less sensitive on time (bnd last modified, etc)
* Added a macro ${native_capability} that creates the osgi.native capability for the current environment.
* Allow Metatype annotations to be found on parent interfaces.
* Support for the registration of Callable instead of Runnable to capture the main thread.
* Update launcher and junit runner. Requires Java 5 minimum. 
* References URLs are not longer used for installs on windows.
* Added some special cases for Scala generated classes
* Added -strict version that does extra error checking. Strict will not be backward compatible; future versions might generate new errors in this mode.
* Added a -diffignore option to indicate headers that should be ignored for diffing (this is also used in the baselining).
* Added Require-Capability and Provide-Capability verification and help support
* Added -contract, for simplifying using OSGi contracts
* Updated to bndtools 2.1 project layout
* Improved the packaging to support the same class path setup as during debugging (no flattening).

Solved bugs: https://github.com/bndtools/bnd/issues?milestone=6&state=closed

[1]: https://bndtools.ci.cloudbees.com/job/bndtools.master/592/artifact/build/generated/p2/plugins/biz.aQute.bndlib_2.2.0.20130927-173417.jar