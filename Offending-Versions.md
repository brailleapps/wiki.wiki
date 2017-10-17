These following artifacts breaks semantic versioning:

* dotify.api
  * 2.0.0 - package versions used are identical to those in 1.x.y releases
* dotify.common
  * 2.0.0 - package versions used are identical to those in 1.x.y releases
* dotify.hyphenator.impl
  * 2.0.0 - package versions used are identical to those in 1.x.y releases
  * 2.0.1 - incorrect API range allows use of this package with possibly incompatible API versions
* dotify.task.impl
  * 2.15.0 - incorrect API range allows use of this package with possible incompatible API versions
* dotify.text.impl
  * 2.0.0 - incorrect API range allows use of this package with possibly incompatible API versions
* dotify.translator.impl
  * 2.0.0 - package versions used are identical to those in 1.x.y releases
  * 2.0.1 - incorrect API range allows use of this package with possibly incompatible API versions
* streamline-api
  * 0.1.0 - package versions were reset to 0.1, but the packages and content remain the same. This means that the version is seen by OSGi as incompatible with the latest release of dotify.task-api although it is actually identical. This was fixed in version 0.2.0 where the package versions were restored to their previous values.
* streamline-engine
  * 0.1.0 - package versions were reset to 0.1, but the packages and content remain the same. This means that the version is seen by OSGi as incompatible with the latest release of dotify.task-runner although it is actually identical. This was fixed in version 0.2.0 where the package versions were restored to their previous values.