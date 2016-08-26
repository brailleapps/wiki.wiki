# General guidelines #

* Every commit builds and tests pass
* Every commit uses released dependencies only
* The master branch is always even to or ahead of the latest release
* Dependencies are kept to a minimum (including transitive dependencies)
* The primary technology is used whenever possible
* New technologies are introduced in an orderly fashion and deprecated technologies are promptly removed
* Version numbers are updated as detailed in [[versioning|Versioning]]
* Mandatory configuration is kept to a minimum
* Commits that don't add or update at least one unit test are rare 
* Travis is enabled
* All source code is encoded in UTF-8