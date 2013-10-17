This page describes the changes in bnd since the 2.1.0 release. This is the first time that the changes are described more accurately.

You can download the binaries from:

* [bundle-hub on Github][2]
* [Cloudbees continuous integration server][1] (build results are locked)
* [jpm4j][3] 

This build for the 2.2.0 release was updated to commit e3dce61619 from  bnd 2.1.0.REL 80b8972cc3

## Features Added

* _Baselining_ — Baselining made solid and improved error reporting
* _Resolver_ — Improvements in the resolver
* _Remote Searchable Repositories_ — Added remote searchable repositories interface (mainly used for jpm)
* _Errors_ — Added facilities to the error reporting to add file, location, context, header, etc
* _Time_ — Improvements in making generated jars less sensitive on time (bnd last modified, etc)
* _Native Capability_ — Added a macro ${native_capability} that creates the osgi.native capability for the current environment.
* _Metatype_ — Allow Metatype annotations to be found on parent interfaces.
* _Main Thread_ — Support for the registration of Callable instead of Runnable to capture the main thread.
* _Launcher_ — Update launcher and junit runner. Requires Java 5 minimum. 
* `-runnoreferences` — The `-runnoreferences` command (true or false) can set the use of reference urls for the launcher. By default, reference URLs are not longer used for installs on windows, the can lock files forever.
* _Scala_ — Added some special cases for Scala generated classes
* `-strict` — Added -strict version that does extra error checking. Strict will not be backward compatible; future versions might generate new errors in this mode.
* `-diffignore` — Added a `-diffignore` option to indicate headers that should be ignored for diffing (this is also used in the baselining).
* _Req/Cap_ — Added Require-Capability and Provide-Capability verification and help support
* `-contract` — Added -contract, for simplifying using OSGi contracts
* _Bndtools_ — Updated to bndtools 2.1 project layout
* _Package_ — Improved the packaging to support the same class path setup as during debugging (no flattening).
* `Repositories` - Added a Repositories bundle header to indicate which repositories were used to build the bundle. The parameters are the SHA of the repository (sort all member shas, remove duplicates, calculate their sha of their concatenation)

## Fixes
Solved bugs: https://github.com/bndtools/bnd/issues?milestone=6&state=closed

[1]: https://bndtools.ci.cloudbees.com/job/bndtools.master/592/artifact/build/generated/p2/plugins/biz.aQute.bndlib_2.2.0.20130927-173417.jar
[2]: https://github.com/bndtools/bundle-hub
[3]: http://jpm4j.org/#!/revisions/6D91B08D87F2C8F41E3BF1D5F67B21EBC876D063