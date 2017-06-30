## Publishing Artifacts ##
Artifacts are automatically uploaded to Sonatype by Travis. Snapshot versions are automatically available for use in other projects after a couple of minutes. Release versions are automatically uploaded to the Sonatype staging area, but require manual closing/releasing by an authorized Sonatype user (typically, the user must be authorized for the group-id `org.daisy`, see [this issue](https://issues.sonatype.org/browse/OSSRH-3714) in the Sonatype Issue Tracker).

## Documenting Releases ##
Document the release by adding a release note. The following git command can be used to get information about the release:

`git log --pretty=format:%s LastReleaseTag..ThisReleaseTag`

For example:

`git log --pretty=format:%s releases/v2.7.0..releases/v2.8.0`