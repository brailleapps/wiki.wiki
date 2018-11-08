_This section describes the mapping between software architecture and infrastructure architecture._

Audience: Technical people in the software development team along with others that may help deploy, support and operate the software system.

***

## Publishing Artifacts
Artifacts (in other words, a new version of a piece of the system) are automatically uploaded to Sonatype by Travis.

### Snapshot versions
Snapshot versions are automatically available for use in other projects after a couple of minutes.

### Release versions
Release versions are automatically uploaded to the Sonatype staging area, but require manual closing/releasing by an authorized Sonatype user (typically, the user must be authorized for the group-id `org.daisy`, see [this issue](https://issues.sonatype.org/browse/OSSRH-3714) in the Sonatype Issue Tracker).

### Documenting artifact releases
Document the release by adding a release note to Github releases (the artifacts are not attached to this release, since these can be downloaded from Maven Central).

The following git command can be used to get information about the release:

`git log --pretty=format:%s LastReleaseTag..ThisReleaseTag`

For example:

`git log --pretty=format:%s releases/v2.7.0..releases/v2.8.0`

## Creating an application release
The release process for the application projects [Dotify CLI](https://github.com/brailleapps/dotify-cli) and [Dotify Studio](https://github.com/brailleapps/dotify-studio) is similar to the release process for other artifacts, except that the distribution packages are attached to the Github release.

Their release cycles are independent and consequently they will have different version numbers for the same list of _brailleapps_ dependencies.

### Dotify Studio
The distribution packages are not created in the dotify-studio project. Instead, the [dotify-studio-installer](https://github.com/brailleapps/dotify-studio-installer) project is used to build distribution packages for a release of Dotify Studio. MacOS packages are built with Travis and pushed to [brailleapps.github.io](https://github.com/brailleapps/brailleapps.github.io). These are then uploaded to the corresponding [dotify-studio release](https://github.com/brailleapps/dotify-studio/releases).