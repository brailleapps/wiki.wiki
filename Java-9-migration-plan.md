This document describes the preliminary plan to migrate to Java 9.

## Module naming ##
The idea is to try to use super-package naming for the existing projects, see http://blog.joda.org/2017/04/java-se-9-jpms-module-naming.html. However, the current package structure of most projects doesn't map to a unique super-package. In some cases, this might be solved by renaming packages. See below for some examples.

Artifact names remain the same, as long as the project names remain the same. This means that _there could be a discrepancy between the naming of the artifact and the module_.

### dotify.api ###
The super-package `org.daisy.dotify.api` matches the project name and can be the module name. Currently, the structure is this: 
```
org.daisy.dotify.api.engine
org.daisy.dotify.api.formatter
org.daisy.dotify.api.hyphenator
org.daisy.dotify.api.obfl
org.daisy.dotify.api.text
org.daisy.dotify.api.translator
org.daisy.dotify.api.writer
org.daisy.dotify.consumer.engine
org.daisy.dotify.consumer.formatter
org.daisy.dotify.consumer.hyphenator
org.daisy.dotify.consumer.obfl
org.daisy.dotify.consumer.text
org.daisy.dotify.consumer.translator
org.daisy.dotify.consumer.writer
org.daisy.dotify.graphics
```

For the packages starting with `org.daisy.dotify.consumer`, the solution is to move these into the API. Either directly into the corresponding api package (which would make the classes in these packages visible to OSGi), or into sub packages:
```
...
org.daisy.dotify.api.engine.spi
org.daisy.dotify.api.formatter.spi
org.daisy.dotify.api.hyphenator.spi
org.daisy.dotify.api.obfl.spi
org.daisy.dotify.api.text.spi
org.daisy.dotify.api.translator.spi
org.daisy.dotify.api.writer.spi
...
```
The later approach will be able to keep the contents of these packages hidden from OSGi.

The `org.daisy.dotify.graphics` package will simply be renamed to `org.daisy.dotify.api.graphics`.

### dotify.task-api ###
This project has multiple problems. For one, the name cannot be turned into a module name (from trial-and-error, dash appears to be illegal in module names). The other problem is that the super-package is `org.daisy.dotify.api`, the same as in the dotify.api project. This could be solved by renaming everything in this project from `org.daisy.dotify.api.*` to e.g. `org.daisy.dotify.api.xyz.*`, but in this case renaming the project itself and create a package structure based on the new name is preferred as the task API is conceptually unrelated to the scope of Dotify. The proposed new name is __streamline__.

Current structure:
```
org.daisy.dotify.api.config
org.daisy.dotify.api.identity
org.daisy.dotify.api.tasks
org.daisy.dotify.api.validity
org.daisy.dotify.consumer.config
org.daisy.dotify.consumer.identity
org.daisy.dotify.consumer.tasks
org.daisy.dotify.consumer.validity
```

New structure:
```
org.daisy.streamline.api.config
org.daisy.streamline.api.config.spi
org.daisy.streamline.api.identity
org.daisy.streamline.api.identity.spi
org.daisy.streamline.api.tasks
org.daisy.streamline.api.tasks.spi
org.daisy.streamline.api.validity
org.daisy.streamline.api.validity.spi
```

## Bundle/module versions ##
When migrating to Java 8, a single release was made with all changes in it. Migration to Java 9 is going to be more complex. It will involve access restrictions which may or may not be compatible with OSGi. As described above, it may introduce some changes in package names. In addition to this, the usual major version tasks remain, such as changing the compile target and removing deprecated methods.

### 4.0.0 versions - package restructuring ###
The next major version will focus on a module compatible package structure. That is all that will happen for the dotify components in version 4.0.0 (besides the usual major version tasks). For the braille utils components, version 4.0.0 will also involve a move from Java 7 to Java 8.
 
### 5.0.0 versions ##
If additional versions are needed, the migration will use intermediary releases on the form: x.0.0-ayz (where x, y and z are variables). For example 5.0.0-a01 would be the first release of a particular component. These releases will not be more unstable than regular releases in terms of stability of algorithms (i.e. bugs). However, they will not guarantee any backwards compatibility with any previous versions. It will therefore be especially important to read and understand the consequences of upgrading to any particular version. This makes it possible to ease into the upgrade without imposing compatibility restrictions which would otherwise require new major versions.

#### Why not use major versions for these changes? ####
It is difficult to manage 20 components with different Java requirements for the same major versions. It is therefore desirable that all components in the same group have the same major version for Java 9. If major versions were freely used in the transition process, some packages with less complex migration might have to skip major versions to achieve this, which would be confusing.

Components that are already behind, might stay behind.

## Modules vs. OSGi ##
The need for OSGi in these projects can be questioned because:
- The SPI discovery mechanism is strengthened in Java 9
- Modules in Java 9 ensures encapsulation of module internal packages

In the Java 9 compatible versions, modules will be the primary model for encapsulation. Therefore, it makes sense that SPI is the primary model for service discovery. This means that OSGi incompatible classes that are currently in separate packages (hidden from the OSGi framework) will move into the fully public API. For SPI contexts, this means that the SPIHelper classes scattered throughout the projects can be removed. For OSGi contexts, it means that extra care must be taken not to use these classes.

The support for OSGi remains, but with the above changes.