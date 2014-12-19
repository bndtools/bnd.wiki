##Baseline Light

With regards to discussions about baselining here:

https://github.com/bndtools/bnd/issues/633
https://github.com/bndtools/bnd/issues/632
https://github.com/bndtools/bndtools/issues/908

A proposal has been made to simplify baseline operations such that it could be easily applied to any toolchain. However, in order to provide significant value it's important that the report be useful for developers so they realize where and how they should react to reported issues.

Here is the minimal code (in gradle/groovy) required to perform a baseline operation:

```.java
buildscript {
	repositories {
		mavenCentral()
	}

	dependencies {
		classpath 'biz.aQute.bnd:bndlib:2.4.0'
	}
}

apply plugin: 'java'

repositories {
	mavenCentral()
}

configurations {
	baseline
}

dependencies {
	baseline('<some.group>:<some.artifact>:latest.release') {
		transitive false
		force true
	}
}

def baseline() {
	def bnd = new aQute.bnd.osgi.Processor();

	def newer = new aQute.bnd.osgi.Jar(jar.archivePath)
	def older = new aQute.bnd.osgi.Jar(configurations.baseline.singleFile)

	def baseline = new aQute.bnd.differ.Baseline(
		bnd, new aQute.bnd.differ.DiffPluginImpl())

	def infos = baseline.baseline(newer, older, null)
	def bundleInfo = baseline.getBundleInfo()

	def sorted = infos.toArray(new aQute.bnd.differ.Baseline.Info[infos.size()])

	Arrays.sort(
		sorted,
		new java.util.Comparator<aQute.bnd.differ.Baseline.Info>() {

			public int compare(
				aQute.bnd.differ.Baseline.Info o1,
				aQute.bnd.differ.Baseline.Info o2) {

				return o1.packageName.compareTo(o2.packageName)
			}

		});

	bnd.out.println "==============================================================="
	bnd.out.printf(
		"%s %s %s-%s", bundleInfo.mismatch ? '*' : ' ', bundleInfo.bsn,
		newer.getVersion(), older.getVersion())

	if (bundleInfo.mismatch && bundleInfo.suggestedVersion != null) {
		bnd.out.printf(" suggests %s", bundleInfo.suggestedVersion)
	}

	bnd.out.println ""
	bnd.out.println "==============================================================="

	bnd.out.printf(
		"  %-50s %-10s %-10s %-10s %-10s %-10s%n", "Package", "Delta", "New",
		"Old", "Suggest", "If Prov.");

	sorted.each { info ->
		bnd.out.printf(
			"%s %-50s %-10s %-10s %-10s %-10s %-10s%n",
			info.mismatch ? '*' : ' ',
			info.mismatch ? '*' : ' ',
			info.packageName,
			info.packageDiff.getDelta(),
			info.newerVersion,
			info.olderVersion != null && info.olderVersion.equals(aQute.bnd.version.Version.LOWEST) ? "-": info.olderVersion,
			info.suggestedVersion != null && info.suggestedVersion.compareTo(info.newerVersion) <= 0 ? "ok" : info.suggestedVersion,
			info.suggestedIfProviders == null ? "-" : info.suggestedIfProviders)
	}
}

assemble.doLast {
	baseline()
}
```

Note that no osgi specific repository is required, only a means to retrieve the previously released version.
The report above reproduces what is provided by the default bnd baseline report when run from the `bnd .jar`

However, it would be better if it could produce a much richer output.

##Advanced Reporting

A report which clearly indicated where issues come from would help developers to learn the types of changes which affect semantic versioning.  
It would also be great if changes were automatically applied (to the source) in cases where there is an obvious resolution.

Some cases of this might be:  
* automatically create packageinfo or package-info.java in new exported packages
* automatically calculate initial versions based on best practices (set version to 0.0.1 or 1.0.0, etc.)
* automatically increment package version when there is no other resolution other than reverting a code change

Other interesting possibilities are:
* provide error markers which can be interpreted by IDEs