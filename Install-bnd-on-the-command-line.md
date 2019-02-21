This page describes how to use bnd from the command line. If you run on macOS, you can use brew to install bnd:

    $ brew install bnd

After this, you can run bnd from the command line

    $ bnd version
    3.4.0.201707252008

Otherwise you have to download bnd and start it with Java. You should download bnd from [Maven Central][1] or from [OSSRH Snapshot Repository][2] (select the latest version). 

Once you've downloaded, you can run this file from the command line:

    C:/> java -jar biz.aQute.bnd.jar version
    3.4.0.201707252008

You could place this in a .bat file like:

    @java -jar biz.aQute.bnd.jar %1 %2 %3 %4 %4 %6 %7 %8 %9

[1]: http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22biz.aQute.bnd%22%20AND%20a%3A%22biz.aQute.bnd%22
[2]: https://oss.sonatype.org/content/repositories/snapshots/biz/aQute/bnd/biz.aQute.bnd/