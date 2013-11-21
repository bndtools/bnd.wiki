This page describes how to use bnd from the command line. If you run on MacOS or a *nix then you can use [jpm][1] to install the latest released version:

    $ sudo jpm install bnd

To install the latest staging version, you can do:

    $ sudo jpm install bnd@*

After this, you can run bnd from the command line

    $ bnd version
    2.3.0.20131118-174557

Unfortunately the jpm command line for Windows is not operational yet. You then have to download bnd and start it with Java. You should download bnd from [jpm][2] (select the latest master or staging version, and download from that revision page) or from [Cloudbees][3]. 

Once you've downloaded, you should have a file biz.aQute.bnd-#.#.#.jar. You can run this file from the command line line:

    C:/> java -jar biz.aQute.bnd-#.#.#.jar version
    2.3.0.20131118-174557

You could place this in a .bat file like:

    @java -jar biz.aQute.bnd-#.#.#.jar %1 %2 %3 %4 %4 %6 %7 %8 %9

[1]: http://jpm4j.org/#!/md/install
[2]: http://jpm4j.org/#!/p/osgi/biz.aQute.bnd
[3]: https://bndtools.ci.cloudbees.com/job/bnd.master/lastSuccessfulBuild/artifact/dist/bundles/biz.aQute.bnd/