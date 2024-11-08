# Bnd/Bndtools 7.1.0

See the [Release](https://github.com/bndtools/bnd#release) section of the README for where to find Bnd/Bndtools.

This is a breaking release because we moved the code base to Java 17.

- [See Pull Requests](https://github.com/bndtools/bnd/pulls?q=is%3Apr+is%3Aclosed+updated%3A%3E2023-10-30+-label%3Adependencies) 

## Bndtools

* Bndtools now requires Eclipse 4.25 (2022-09) or later.
* added help buttons to various panels linking to the corresponding Website or manual page. 

### Templates 

* new [Template Fragments](https://bnd.bndtools.org/chapters/620-template-fragments.html) mechanism which allows more fine grained assembly of a new workspace. This new mechanism is the successor of the existing Workspace templates and also allows developers to contribute their own template fragments.

<img width="75%" alt="image" src="https://github.com/user-attachments/assets/3d64ae4a-cb04-4f7c-ae9e-5ff3378e6d88">


* updated ([bndtools.workspace.min](https://github.com/bndtools/bndtools.workspace.min/)) to OSGi R8. The project templates in [org.bndtools.templates.osgi](https://github.com/bndtools/bnd/tree/master/org.bndtools.templates.osgi) now expect this Workspace template.
* removed workspace template https://github.com/bndtools/workspace from the list of suggested templates during the **Create Workspace** dialog (If you wish to continue to use this template (for OSGi R7) you could add it to the list of `Raw Git clone Urls` manually under `Eclipse / Settings / Bndtools`)
* new Wizard for creating a [Java OSGi Service (api, impl, consumer)](https://bndtools.org/manual/templates-osgi-service.html) on the new [Project Templates](https://bndtools.org/manual/templates.html) section on the bndtools website. 



### Resolution View enhancements

<img width="75%" alt="image" src="https://github.com/bndtools/bnd/assets/188422/18f1615f-ab2b-4e6c-8791-05319c541a3a">

  * new search filter for Requirements and Capabilities
  * new filter to hide optional requirements
  * new filter to detect (_problematic_) capabilities which are exported by multiple bundles but with different package content (split package problem)
  * show number of current results (after filtering) for Requirements and Capabilities
  * Copy to clipboard via `Ctrl / Cmd + C` for Requirements and Capabilities which copies their tooltip contents. This helps during debugging and communicating with others about it.
  * updated website about [Resolutions View](https://bndtools.org/manual/resolution-view.html)
  * Double Clicking on an entry of the ResolutionsView (Requirements and Capabilities) now opens the Advanced Search of Repository Browser in the "Other" tab and prefills the fields for namespace and filter.

**Tip:** Did you know you can drag&drop selected entries from Resolutions View e.g. Requirements to the **Customize imports** panel of the .bnd-editor? This can become quite handy when you want to declare some requirements of a bundle as `resolution:=optional`.


### .bndrun View

* You can click **Resolve** multiple times now to keep multiple resolution results open. Can be useful to compare different resolution attempts.
* improved handling of versions which are added a bundle is added to `-runrequires` or `-runbundles` via drag&drop or added in the dialog. 
* The debug output of **Resolution Failure result panel** was extended

<img width="50%" alt="image" src="https://github.com/bndtools/bnd/assets/188422/1778886f-c923-4e29-8e09-1ff5045b4a99">

<img width="50%" alt="image" src="https://github.com/bndtools/bnd/assets/188422/02015e41-f0c2-45a4-acee-222e83dd6db9">


  * a shorter summary at the top trying to better explain what could not be resolved 
  * a section explaining when some bundles were blacklisted on the `-runblacklist` and prevented resolution 
  * `Uses constraint violation` are now logged which have been igored incorrectly before, allowing better debugging of resolver wiring (see [example](https://github.com/bndtools/bnd/pull/6117#issuecomment-2106394591))
  * The _Unresolved Requirements_ list now has a search bar for filtering the list. This can help searching for clues based on the error message above.

<img width="50%" alt="image" src="https://github.com/bndtools/bnd/assets/188422/7ad070a4-3c62-45d2-8986-621c1275a01a" />



### Repository Browser

  * double clicking on a result entry of an Advanced search (e.g. filter by package name) now opens the jar-file of the bundle. this is now same behavior as double clicking on a bundle-version in the repository browser without advanced search filtering 
  * added **Copy to Clipboard** submenu (Right-click on a Repository) for different kinds of information 
<img width="50%" alt="image" src="https://github.com/bndtools/bnd/assets/188422/3a4cbcd5-9716-4d8a-a960-b38848acf514" />

  * add **Update Revisions** submenu (Right-click on a Repository), This allows to increase versions of a full `central.mvn` maven index file (in `cnf` folder). Similar functionality already exists if you right-click on a single RepoBundle-Revision entry, but this one here does it for the whole repository. This basically brings the [MbrCommand](https://github.com/bndtools/bnd/blob/master/biz.aQute.bnd/src/aQute/bnd/main/MbrCommand.java) e.g. `bnd mbr update -s micro` to the bndtools UI. It also supports a _dry-run_ which copies the result to the clipboard without updating the `central.mvn` index file.

<img width="50%" alt="image" src="https://github.com/bndtools/bnd/assets/188422/1af44468-5df3-4f4a-bf78-02f8ec3f3d8f" />




## BndEditor for cnf/build.bnd Plugin Management improved

* Plugins are now displayed and editable via dialog if defined via merged properties (e.g. `-plugin.0.Main`, `-plugin.1.Testing` etc.)
* added 2 Repository Plugins to the _Add-Plugin_ dialog (`POMRepository` and `P2Repository`)
* See [PR](https://github.com/bndtools/bnd/pull/6069) for details

<img width="50%" alt="image" src="https://github.com/bndtools/bnd/assets/188422/98b9d69d-6be0-4e26-aa33-10171f5c7a3a">

<img width="50%" alt="image" src="https://github.com/bndtools/bnd/assets/188422/f53fe95d-c774-4bed-9693-36279404ce65" />

<img width="50%" alt="image" src="https://github.com/bndtools/bnd/assets/188422/2d0d883b-447a-40b2-8a3f-a1fe2b538744" />

## Tagging of repositories

* a new [tagging mechanism for repositories](https://bnd.bndtools.org/chapters/870-plugins.html#tagging-of-repository-plugins) in `build.bnd` has been [added](https://github.com/bndtools/bnd/pull/6116) which allows to assign a list of tags to a repository. This can be used for filtering repositories. One use case was to exclude the baseline repostory from resolution. 

### Bugfixes

* fixed bug in `Package browser / Right-click / Refactoring / Rename Package` which now works again
* fixed some race conditions error related to the JAR Editor (`Error creating temp folder for JAREditor`)
* fixed bug in [BndPomRepository](https://bnd.bndtools.org/plugins/pomrepo.html) which could not address an OSGi bundle by Maven GAV coodinates. This is now consistent with [MavenBndRepository](https://bnd.bndtools.org/plugins/maven.html) and fixes problems with `bnd.bnd` content like this, where a bundle is addressed by GAV instead of bsn:

```
-buildpath: \
	commons-cli:commons-cli;version=1.2.0,\

-includeresource: \
	@${repo;commons-cli:commons-cli;latest},\
```

* fixed a problem, that newly created Project Template projects required a Eclipse restart to show up in the New Bnd Project wizard. Now they show up immediately after creation
* fixed Source lookup during debugging for (usually non-OSGi) .jar files included via in bundle classpath (`-includeresource: ${repo;foo.bar;latest}; lib:=true`) (see #6165)



## Bndtools m2e

## Bnd

* New processing of files in `META-INF/services` [via textual annotations or automatic registration of services](https://bnd.bndtools.org/chapters/230-manifest-annotations.html#meta-infservices-annotations). The strategy can be controlled with the new [-metainf-services](https://bnd.bndtools.org/instructions/metainf-services.html) instruction.

* Added [handling of duplicate files](https://bnd.bndtools.org/instructions/includeresource.html#handling-duplicates) in `-includeresource` instruction, via the `-onduplicate` directive (`OVERWRITE`, `MERGE`, `SKIP`, `WARN`, `ERROR`). This can be useful if you are creating a bundle .jar from content of multiple other .jar files which contain files with the same name and path. 

* Improvement / Fix: `Import-Package` (coming from `Export-Package`) are not automatically added to generated Manifest anymore, if the export does not specify a version. This now conforms better to the [specification](https://docs.osgi.org/specification/osgi.core/8.0.0/framework.module.html#i3238802) which requires a version on exports. Notice that this results in different generated Manifests if exports do not specify a version. (PR #6270)

## Bnd Command Line

* TBD

## Documentation

* TBD

## Bnd Maven Plugins

* [bnd-maven-plugin](https://github.com/bndtools/bnd/blob/master/maven-plugins/bnd-maven-plugin/README.md#configuration-parameters-1): new option `deleteExistingManifest` to delete existing MANIFEST.MF (e.g. from previous build) which could have lead to surprising results when `process-classes` is executed multiple times.
* maven resolver plugin now prints more helpful output in verification-mode to help identifying problems. It shows the diff between current `-runbundles` and calculated bundles (Example: `Diff [org.osgi.service.cm;version='[1.6.1,1.6.2)'] exist in existing runbundles but missing in calculated runbundles`)

##  Bnd Gradle Plugins

## Backward compatibility

* All Bnd artifacts are built to run on Java 17 or later.
* Bndtools is built to run on Eclipse 4.25 (2022-09) or later. So Bndtools may not run on older versions of Eclipse.
* Bndtools m2e is built to run on Eclipse m2e 2.0.5 or later. So Bndtools m2e  may not run on older versions of Eclipse m2e.
* The Bnd Maven plugins require a minimum of Maven 3.3.9. The `bnd-generate-maven-plugin`'s poorly named goal `bnd-generate` has been renamed `generate`
* The Bnd Gradle plugins require a minimum of Gradle 7.3.
* The Bnd Gradle plugins and tasks underwent an update for 7.0. A number of previously deprecated conventions have been removed.

## Known Issues

* Windows 10 users: [Windows 10 Defender significantly slows down Eclipse](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443), reason being Windows 10 Defender scanning the JAR files. The problem has been reported to Microsoft [here](https://aka.ms/AA67uk5). Until then, a workaround to this problem is to add Eclipse root directory to Windows 10 Defender’s exclusion list, detailed steps are shared [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=548443#c28). 

    Note: This is not just an Eclipse issue on Windows 10. 

    See also [Bnd Tips for Windows users](https://bnd.bndtools.org/chapters/650-windows.html).
