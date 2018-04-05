# Coding
If you're having trouble with the guidelines, please contact us so that we can improve them.

## General guidelines

* Keep the master branch even to or ahead of the latest release
* Prefer working on the master branch whenever possible (disruptive changes or experiments should of course have their own branches)
* Keep dependencies to a minimum (including transitive dependencies)
* Use the primary technology whenever possible
* Introduce new technologies in an orderly fashion
* Remove deprecated technologies promptly
* Update version numbers as detailed in [[versioning|Versioning]]
* Keep mandatory configuration to a minimum
* Use Travis
* Encode all source code with UTF-8
* Prefer copy constructors and copy methods over `Object.clone()`

## IDE support
There shouldn't be explicit support for any IDE in the repositories. Use the Gradle build files to import projects to an IDE. Note that the Gradle build files should be IDE agnostic, so don't add IDE specific code to the Gradle builds. File patterns specific to a particular IDE can be added to .gitignore as needed, but don't commit the IDE specific files themselves to the repository. 

### Eclipse
Historically, IDE specific files for Eclipse were committed to the repositories. These files have been removed as they are created automatically by Eclipse when importing the project (as a Gradle project). Note that if you attempt to navigate the Git history past the point where these files were removed, you may need to re-import the project when you return to the current commit.