_This section details external constraints that apply to the software._

Audience: Everybody involved with the software development process.

***

## Open Source
Depending on commercial solutions for any part of the process should be avoided, because not all contributors can be expected to invest in such solutions.

### LGPL
To remain under LGPL license, GPL licensed libraries cannot be used, see https://www.gnu.org/licenses/gpl-faq.html#AllCompatibility.

## Daisy Pipeline integration
Dotify components are used in the Daisy Pipeline 2. This is important to several participants. OSGi is supported for this reason. It also places some restrictions on, for example, Java version changes.

### OSGi
OSGi requires semantic versioning.

## Multi-platform
The applications are used on Windows and Linux. These platforms must be supported.