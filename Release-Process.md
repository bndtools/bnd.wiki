This is a description of the release process. This process can currently be executed by:

* Peter Kriens (primary) @pkriens 
* BJ Hargrave @bjhargrave 
* Neil Bartlett @njbartlett 
* Raymond Auge @rotty3000
* Peter Kirschner @peterkir
* Christoph Rüger @chrisrueger

# TOC

* [Credentials Requirements](#credential-requirements)
* [Binary Repos](#binary-repos)
* [Github Repository](#github-repository)
* [Classic branch](#classic-branch)
* [Building RC1](#building-rc1)
* [Building RC2 or RCx](#building-rc2-or-rcx)
* [Building final Release](#building-final-release)
* [Post Release build](#post-release-build)
  1. [Maven Central](#maven-central)
  2. [Github Release](#github-release)
  3. [Workspace repo](#workspace-repo)
  4. [Update JFrog P2 Repository](#update-jfrog-p2-repository)
  5. [Publish to Gradle Plugin Portal](#publish-to-gradle-plugin-portal)
  6. [Website](#website)
  7. [IntelliJ OSMORC Plugin](#intellij-osmorc-plugin)
  8. [Brew](#brew)
  9. [Eclipse Market Place](#eclipse-market-place)
  10. [Update Oomph Setups](#update-oomph-setups)

# Credentials Requirements

* [Maven Central Repository Sonatype](https://central.sonatype.com/) – You need to signup for an account.
[Create an API token](https://central.sonatype.com/usertoken). 
These credentials are expected to be in `~/.bnd/connection-settings.xml`

* JFrog – BJ, both Peter's and Chris can create you an account. All are admins on the JFrog repo.
* Github – account and bndtools/bnd organization rights are required
* Eclipse Marketplace – You need an account on [Eclipse Marketplace](https://marketplace.eclipse.org/content/bndtools-osgi-development-tool) / [edit entry](https://marketplace.eclipse.org/content/bndtools-osgi-development-tool/edit)

# Binary Repos

The binary repositories are hosted on JFrog Artifactory https://bndtools.jfrog.io/bndtools (JFROG). We use the following repos:

| Repository              | Description                                           |
|-------------------------|-------------------------------------------------------|
| [libs-release-local](https://bndtools.jfrog.io/bndtools/libs-release-local/)    | Bnd binary releases                          |
| [libs-snapshot-local](https://bndtools.jfrog.io/bndtools/libs-snapshot-local/) | Continuous integration of all snapshots binaries |
| [update-latest](https://bndtools.jfrog.io/bndtools/update-latest/) |  A virtual P2 repository on the `libs-release-local` latest version and prior versions |
| [update-rc](https://bndtools.jfrog.io/bndtools/update-rc/) |  A virtual P2 repository on the `libs-release-local` latest release candidates |
| [update-snapshot](https://bndtools.jfrog.io/bndtools/update-snapshot/) | A virtual P2 repository on the `libs-snapshot-local` latest `master` builds|
| [bnd-build](https://bndtools.jfrog.io/bndtools/bnd-build/) | A maven repository providing certain build dependencies including the Eclipse version used to compile Bndtools|
| [bnd-test-p2](https://bndtools.jfrog.io/bndtools/bnd-test-p2/) | A virtual P2 repository used in testing P2 repository support in the build|

The `update-*` virtual P2 repository configurations must be updated for each release to reference the proper version of the `org.bndtools.p2` artifact which contains the P2 repository contents.

On OSS Sonatype there is a staging repository (STAGING) created to get the artifacts on Maven Central after a successful release process is done on JFROG. This is a partly manual process.

# Github Repository

All code is stored on Github in https://github.com/bndtools/bnd (BNDREPO). The normal development takes place on the `master` branch. Changes are merged via _PRs_. PRs are automatically built with [Github Actions](https://github.com/bndtools/bnd/tree/master/.github/workflows) for verification but do not release binaries. A commit on `master` is automatically released to `libs-snapshot-local` for any successful build. A commit on the `next` branch is also released to the `libs-snapshot-local` repository for a release candidate (RC) but to `libs-release-local` for a final release.

# Summary

<img width="504" alt="image" src="https://user-images.githubusercontent.com/200494/73195185-b7ba6000-412d-11ea-879c-bbf8d89361da.png">

This process describes the steps to go from V1 to V2, where V1 and V2 are valid OSGi versions with a MAJOR.MINOR.MICRO for (no qualifier). 

For example, let's say you want to release `7.3.0`: 
- V1 would be `7.3.0`
- V2 would be `7.4.0`. 

This release process is not an atomic process, it can take a few weeks. During these weeks, a number of _release candidates_ (RCx) are provided for the users to test against. 

First, the `master` and `next` branch are prepared for a release cycle. The `master` branch is moved from V1-SNAPSHOT to V2-SNAPSHOT while the `next` branch still uses the version V1-SNAPSHOT. The branches are properly tagged and build, this is detailed later in a checklist. Their build output will go to `libs-snapshot-local` but `master` will now build a new snapshot version `V2-SNAPSHOT` and `next` will build the `V1-SNAPSHOT`. 

During this period fixes are being made on `master`. If these fixes are deemed crucial enough to include in the current release cycle then they are _cherry picked_ on `next`. In principle, about once every other week a new release candidate is made available for the end users. 

For P2 users (Bndtools), a virtual P2 repository is available for `master` on `update-snapshot` and for `next` on `update-rc`.

Every new RC is properly tagged in BNDREPO from the `next` branch with V1.RC1, V1.RC2, etc.

At the big day when the last RCx has been approved, the `next` branch is adjusted to not generate a snapshot but an actual _release_ without the SNAPSHOT modified. The branch is adjusted to generate V1, tagged and pushed. With the Github actions workflow, this will build the `next` branch in `libs-release-local`. After this release is approved, the releaser will copy the V1 release artifacts from `libs-release-local` to STAGING, while properly signing the files. STAGING is then closed and, if no errors are detected, released to Maven Central via the Sonatype Nexus.

# Classic branch

We're maintaining a classic branch that is similar to master. Its purpose is to provide the runtime libraries on Java 1.8; it does not support the plugins. It will only be updated on special request and/or if we find very security issues.

The release cycle is identical as described in the next section where the function of the master branch is replaced by the classic branch and the steps to update plugins and other artifacts except the bundles are skipped.

# building RC1

Make sure `master` is fully committed and it builds properly.

```script
git checkout master
git pull
```
Set `next` branch to state of `master` branch.

```script
git branch --force next master
```

Execute the `release.sh` script for the next steps:

```script
# Step 1: On master, prepare for V2 development stream
.github/scripts/release.sh --mode first-rc --release-version V1 --next-version V2 --rc 1
```

<details><summary>Result: The `release.sh` script will do the following and output instructions what to do next:</summary>

* In `cnf/build.bnd` change `base.version` to V2.
* Update `biz.aQute.bndlib/src/aQute/bnd/osgi/About.java` to add V2 and change `CURRENT` to point to the new version. The package version in `biz.aQute.bndlib/src/aQute/bnd/osgi/package-info.java` will need bumping as a result.
* Update `maven-plugins/bnd-plugin-parent/pom.xml`, in the `<properties>` element from `<revision>V1-SNAPSHOT</revision>` to `<revision>V2-SNAPSHOT</revision>`.
* Update `gradle-plugins/README.md`, replace V1 to V2. (Multiple times!)
* Update `gradle-plugins/gradle.properties`from `bnd_version: V1-SNAPSHOT` to `bnd_version: V2-SNAPSHOT`.
* Create `biz.aQute.bndlib/src/aQute/bnd/build/V2.bnd` file for the V2 version and set the `__versiondefaults__` property in it to V2. Make sure to copy the previous content!

Output example:

```
--rc 1
[INFO] ==========================================
[INFO] Mode: First Release Candidate
[INFO] Release Version (V1): V1
[INFO] Next Version (V2): V2
[INFO] RC Number: 1
[INFO] ==========================================

[INFO] Step 1: Preparing master branch for V2 (V2)
[INFO] ------------------------------------------
[INFO] Updating cnf/build.bnd
[INFO] Updating biz.aQute.bndlib/src/aQute/bnd/osgi/About.java
[INFO] Updating biz.aQute.bndlib/src/aQute/bnd/osgi/package-info.java
[INFO] Updating maven-plugins/bnd-plugin-parent/pom.xml
[INFO] Updating gradle-plugins/gradle.properties
[INFO] Updating gradle-plugins/README.md
[INFO] Creating biz.aQute.bndlib/src/aQute/bnd/build/V2.bnd

[INFO] Master branch changes complete.
[INFO] 
[INFO] Next steps for master branch:
[INFO]   1. Review changes with: git diff
[INFO]   2. Commit: git add . && git commit -m 'build: Start V2 stream'
[INFO]   3. Tag: git tag -s V2.DEV
[INFO]   4. Build and verify:
[INFO]        ./gradlew clean :gradle-plugins:clean
[INFO]        ./mvnw --file=maven-plugins clean
[INFO]        ./gradlew :build
[INFO]        ./gradlew :gradle-plugins:build
[INFO]        ./mvnw --file=maven-plugins install
[INFO]   5. Push: git push origin master V2.DEV
[INFO] 
[INFO] After pushing master, prepare the 'next' branch:
[INFO]   git checkout next
[INFO]   release.sh --mode prepare-next --release-version V1 --next-version V2 --rc 1

[INFO] Script completed. Please review the changes before committing.
```
</details>

Note: Depending on your git setup `git push origin` could also mean `git push upstream`.

You can look at a past sample [PR](https://github.com/bndtools/bnd/pull/5772/files)

* Create a new V2 wiki `Changes in V2` page, e.g. https://github.com/bndtools/bnd/wiki/Changes-in-V2. Don't forget to add this to the wiki home page.

* Update JFROG for V2. 
  * The [update-snapshot](https://bndtools.jfrog.io/ui/admin/repositories/virtual/update-snapshot/edit) P2 repository must be changed to point to the new SNAPSHOT P2 artifact. 
   * Make sure the **Local Repository** is `libs-snapshot-local` and the **Path Suffix** is `org/bndtools/org.bndtools.p2/V2-SNAPSHOT/org.bndtools.p2-V2-SNAPSHOT.jar!`.
   * The **P2 Repository* does not have to be set


Prepare the `next` branch.

```script
git checkout next
```

Execute the `release.sh` script again:

```script
# Step 2: On next, prepare for V1-RC1 release
.github/scripts/release.sh --mode prepare-next --release-version V1 --next-version V2 --rc 1
```

<details><summary>Result: The `release.sh` script will do the following and output instructions what to do next:</summary>

Note: In the paragraphs below, `RC1` can be any desired Maven version qualifier.

* Update `gradle.properties`:  Set `bnd_version=[V1-RC,V2)`. For example, `bnd_version=[6.1.0-RC,6.2)`. This locks down to the current version of the Gradle plugin used to build. `RC` is used without a following number.
* Update `cnf/build.bnd` to uncomment `#-snapshot:` and change to `-snapshot: RC1`.
* Update `maven-plugins/bnd-plugin-parent/pom.xml` to replace `-SNAPSHOT` with `-RC1` in the `<properties>` element,  `<revision>V1-SNAPSHOT</revision>`: `<revision>V1-RC1</revision>`.
* Update `gradle-plugins/gradle.properties` to replace `-SNAPSHOT` with `-RC1` in `bnd_version: V1-SNAPSHOT`: `bnd_version: V1-RC1`.

Output example:

```
[INFO] ==========================================
[INFO] Mode: Prepare Next Branch for RC
[INFO] Release Version (V1): V1
[INFO] Next Version (V2): V2
[INFO] RC Number: 1
[INFO] ==========================================

[INFO] Preparing next branch for V1.RC1 (V1-RC1)
[INFO] ------------------------------------------
[INFO] Updating gradle.properties
[INFO] Updating cnf/build.bnd
[INFO] Updating maven-plugins/bnd-plugin-parent/pom.xml
[INFO] Updating gradle-plugins/gradle.properties

[INFO] Changes complete.
[INFO] 
[INFO] Next steps:
[INFO]   1. Review changes with: git diff
[INFO]   2. Commit: git add . && git commit -m 'build: Build Release V1.RC1'
[INFO]   3. Tag: git tag -s V1.RC1
[INFO]   4. Push: git push --force origin next V1.RC1
[INFO] 
[INFO] After pushing, update JFROG manually (see release process documentation).
[INFO] 
[INFO] To see changes since last release:
[INFO]   git shortlog V1.DEV..next --no-merges

[INFO] Script completed. Please review the changes before committing.
```
</details>

* Update JFROG for the build. The [update-rc](https://bndtools.jfrog.io/ui/admin/repositories/virtual/update-rc/edit) P2 repository must be changed to point to the RC P2 artifact.
  * Make sure to remove all of the previous releases.
  * Add **Local Repository** to `libs-release-local` and **Path Suffix** to `org/bndtools/org.bndtools.p2/V1-RC1/org.bndtools.p2-V1-RC1.jar!`. 

* Verify that that the Wiki changes are updated. The following command is useful to see the changes since the last release.

```script
git shortlog V1.DEV..next --no-merges
```

# building RC2 or RCx

When there are changes on `master` that should be incorporated on the next release candidate they should be cherry picked on `next`. 

```script
git checkout next
git cherry-pick ...
```

Execute the `release.sh` script again:

```script
# Subsequent RC: Update to V1-RC2
.github/scripts/release.sh --mode next-rc --release-version V1 --rc 2
```

<details><summary>Result: The `release.sh` script will do the following and output instructions what to do next:</summary>

* Update `cnf/build.bnd` to change `-snapshot: RC1` to `-snapshot: RC2`.
* Update `maven-plugins/bnd-plugin-parent/pom.xml` to replace `-RC1` with `-RC2` in `<revision>V1-RC1</revision>`: `<revision>V1-RC2</revision>`.
* Update `gradle-plugins/gradle.properties` to replace `-RC1` with `-RC2` in `bnd_version: V1-RC1`: `bnd_version: V1-RC2`.

Output example:

```
[INFO] ==========================================
[INFO] Mode: Next Release Candidate
[INFO] Release Version: V1
[INFO] New RC Number: 2
[INFO] ==========================================

[INFO] Updating next branch from RC1 to RC2
[INFO] ------------------------------------------
[INFO] Updating cnf/build.bnd
[INFO] Updating maven-plugins/bnd-plugin-parent/pom.xml
[INFO] Updating gradle-plugins/gradle.properties

[INFO] Changes complete.
[INFO] 
[INFO] Next steps:
[INFO]   1. Review changes with: git diff
[INFO]   2. Commit: git add . && git commit -m 'build: Build Release V1.RC2'
[INFO]   3. Tag: git tag -s V1.RC2
[INFO]   4. Push: git push origin next V1.RC2
[INFO] 
[INFO] After pushing, update JFROG manually (see release process documentation).
[INFO] 
[INFO] To see changes since last release:
[INFO]   git shortlog V1.DEV..next --no-merges

[INFO] Script completed. Please review the changes before committing.
```

</details>

* Update JFROG again for the build. The [update-rc](https://bndtools.jfrog.io/bndtools/update-rc/) P2 repository must be changed to point to the RC P2 artifact. `local://libs-release-local/org/bndtools/org.bndtools.p2/V1-RC2/org.bndtools.p2-V1-RC2.jar!`. Make sure not to remove any of the previous V1 RC releases.
* Verify that that the Wiki changes are updated

```script
git shortlog V1.DEV..next --no-merges
```

# building final Release

Switch to next branch and cherry pick commits as needed.

```script
git checkout next
git cherry-pick ...
```

Execute the `release.sh` script again:

```script
# Final release of V1
.github/scripts/release.sh --mode release --release-version V1
```

<details><summary>Result: The `release.sh` script will do the following and output instructions what to do next:</summary>


* Update `cnf/build.bnd` to change `-snapshot: RCx` to `-snapshot:` (empty value).
* Update `maven-plugins/bnd-plugin-parent/pom.xml` to remove `-RCx` in `<revision>V1-RCx</revision>`: `<revision>V1</revision>`.
* Update `gradle-plugins/gradle.properties` to remove `-RCx` in `bnd_version: V1-RCx`: `bnd_version: V1`.

Output example:

```
[INFO] ==========================================
[INFO] Mode: Final Release
[INFO] Release Version: V1
[INFO] ==========================================

[INFO] Updating next branch for final release
[INFO] ------------------------------------------
[INFO] Updating cnf/build.bnd
[INFO] Updating maven-plugins/bnd-plugin-parent/pom.xml
[INFO] Updating gradle-plugins/gradle.properties

[INFO] Changes complete.
[INFO] 
[INFO] Next steps:
[INFO]   1. Review changes with: git diff
[INFO]   2. Commit: git add . && git commit -m 'build: Build Release V1'
[INFO]   3. Tag: git tag -s V1
[INFO]   4. Push: git push origin next V1
[INFO] 
[INFO] After the push, the release will be built and released into libs-release-local.

[INFO] Script completed. Please review the changes before committing.
```

</details>

After the push, the release will be built and released into the [libs-release-local](https://bndtools.jfrog.io/bndtools/libs-release-local/) repository. 

Also all artifacts will be signed and automatically uploaded to Sonatype Maven Central Publisher Portal in a pending state. 
But the final release to Maven Central must happen manually in Sonatype.

# Post Release build

## Maven Central

In Sonatype there are 2 deployments with the same timestampe for the 2 namespaces:
- biz.aQute
- org.bndtools

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/b6467d4f-a9fe-4396-9d5b-9773c07e6f1a" />

After the upload there is a validation process and if successful displaying the VALIDATED label in the deployments list.
You can also validate the deployments via shell by calling the `sonatype-status.sh` script with the deployment id (from CI canonical build/log file).

```bash
$ .github/scripts/sonatype-status.sh --deployment-id d8893caf-e811-4879-a670-83083133d1f9 --diff
Checking release deployment status ...
  Deployment ID: d8893caf-e811-4879-a670-83083133d1f9
  Status URL: https://central.sonatype.com/api/v1/publisher/status
Deployment state: VALIDATED
Deployment validated (awaiting manual publishing).
Running --diff artifact existence check against Maven Central (using deployment files) ...

--diff summary
  Total deployment jars: 120
  Checked existence: 120
  Exists: 120
  Missing: 0
  Skipped: 0
    No previous version: 0
    Missing in previous version: 0
    Unrecognized filename pattern: 0
```

If you are satisfied with the diff, publish the uploaded namespaces in the following order 

(Mind that Sonatype Maven Central publishing can take up to several hours - blue PUBLISHING label)

1. select namespace `biz.aQute` and accept the 'Publish Confirmation' dialog and press `Publish`
    Dialog is mentioning that published artifacts are not modifieable or removeable.
    When issues appear in release versions as fix a newer/higher version has to be published

    <img width="395" alt="image" src="https://github.com/user-attachments/assets/f75c0fb4-58c1-4228-b1a9-196c29ea2a0f" />

2. select namespace `org.bndtools`  and accept the 'Publish Confirmation' dialog and press `Publish`

    <img width="393" alt="image" src="https://github.com/user-attachments/assets/a2937af9-31b3-48ac-8146-720e3ffffab9" />

Before continuing to the next step - wait for successful publish completion - visible on green PUBLISHED label

## GitHub Release

_Do this after the release is published to Maven Central so dependabot does not send out PRs against the new version before it is available from Maven Central._

Go to `https://github.com/bndtools/bnd/releases/tag/V1` and create a GitHub Release for the `V1` tag. Set the release title to 

`Bnd/Bndtools V1`

and set the description to include a link the the release wiki page 

`See [Release Notes](https://github.com/bndtools/bnd/wiki/Changes-in-V1).`

## Workspace repo

We need to create a branch in the <https://github.com/bndtools/workspace> repo which holds the workspace template for the just released version of Bndtools. The name of the branch is the major.minor version of the release.

## Update JFrog P2 repository

The [update-latest](https://bndtools.jfrog.io/ui/admin/repositories/virtual/update-latest/edit) P2 repository must be updated to add the new release P2 artifact. `local://libs-release-local/org/bndtools/org.bndtools.p2/V1/org.bndtools.p2-V1.jar!`. 

Example UI:

![image](https://github.com/user-attachments/assets/34e7d28e-5952-441f-a9f8-e520915a5a8e)

* Under `Local Repository`, select libs-release-local
* Add the `/org/bndtools/org.bndtools.p2/V1/org.bndtools.p2-V1.jar!` as Path Suffix
* Verify it is added to the list below. Make sure not to remove any of the previous releases.
* DO NOT USE `P2 Repository URL`!
* [Save] the page. Save button is at right-bottom of page!

### Publish to Gradle Plugin portal

After the release is available in Maven Central, we publish the Gradle Plugins to https://plugins.gradle.org/search?term=biz.aQute

We use a Github Actions Workflow: https://github.com/bndtools/bnd/actions/workflows/gradle_plugin_release.yml

This action will work on the `next` branch at the `V1` tag.
Make sure the `gradle.publish.key` and `gradle.publish.secret` Gradle properties (from the Gradle Plugin Portal) are set in `~/.gradle/gradle.properties`. 

## Master branch baselining and Release documentation

We use a Github Action: https://github.com/bndtools/bnd/actions/workflows/postrelease.yml for 

- Updating baselining in the master branch
- Adding bnd Release Documentation

This `postrelease.yml` does the following (which you NOT have to do manually. We just write it here to document the manual steps)

<details><summary>Details of the postrelease.yml workflow</summary>

### Updating baselining in the master branch

After the release is available from Maven Central, we must update the baselining in the master branch. 

* Update `baseline.version` in `cnf/build.bnd` to V1.
* If the V1 release added new artifacts which weren't in the previous release and that should be baselined, edit `cnf/ext/baseline.mvn` to add references to the new artifacts and edit the artifact's project's `bnd.bnd` file to add `-baseline: *` so that the project will now baseline.

Any baselining problems which show up in the master branch after updating the baselining information must be addressed.

### Adding bnd Release Documentation

* Checkout the `next` branch.
* `cd docs`
* Edit `_config.yml` setting the properties:
  ```
  releasename: V1
  baseurl: /releases/V1
  ```
  replacing `V1` for the actual version
  
  **Note:** Make sure to leave `baseurl` unset in the `master` branch.

* Build the site using `bundle exec jekyll build`. If you don't have the Ruby Gems installed, run `./build.sh` to install them and build the site.
* Checkout the `master` branch. This will leave the generated contents in `_site` in place.
* Make a new folder `releases/V1`.
* Copy the generated contents in `_site` into the new `releases/V1` folder. Make sure to remove all non-`.html` files that are in the `releases/V1` folder. Also remove the `releases/V1/releases` folder.
* `git add releases/V1`
* `git restore _config.yml`
* Commit and make a pull request.

</details>

## Update version in README.md

- Update any versions to V1 in https://github.com/bndtools/bnd/edit/master/README.md
- if not already done do the same for docs (and any other places which mention the previous version, e.g. using a full text search and replace)

## Website

Edit [the installation page](https://github.com/bndtools/bndtools.github.io/blob/master/installation.md) to reflect the new release. That is, update the enhancements, known issues, and the link to the page with the changes.

## Intellij OSMORC Plugin

Create a YouTrack bug report to update the version. See https://youtrack.jetbrains.com/issue/IDEA-232978

## Brew

**Brew is automatically handled**, it updates the formula when a new version in published to Maven Central after max 3 hours!

For changes to the recipe, you need a personal access token to update brew. A personal access token can be created with: `https://github.com/settings/tokens/new?scopes=gist,public_repo&description=Homebrew`

<details><summary>Script</summary>

```script
export HOMEBREW_GITHUB_API_TOKEN=<personal access token>
export RELEASE=V1
brew bump-formula-pr --url="https://search.maven.org/remotecontent?filepath=biz/aQute/bnd/biz.aQute.bnd/${RELEASE}/biz.aQute.bnd-${RELEASE}.jar" bnd
```

</details>

## Eclipse Market Place

You can edit the [Eclipse Marketplace entry for Bndtools](https://marketplace.eclipse.org/content/bndtools-osgi-development-tool/edit) here:

    https://marketplace.eclipse.org/content/bndtools-osgi-development-tool/edit

* Verify the supported platforms and Eclipse releases.
* Update the version number to V1


## Update Oomph Setups

Update the oomph setup scripts and P2 Repos for the org.bndtools.p2 bundle:

- https://bndtools.org/bndtools.p2.repo/V1/
- and make sure that it is also available under - https://bndtools.org/bndtools.p2.repo/latest/

Check and update oomph Setups, which are referenced on the bndtools https://bndtools.org/installation.html page.
- https://bndtools.org/bndtools.p2.repo

TODO Document the process