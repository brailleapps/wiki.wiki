Over the years Java has spoiled the Java community with backwards compatibility, especially when comparing to other platforms. For example, pretty much every major iOS release has broken both existing builds and already compiled code.

Starting with Java 9, the release schedule for Java has changed from a fixed feature set to a fixed time frame. This inevitably changes how we plan our own releases.

Up until now, many software projects have supported older java versions for a long time, even longer than Oracle/Sun themselves have! In addition, it has been a common practice to change the major version number of components when they are built using a new major version of the JDK. As far as I can tell, semantic versioning doesn't require this. This has been feasible for small projects up until now, only because of the comparatively slow update cycle. However, this becomes unreasonable in the light of the new six month release cycle for the Java platform. For example, think about how many projects that will require different minimum Java versions. Some will introduce a policy to only support the LTS versions (11 and 17 and so on), but some will update based on other criteria. This as always been the case, but because the time between releases is much shorter, the problem becomes much bigger. Before, you'd stay on a release until forced to upgrade. This reactive approach will not work anymore.

A more reasonable approach would be to **only** support the _current version_ of the Java platform. Even Oracle do not commit to the non-LTS releases for more than six months! This may seem problematic, and while it could be, it might not be that difficult. For one, the releases will contain fewer changes, so adapting to a new version be easier and quicker than before. Yes, there's a risk of dependencies containing removed API's, something that we never had to worry about until now, as it newer happened before Java 9!

What about environments that can't be updated to the latest version? Well, as Oracle is also moving away from Java Webstart, the message is clear: Don't rely on a Java runtime being installed on the system. The Java runtime should be distributed with the application, precisely for this reason. Perhaps this is Oracle's logic, end-users are not going to keep up with the six month cycle, so distributing a Java runtime with the application becomes the only viable option. Jlink also pushes in this direction, by allowing us to customize the Java runtime to the specific needs of the application in question.

So the strategy going forward is this:
- Whenever a new Java version becomes publicly available, use it for subsequent builds and releases
- Don't change the major version number for components because of this
- Distribute the latest Java runtime with the application

