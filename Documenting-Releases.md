Document the release by adding a release note. The following git command can be used to get information about the release:

`git log --pretty=format:%s LastReleaseTag..ThisReleaseTag`

For example:

`git log --pretty=format:%s releases/v2.7.0..releases/v2.8.0`