<table>
<th>Attribute</th><th >Description</th><th>Required<th>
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
<td>Output directory for .jar files that are copied.</td>
<td>Required.</td>
</tr>
<tr>
<td>bndFile</td>
<td>.bnd filename, e.g. bnd.bnd, or another .bnd file.</td>
<td>Required.</td>
</tr>
<tr>
<td>allowSnapshots</td>
<td>True or false. If true, all projects in workspace are scanned for generated directories with .jar files in them. Projects ending in .test are skipped. The .jar files found are copied into output directory.<BR>If false, </td>
<td>Optional. Default is false.</td>
</tr>
<tr>
<td>outputDir</td>
<td></td>
<td></td>
</tr>
<tr>
<td>outputDir</td>
<td></td>
<td></td>
</tr>
</table>