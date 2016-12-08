[Kotlin][1] is a statically typed language that runs on the JVM. There is a [Gradle plugin][2] to compile Kotlin source using the Gradle build tool.

In order to use Kotlin source code with the [Bnd Gradle Plugin for Workspace Builds][3], you will need to establish the proper compile dependencies for the `compileKotlin` task. The Bnd Gradle Plugin for Workspace Builds sets up the proper compile dependencies for the `compileJava` task, but the `compileKotlin` task does not depend upon the `compileJava`. In fact, it is the other way around. The Kotlin Gradle plugin has the `compileJava` task depend upon the `compileKotlin` task. This means that the `compileKotlin` task will not have the proper compile dependencies on other Bnd projects.

This can be easily fixed in your gradle scripts but adding the proper dependencies to the `compileKotlin` task:

```groovy
bnd.project.getDependson()*.getName().each { dependency ->
    compileKotlin.dependsOn(":${dependency}:assemble")
}
```
This can be done in a project's `build.gradle` file for projects with Kotlin source code or it can be done in the base `build.gradle` for multi-project builds in a `subprojects` block.

[1]: https://kotlinlang.org/
[2]: https://kotlinlang.org/docs/reference/using-gradle.html
[3]: https://github.com/bndtools/bnd/blob/master/biz.aQute.bnd.gradle/README.md#gradle-plugin-for-workspace-builds