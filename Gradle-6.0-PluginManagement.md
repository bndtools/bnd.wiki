## Gradle 6 PluginManagement

Gradle 6 provides a mechanism for managing plugins. Plugins are expected to be found in the Gradle plugin repository but if hosted in other repositories require some special handling.

Due to an issue publishing version `4.3.0` of the bnd gradle plugin it is necessary to declare a `resolutionStrategy` block within the `pluginManagement` block as follows, making sure to also specify the repository to look in:

```
pluginManagement {
	resolutionStrategy {
		eachPlugin {
			if (requested.id.id == "biz.aQute.bnd.builder") {
				useModule("biz.aQute.bnd:biz.aQute.bnd.gradle:4.3.0")
			}
		}
	}

	plugins {
		id("biz.aQute.bnd.builder") version "4.3.0"
	}

	repositories {
		gradlePluginPortal()
		mavenCentral()
	}
}
```
