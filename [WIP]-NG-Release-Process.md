# Next Generation Release Process

Starting point is the development on the master branch

## Phase 1: build RC1

Release process is started by pushing a tag `rel_{rel_ver}` e.g. `rel_7.3.1`
This triggers release workflow in build system and therefor the `release.sh` script

1. new branch for the release is created, with the name `rel_{rel_ver}` e.g. `rel_7.3.1`
2. change versions from `{prev_ver}-SNAPSHOT` to `{prev_ver}-RC1`
  1. in file `cnf/build.bnd` and `gradle.properties`, `gradle-plugins/gradle.properties` \
  update the property `bnd_version:` to `bnd_version: {rel_ver}-RC1`
  2. in file `maven-plugins/bnd-plugin-parent/pom.xml`
  update the tag `<revision>{prev_ver}-SNAPSHOT</revision>` to `<revision>{rel_ver}-RC1</revision>`
  3. verify build and deployments in
    1. JFrog `https://bndtools.jfrog.io/artifactory/libs-release/`
    2. Sonatype deployments - verify the deployment ids
  4. When successful update via curl REST API the `update-rc` - `https://bndtools.jfrog.io/ui/admin/repositories/virtual/update-rc/edit`
3. announce the release `{rel_ver}-RC1`

## Phase 2: verify RC - and update if required

1. checkout the branch `rel_ver`
2. cherry-pick bugfix commits from branch `master`
3. push new tag `{rel_ver}-RCn`
  1. in file `cnf/build.bnd` and `gradle.properties`, `gradle-plugins/gradle.properties` \
  update the property `bnd_version:` to `bnd_version: {rel_ver}-RCn`
  2. in file `maven-plugins/bnd-plugin-parent/pom.xml`
  update the tag `<revision>{prev_ver}.*</revision>` to `<revision>{rel_ver}-RCn</revision>`
  3. verify build and deployments in
    1. JFrog `https://bndtools.jfrog.io/artifactory/libs-release/`
    2. Sonatype deployments - verify the deployment ids
  4. When successful update via curl REST API the `update-rc` - `https://bndtools.jfrog.io/ui/admin/repositories/virtual/update-rc/edit`
3. announce the release `{rel_ver}-RCn`
  
## Phase 3: build GA

to be continued