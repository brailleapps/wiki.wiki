This document describes the preliminary plan to support Java modules.

## Module naming ##
The idea is to use super-package naming for the existing projects, see http://blog.joda.org/2017/04/java-se-9-jpms-module-naming.html. All projects have been modified according to this pattern.

Artifact names remain the same, as long as the project names remain the same. This means that _there could be a discrepancy between the naming of the artifact and the module_.

## Bundle/module versions ##
When migrating to Java 8, a single release was made with all changes in it. Migration to Java modules is going to be more complex. It will involve access restrictions which may or may not be compatible with OSGi. In addition to this, the usual major version tasks remain, such as changing the compile target and removing deprecated methods.

### Intermediate versioning ##
If additional versions are needed, the migration will use intermediary releases on the form: x.0.0-alpha.y (where x and y are variables). For example 5.0.0-alpha.1 would be the first release of a particular module. These releases will not be more unstable than regular releases in terms of stability of algorithms (i.e. bugs). However, they will not guarantee any backwards compatibility with any previous versions. It will therefore be especially important to read and understand the consequences of upgrading to any particular version. This makes it possible to ease into the upgrade without imposing compatibility restrictions which would otherwise require new major versions.

## Modules vs. OSGi ##
The need for OSGi in these projects can be questioned because:
- The SPI discovery mechanism was strengthened in Java 9
- Modules in Java ensures encapsulation of module internal packages

Java modules will be the primary model for encapsulation. Therefore, it makes sense that SPI is the primary model for service discovery. This means that some classes in the public API may not be OSGi compatible. This should be clearly documented, so that these classes are not used by mistake in an OSGi context.

## Schedule
Moving to the module system introduced in Java 9 is imperative in the long run, but the migration path and timing is less clear, especially given the current state of IDEs and build tools. Gradle seems to be a long way from supporting modules, see https://github.com/gradle/gradle/issues/890 and https://github.com/zyxist/chainsaw. This also affects Eclipse, as it cannot configure a modular project based on `build.gradle`. Currently, a modular project has to be manually configured, which is then overwritten by Buildship when updating the Gradle build.  It may be the case that modularization doesn't get sufficient priority until Oracle announces that support for the classpath system will be removed (if ever).