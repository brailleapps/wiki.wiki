# Project description #
The following information about each project should be easy to obtain:
* The type of project (see [[Project Types|Project-Types]])
* The health of the project (e.g. badge from the latest build)
* What the project does
* How to use it
* How to build and run
* Specific environment requirements
* Mandatory configuration
* Principal technologies
* Where to find additional information

# User documentation #
If applicable, user documentation should be placed in the project's `docs` folder and distributed with the application.

# Developer documentation #
Topics only relevant to developers should be placed in this wiki. Highly project specific documentation should be placed close to the code it documents. For example, if there is a need to explain some part of the repository layout, it should be placed in a readme.md at the appropriate level in the repository. If it is related to the design, extension or use of one or more packages, it is probably best documented with Javadoc.

## Javadoc ##
Javadocs should be published at `brailleapps.github.io/[project name]/[version]/javadoc` and linked to from the project's README.md. For snapshot builds, use `latest` instead of version in the link above.

Note that service provider projects might not have javadocs.