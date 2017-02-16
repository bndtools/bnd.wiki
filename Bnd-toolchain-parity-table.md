BND is the defacto library for building OSGi bundles. There are a number of different build tools which use bnd under the hood.

However, what is not often not evident is the set of high level, OSGi related development features each of these build tools supports. The high level features we're referring to are things like baseline, resolving, exporting, etc.

|Feature            | Bnd gradle  | Bnd gradle (NW) | Bnd Maven plugin(s) | Apache Maven Bundle Plugin(s) |
| ---               | ---         | ---             | ---                 | ---                           |
| create bundle     | Yes         | Yes             | Yes                 | Yes                           |
| baseline          | Yes         | Yes             | Yes                 | Yes                           |
| integration test  | Yes         | No              | Yes                 | No                            |
| resolve           | Yes         | No              | Yes                 | No                            |
| run               | Yes         | No              | No                  | No                            |
| create index      | No          | No              | Yes                 | No                            |
| export executable | Yes         | No              | Yes                 | No                            |
| export runbundles | Yes         | No              | No                  | No                            |