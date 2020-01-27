# Release Process

This is a description of the release process. This process can currently be executed by:

* BJ Hargrave (primary)
* Neil Bartlett
* Raymond Auge
* Peter Kriens

## Credentials

* [OSS Nexus Sonatype](https://oss.sonatype.org/) – You need to ask for an account [via JIRA](https://issues.sonatype.org/browse/OSSRH-54717). Use a user token created via `Profile`. These credentials are expected to be in `~/.bnd/connection-settings.xml`

```
<server>
   <id>https://oss.sonatype.org</id>
   <username>USERNAMETOKEN</username>
   <password>USERPASSWORDTOKEN</password>
   <verify>false</verify>
   <trust></trust>
</server>
```
* JFROG – ??? Not sure how to create an account?
* Github – You need an account n Github
* Eclipse – You need an account on Eclipse Marketplace

## Binary Repos

The primary binary repositories are hosted on JFrog Artifactory https://bndtools.jfrog.io/bndtools (JFROG). JFROG supports the following repos:

* `libs-release-local` – Official bnd binary releases
* `libs-snapshot-local` – Continuous integration of snapshots binaries
* `update-latest` –  A virtual P2 repository on the `libs-release-local` latest version
* `update-rc` –  A virtual P2 repository on the `libs-snapshot-local` latest release candidate
* `update-snapshot` – A virtual P2 repository on the `libs-snapshot-local` latest `master` builds

On OSS Sonatype there is a staging repository (STAGING) created to get the artifacts on Maven Central after a successful release process is done on JFROG. This is a partly manual process.

## Github Repository

All code is stored on Github in https://github.com/bndtools/bnd (BNDREPO). The normal development takes place on the `master` branch. Changes are merged via _PRs_. PRs are automatically built with [Github Actions](https://github.com/bndtools/bnd/tree/master/.github/workflows) for verification but do not release binaries. A commit on `master` is automatically released to `libs-snapshot-local` for any successful build. A commit on the `next` branch is also released to the `libs-snapshot-local` repository for a release candidate (RC) but to `libs-release-local` for a final release.

## Summary

<img width="504" alt="image" src="https://user-images.githubusercontent.com/200494/73194651-d2d8a000-412c-11ea-96f6-67e7d42438e8.png">

This process describes the steps to go from V1 to V2. This is not an atomic process, it can take a few weeks. During these weeks, a number of _release candidates_ (RC) are provided for the users to test against. 

First, the `master` and `next` branch are prepared for a release cycle. The `master` branch is moved from V1-snapshot-DEV to V2-snapshot-DEV while the `next` branch is set to to V2-snapshot-RC1. The branches are properly tagged and build, this is detailed later in a checklist. Their build utput will go to `libs-snapshot-local` but `master` will now build a new snapshot version `V2-snapshot-DEV` and `next` will build the `V1-snapshot-RC1`. 

During this period fixes are being made on `master`. If these fixes are deemed crucial enough to include in the current release cycle then they are _cherry picked_ on next. In principle, about once every other week a new release candidate is made available for the end users. For P2 users (Bndtools), a virtual P2 repository is available for `master` on `update-snapshot` and for `next` on `update-rc`.

Every new RC is properly tagged in BNDREPO with V0-RC1, V0-RC2, etc.

At the big day when the last RCx has been approved, the `next` branch is adjusted to not generate a snapshot but an actual release. The branch is adjusted to generate V1-REL, tagged and pushed. This will build the `next` branch in `libs-release-local`. After this release is approved, the releaser will copy the V1 release artifacts from `libs-release-local` to STAGING, while properly signing the files. STAGING is then closed and, if no errors are detected, released to Maven Central via the Sonatype Nexus.

## Preparation First Release Candidate

    master$ pull
    master$ git branch -f next master

* In `gradle.properties` change `bnd_base_version` to V1
* Update `aQute.bnd.osgi.About` to add V1
* Update  `maven/pom.xml` from `<revision>V0-SNAPSHOT</revision>` to `<revision>V1-SNAPSHOT</revision>`
* biz.aQute.bnd.gradle/README.md, replace V0 to V1
* biz.aQute.bnd.reporter/bnd.bnd, replace V0 to V1

Build master and push:

   master$ git add .
   master$ git commit -m "Prepare RC1 for V0"
   master$ ./gradlew clean build
   master$ ./gradlew :maven:deploy
   master$ git tag -s V1-DEV                               # necessary? purpose?
   master$ git push origin master V1-DEV

* Create a new V1 wiki `Changes in V1` page, e.g. https://github.com/bndtools/bnd/wiki/Changes-in-V1. Don't forget to add this to the home page

Prepare the `next`branch.

   master$ git checkout next
   next  $

* Update `gradle.properties`:  Set `bnd_plugin=biz.aQute.bnd:biz.aQute.bnd.gradle:V0+`
```
   next  $ git tag -s V0-RC1
   next  $ git push next V0-RC1
```
* Update JFROG for RC1. The `update-rc` repository virtual P2 must point to `libs-snapshot-local/V0-snapshot`
* Verify that that the Wiki changes are updated
```
    next $ git shortlog V0.DEV..HEAD --no-merges
```

## RC2...

When there are changes on `master` that should be incorporated on the next release candidate they should be cherry picked on `next`. 

    next  $ git cherry-pick ...
    next  $ git tag -s V0-RCx
    next  $ git push origin master V0-RCx

* Verify that that the Wiki changes are updated
```
    next $ git shortlog V0.DEV..HEAD --no-merges
```

## Release

* Comment out the `-snapshot` in `cnf/build.bnd`
* Remove `-SNAPSHOT` from `maven/pom.xml` version

    next  $ git add .
    next  $ git commit -m "Release V0"
    next  $ git tag -s V0-REL
    next  $ git push origin next V0-REL


After the push the release will be build into the `libs-release-local` repository. 

## Post Release

### Maven Central

The next step is to sign and publish them on Maven Central.

    next  $ bnd -t nexus -u https://oss.sonatype.org/service/local/staging/deploy/maven2/ sign -f https://bndtools.jfrog.io/bndtools/libs-release-local/ -i /V0/ 

* Verify the Maven Nexus repo on https://oss.sonatype.org in the staging repositories
* Close the repository
* Release the repository

### Website

Edit [the installation page](https://github.com/bndtools/bndtools.github.io/blob/master/installation.md) to reflect the new release. I.e. update the enhancements, known issues, and the link to the page with the changes.

### Brew

You need a personal access token to update brew. A personal access token can be created with: https://github.com/settings/tokens/new?scopes=gist,public_repo&description=Homebrew


    export HOMEBREW_GITHUB_API_TOKEN=<personal access token>
    export RELEASE=V0
    brew bump-formula-pr --url="https://search.maven.org/remotecontent?filepath=biz/aQute/bnd/biz.aQute.bnd/${RELEASE}/biz.aQute.bnd-${RELEASE}.jar" bnd

This creates a [PR](https://github.com/Homebrew/homebrew-core/blob/master/Formula/bnd.rb) for brew and that can take a few days.

### Eclipse Market Place

You can edit the [Eclipse Marketplace entry for Bndtools](https://marketplace.eclipse.org/content/bndtools-osgi-development-tool/edit) here:

    https://marketplace.eclipse.org/content/bndtools-osgi-development-tool/edit

* Verify the supported platforms and Eclipse releases.
* Update the version number to V0.REL

### bnd Documentation

??? script to run the documentation





