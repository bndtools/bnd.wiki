This is a hotfix for [7.2.2](https://github.com/bndtools/bnd/wiki/Changes-in-7.2.2). 
Here we have reverted the Sonatype Publishing Code removal of 7.2.2 which turned out was not a good idea.

7.2.3 is basically a [7.2.1](https://github.com/bndtools/bnd/wiki/Changes-in-7.2.1) but with a slight difference:

- The Sonatype Release feature (`sonatypeMode = manual` or `sonatypeMode = autopublish`) will fail with an error by default `Deprecated Sonatype Publishing. This feature will be removed.`
- which will fail your build (if you using bnd workspace builds)
- affected were only users who already started using bnd workspace builds with `MavenBndRepository` and the `sonatypeMode`.

To continue using the Sonatype Publishing feature if you really need to, you can use `-fixupmessages.sonatype: "*Deprecated Sonatype Publishing*"` to suppress the error.

**WARNING:** The Sonatype Publishing feature will really go away in the future. Please stop using it and switch to alternative ways of publishing to Sonatype Central Publishing Portal, e.g. [using a script](https://bnd.bndtools.org/chapters/325-sonatype-central-portal.html). 

Sorry for the trouble to everybody who was affected by this.