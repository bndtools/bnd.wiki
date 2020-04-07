When running on Windows, sometimes users encounter errors with locked files. The Windows file system, unlike other platforms such as macOS and Linux, results in some situations which cause these errors.

Much work has been made in Bnd/Bndtools to find and resolve all such issues in our code base. During this work, we have encountered other Eclipse plugins which hold files open which Bnd/Bndtools needs to write such as jar files.

Please use the [File Leak Detector][1] to identify which code may be holding open files to assist in resolving any such issues.

[1]: http://file-leak-detector.kohsuke.org/
