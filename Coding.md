# General guidelines #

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
* Don't use clone(), use copy constructors
