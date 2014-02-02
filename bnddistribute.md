## Description
The bnddistribute ant task copies bundles listed in -runbundles to a single output directory. This can be used to distribute a bundle and all of its runtime dependencies.

It is implemented by the aQute.bnd.ant.RunconfigToDistributionTask java class found in the biz.aQute.bnd.jar.

## Parameters
<table>
<th>Attribute</th><th >Description</th><th>Required</th>
<tr>
<td>rootDir</td>
<td>Path to workspace.</td>
<td>Required</td>
</tr>
<tr>
<td>buildProject</td>
<td>Path to project directory relative to workspace.</td>
<td>Required</td>
</tr>
<tr>
<td>outputDir</td>
<td>Output directory where .jar files will be copied.</td>
<td>Required.</td>
</tr>
<tr>
<td>bndFile</td>
<td>bnd.bnd, another .bnd file, or a .bndrun file.</td>
<td>Required.</td>
</tr>
<tr>
<td>allowSnapshots</td>
<td>True or false.
<BR>If false, configured repositories for this .bnd file are consulted for all runtime dependencies. Dependencies are copied into outputdir.
<BR>If true, all projects in workspace are scanned for generated directories with .jar files in them. Projects ending in .test are skipped. The .jar files found are copied into output directory before those found in configured repositories.</td>
<td>Optional. Default is false.</td>
</tr>
<tr>
</table>

## Examples

## Additional information

Discussion on message list: https://groups.google.com/forum/#!topic/bndtools-users/t5we6bgdgvE