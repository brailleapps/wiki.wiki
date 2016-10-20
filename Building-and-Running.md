# Building and Running #

## Building ##
Building is done with [[Gradle|https://gradle.org/]]. Each project is built with

``gradlew build``

The gradle build can also generate Javadoc and run unit tests.

Files created as a result of running gradle are placed in the `build` directory of each project. The `build` directory should not be added to the repository.

If a build needs files to complete its task, they can be placed in a `build-resources` directory.

Note: Some files related to the build process might still be placed in an `ant-build` directory.

## IDEs ##
Files for Eclipse Mars exist in the repository. __Note however, that these files are not updated anymore__.

Changes to these files should not be committed. Therefore, it is recommended that you exclude these files from showing up as changed with the following commands:
```
git update-index --skip-worktree .project
git update-index --skip-worktree .classpath 
```

__Files specific to other IDEs (not already committed to the repository) should be added to .gitignore.__

## Testing ##
Unit tests can performed by running 

``gradlew check``

## Committing code ##
If applicable, add unit tests to verify your changes and make sure that all unit tests pass before committing code to the project. Most commits should add or update at least one unit test.

Also, remember that every commit should:
* build and test ok
* use released dependencies only
* have a descriptive comment, describing the key aspects of the change
 

## CI ##
Continuous building is done with [[Travis CI|https://travis-ci.org/]]. The build status should be at the top of each project's README.md.

To facilitate continuous building, it is desired to only produce one artifact (jar) per project.

## Publishing artifacts ##
Artifacts are automatically uploaded to Sonatype by Travis. Snapshot versions are automatically available for use in other projects after a couple of minutes. Release versions are automatically uploaded to the Sonatype staging area, but require manual closing/releasing by an authorized Sonatype user (typically, the user must be authorized for the group-id `org.daisy`, see [this issue](https://issues.sonatype.org/browse/OSSRH-3714) in the Sonatype Issue Tracker).

## Documenting releases ##
Document the release by adding a release note. The following git command can be used to get information about the release:

`git log --pretty=format:%s LastReleaseTag..ThisReleaseTag`

For example:

`git log --pretty=format:%s releases/v2.7.0..releases/v2.8.0`

