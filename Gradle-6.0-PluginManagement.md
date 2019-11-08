## 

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