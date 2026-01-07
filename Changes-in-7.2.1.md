This is a patch release for [7.2.0](https://github.com/bndtools/bnd/wiki/Changes-in-7.2.0)

- Status: Release-Candidate 7.2.1-RC1
- Release date: TBD 

## Changes

- contains changes in https://github.com/bndtools/bnd/issues/7026
- Git Diff: https://github.com/bndtools/bnd/compare/7.2.0...7.2.1.RC1

Most significant fix is added [Junit Platform 1.13+ Support](https://github.com/bndtools/bnd/pull/7000) (JUnit Jupiter and Platform to 5.14.2/1.14.2) which was a [Known Issue in 7.2.0](https://github.com/bndtools/bnd/wiki/Changes-in-7.2.0#known-issues). 
We hope this reduces some pain in the build scripts of projects who depend on bnd's JUnit integration (`biz.aQute.tester.junit-platform`).
Similar some dependencies where made optional in [‎org.bndtools.templating](https://github.com/bndtools/bnd/pull/7024/changes#diff-bc8072269f1f6593c3d60db5c4b659fdfd39fe71a0d3c9d5007a85b69809f2b7) which has been a problem for the Eclipse IDE project (since bnd is also used by Eclipse IDE).



## Testing instructions


- Eclipse P2 Update Site – https://bndtools.jfrog.io/bndtools/update-rc
- Libs: https://bndtools.jfrog.io/bndtools/libs-release/ (e.g. https://bndtools.jfrog.io/ui/native/libs-release/biz/aQute/bnd/ and search the 7.2.1-RC1 folder the lib you are interested in e.g. [biz.aQute.bnd](https://bndtools.jfrog.io/artifactory/libs-release/biz/aQute/bnd/biz.aQute.bnd/7.2.1-RC1/))
- Gradle - using Release Candidates: https://github.com/bndtools/bnd/tree/master/gradle-plugins#using-the-latest-milestonerelease-candidate-build-of-the-bnd-gradle-plugins

```
pluginManagement {
  plugins {
    id "biz.aQute.bnd.builder" version "7.2.1-RC1"
  }
  repositories {
    maven {
      url = uri("https://bndtools.jfrog.io/bndtools/libs-release")
    }
  }
}
```

- Maven - using Release Candidates: https://github.com/bndtools/bnd/tree/master/maven-plugins#using-the-latest-milestonerelease-candidate-build-of-the-bnd-maven-plugins

```
<pluginRepositories>
	<pluginRepository>
		<id>bnd-releases</id>
		<url>https://bndtools.jfrog.io/bndtools/libs-release/</url>
		<layout>default</layout>
		<snapshots>
		<enabled>false</enabled>
		</snapshots>
	</pluginRepository>
</pluginRepositories>

....

<build>
    <pluginManagement>
      <plugins>
        <plugin>
          <groupId>biz.aQute.bnd</groupId>
          <artifactId>bnd-maven-plugin</artifactId>
          <version>7.2.1-RC1</version>
          <extensions>true</extensions>
        </plugin>
      <plugins>
    <pluginManagement>
</build>
```

## Git log

```
Christoph Rueger (8):
      Remove test-bnd module from in-build pom.xml
      Remove unused jspecify and errorprone dependencies
      biz.aQute.bnd.annotation: compile with java 8
      skip reorderClause() for Bundle-NativeCode
      Deprecate biz.aQute.tester and biz.aQute.junit
      Handle non-JAR files in MavenRepo and repo macro
      Update release logging to use bndProject name
      build: Build Release 7.2.1.RC1

Peter Kirschner (5):
      Gradle plugin publishing
      fix naming of gradle_plugin_release
      fix issue #7030 - enable sonatype snapshot deployments
      Update sonatypeMode field documentation format
      limit sonatype snapshot deployments

copilot-swe-agent[bot] (1):
      Fix Junit Platform 1.13+ Support (JUnit Jupiter and Platform to 5.14.2/1.14.2)

dependabot[bot] (1):
      build(deps-dev): bump uri from 1.0.3 to 1.0.4 in /docs
```