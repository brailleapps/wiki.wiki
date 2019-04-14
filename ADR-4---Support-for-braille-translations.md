__Date__: 2019-01-17<br/>
__Status__: Accepted<br/>
__Superscedes__: [[ADR 2|ADR-2---Support-for-Liblouis-translation-files]]

## Decision
Integrate with the existing Liblouis implementation.

## Rationale
The maintenance situation for the Dotify system is uncertain. Under these circumstances, creating a new component which would have to be maintained by the brailleapps organization would be unwise. Especially since the component in question would be advanced and require specialized knowledge to maintain.

One of the main objections against integrating with the Liblouis implementation has been that it requires installation of Liblouis on the system. On some platforms, this dependency can be resolved automatically, but it is still vulnerable to changes in the environment after it has been installed. Potential issues with the environment could require far more knowledge to resolve than can be expected by an end user. Also, there's a lack of convenience when developing and testing the component. However, when [liblouis/liblouis-java#12](https://github.com/liblouis/liblouis-java/issues/12) is resolved, it will be possible to use the Libloius Java integration without these problems.

Platform specific testing will still be required to ensure functionality on all supported platforms, but the amount of work involved is estimated to be far less than the amount of work involved in maintaining a java based implementation.

The platform support for Liblouis may not correspond exactly with that of Java itself. However, the platform limitations of Liblouis correspond quite well with the platform limitations of JavaFX which Dotify Studio is based on.