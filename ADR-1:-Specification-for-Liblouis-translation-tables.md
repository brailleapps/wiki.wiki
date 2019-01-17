__Date__: \<unknown\><br/>
__Status__: Accepted

## Decision
Separate the translation definition files from the Liblouis implementation.

## Rationale
A **specification** for the Liblouis translation files is crucial for maintaining the existing braille translations because it makes sure that the files can be sufficiently understood regardless of the evolution of the Liblouis implementation. Each and every translation is typically not reviewed whenever a change is made in the implementation. Therefore, without a documentation of intent, the integrity of these files will be compromised.

Separating the translation files from the Liblouis implementation is important for several reasons:
 1. As stated above, it ensures the integrity of the translations
 1. It enables the format to evolve in a controlled fashion
 1. It enables other implementations for this format

By creating and using an intermediary interface (a specification), investments made in implementations as well as in translation definitions can be better secured.