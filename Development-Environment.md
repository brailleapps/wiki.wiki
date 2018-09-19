## Building
Building is done with [[Gradle|https://gradle.org/]]. Each project is built with

``gradlew build``

The gradle build can also generate Javadoc and run unit tests.

Files created as a result of running gradle are placed in the `build` directory of each project. The `build` directory should not be added to the repository.

If a build needs files to complete its task, they can be placed in a `build-resources` directory.

Note: Some files related to the build process might still be placed in an `ant-build` directory.

## Testing
Unit tests can performed by running 

``gradlew check``

## CI

Continuous building and testing is also done with [[Travis CI|https://travis-ci.org/]]. The build status should be at the top of each project's README.md.

To facilitate continuous building, it is desired to only produce one artifact (jar) per project.

## IDE support
There shouldn't be explicit support for any IDE in the repositories. Use the Gradle build files to import projects to an IDE. Note that the Gradle build files should be IDE agnostic, so don't add IDE specific code to the Gradle builds. File patterns specific to a particular IDE can be added to .gitignore as needed, but don't commit the IDE specific files themselves to the repository. 

### Eclipse
Historically, IDE specific files for Eclipse were committed to the repositories. These files have been removed as they are created automatically by Eclipse when importing the project (as a Gradle project). Note that if you attempt to navigate the Git history past the point where these files were removed, you may need to re-import the project when you return to the current commit.

