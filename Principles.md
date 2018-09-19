The following principles apply to all the projects in the brailleapps organization. Principles help to maintain consistency in the code base by ensuring that common problems are approached in the same way.

If you're having trouble with an item, please contact us so that we can improve them.

## Misc
* Update version numbers as detailed [below](#versioning)
* Document offending versions [[here|Offending-versions]]
* Never commit snapshot dependencies
* Always use tests to verify your changes
* Release as often as needed, but make sure that you have a plan with each major and minor release
* Avoid mandatory configuration
* Encode all source code with UTF-8
* Prefer copy constructors and copy methods over `Object.clone()`
* Use Travis
* Keep Gradle build files IDE agnostic (don't add IDE specific code to the Gradle builds)
* Never commit IDE specific files to the repository. File patterns specific to a particular IDE can be added to .gitignore as needed, but don't commit the IDE specific files themselves to the repository. 

## Branches
* Keep the master branch even to or ahead of the latest release
* Prefer working on the master branch whenever possible
* Disruptive changes or experiments should have their own branches
* Prefer rebasing over merging
* Create a merge commit (instead of a fast forward merge) when adding a bulk of commits whose purpose is to illustrate how a change took place

## Dependencies
* Keep dependencies to a minimum (including transitive dependencies)
* Use the primary technologies whenever possible
* Introduce new technologies in an orderly fashion
* Remove deprecated technologies promptly

## Versioning
Versions should be compatible with OSGi versioning guidelines, a.k.a. [Semantic Versioning](http://www.osgi.org/wiki/uploads/Links/SemanticVersioning.pdf) or http://semver.org/. In summary:

### When to change the major segment
The major segment should change when the API changes such that consumers of the API must update their code.

### When to change the minor segment
The minor segment should change when the API changes such that only implementers of the API must update their code. E.g. when additional features have been added.

### When to change the service segment
The service segment should change when no changes to the API have taken place. E.g. when bugs are fixed (that do not change the API).

### Updating the version number
For each new commit, review your changes and determine if the commit contains changes that would require a change in major or minor version. If it does, compare the current snapshot version with the version number of the latest release (there should be a tag). If the latest release already has a lower major (in case of a major change) or lower minor version (in case of a minor change), you don't have to do anything. If it conflicts with the latest release, update the snapshot version so that it is possible to simply remove the snapshot suffix when the next release is prepared.

When in doubt, increment the segment to the left of the segment in question.