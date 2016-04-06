# Versioning #

## Semantic Versioning ##
Versions should be compatible with OSGi versioning guidelines, a.k.a. [Semantic Versioning](http://www.osgi.org/wiki/uploads/Links/SemanticVersioning.pdf) or http://semver.org/. In summary:

### When to change the major segment ###
The major segment should change when the API changes such that consumers of the API must update their code.

### When to change the minor segment ###
The minor segment should change when the API changes such that only implementers of the API must update their code. E.g. when additional features have been added.

### When to change the service segment ###
The service segment should change when no changes to the API have taken place. E.g. when bugs are fixed (that do not change the API).

## Offending versions ##
Each project should keep a list of offending versions in their documentation. 

## Updating the version number ##
For each new commit, review your changes and determine if the commit contains changes that would require a change in major or minor version. If it does, compare the current snapshot version with the version number of the latest release (there should be a tag). If the latest release already has a lower major (in case of a major change) or lower minor version (in case of a minor change), you don't have to do anything. If it conflicts with the latest release, update the snapshot version so that it is possible to simply remove the snapshot suffix when the next release is prepared.

When in doubt, increment the segment to the left of the segment in question.

## Snapshot strategy ##
Components should never have committed dependencies to snapshot versions. Instead, release the dependency often and write tests to test it before using it elsewhere.