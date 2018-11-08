_This section summarizes the principles that have been used to design and build the software._

Audience: Technical people in the software development team.

***

The following principles apply to all the projects in the brailleapps organization. Principles help to maintain consistency in the code base by ensuring that common problems are approached in the same way.

If you're having trouble with an item, please contact us so that we can improve them.

## General
The code should aim to be:
  * Small
  * Extensible
  * Platform independent
  * Independent of third party libraries (to the greatest extent possible)
  * Easy for others to extend (by providing additional implementations)

## Committing code
* Every commit must build and test o.k. (make sure that all tests pass before committing code)
* Every commit must use released dependencies only (never commit snapshot dependencies)
* Every commit must have a descriptive comment (describing the key aspects of the change)
* Never commit IDE specific files to the repository. File patterns specific to a particular IDE can be added to .gitignore as needed, but don't commit the IDE specific files themselves to the repository. 
* Update the version number when needed (see below).

## Branches
* Keep the master branch even to or ahead of the latest release
* Prefer working on the master branch whenever possible
* Disruptive changes or experiments should have their own branches
* Prefer rebasing over merging (if you need an introduction to rebasing, you can have a look at https://dev.to/maxwell_dev/the-git-rebase-introduction-i-wish-id-had)
* Create a merge commit (instead of a fast forward merge) when adding a bulk of commits whose purpose is to illustrate how a change took place

## Dependencies
* Keep dependencies to a minimum (including transitive dependencies)
* Use the primary technologies whenever possible
* Introduce new technologies in an orderly fashion
* Remove deprecated technologies promptly

## Versioning
* Always choose version numbers in compliance with OSGi versioning guidelines, a.k.a. [Semantic Versioning](http://www.osgi.org/wiki/uploads/Links/SemanticVersioning.pdf) or http://semver.org/ (see below for details). When in doubt, increment the segment to the left of the segment in question.
* Document offending versions [[here|Offending-versions]]

### When to change the major segment
The major segment should change when the API changes such that consumers of the API must update their code.

A consumer of an API is someone who is a user of that API, but doesn't provide any implementations that extend any of the capabilities of that API. For example, you're a _consumer_ of the Java API when you're calling `System.out.println()`. As long as the method `System.out.println()` does what it always has, _consumers_ of that method never have to update their code.

### When to change the minor segment
The minor segment should change when the API changes such that only implementers of the API must update their code. E.g. when additional features have been added.

An implementer of an API is someone who extends the API by implementing interfaces and creating subclasses in a way that a regular consumer of the API wouldn't. The distinction might be somewhat unclear, but if an interface is an argument to a method in the API, then implementing that interface is something that a consumer would do. However, implementing an interface and register that with SPI, is something that an _implementer_ of the API would do, but not a consumer. For example, you're an _implementer_ of the Java API (in this terminology) if you subclass the `AudioFileReader` class and register it with SPI.

### When to change the service segment
The service segment should change when no changes to the API have taken place. E.g. when bugs are fixed (that do not change the API).

### Updating the version number
For each new commit, review your changes and determine if the commit contains changes that would require a change in major or minor version. If it does, compare the current snapshot version with the version number of the latest release (there should be a tag). If the latest release already has a lower major (in case of a major change) or lower minor version (in case of a minor change), you don't have to do anything. If it conflicts with the latest release, update the snapshot version so that it is possible to simply remove the snapshot suffix when the next release is prepared.

## Misc
* Always use tests to verify your changes
* Release as often as needed, but make sure that you have a plan with each major and minor release
* Avoid mandatory configuration
* Encode all source code with UTF-8
* Prefer copy constructors and copy methods over `Object.clone()`
* Use [Travis](https://travis-ci.org/)
* Keep Gradle build files IDE agnostic (don't add IDE specific code to the Gradle builds)