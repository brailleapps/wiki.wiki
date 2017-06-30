## Rationale for a separating the translation files from the Liblouis implementation ##
A **specification** for the Liblouis translation files is crucial for maintaining the existing braille translations because it makes sure that the files can be sufficiently understood regardless of the evolution of the Liblouis implementation. Each and every translation is typically not reviewed whenever a change is made in the implementation. Therefore, without a documentation of intent, the integrity of these files will be compromised.

Separating the translation files from the Liblouis implementation is important for several reasons:
 1. As stated above, it ensures the integrity of the translations
 1. It enables the format to evolve in a controlled fashion
 1. It enables other implementations for this format

By creating and using an intermediary interface (a specification), investments made in implementations as well as in translation definitions can be better secured.

## Java implementation
Once a specification is in place and maintained properly, a Java implementation of this format can be realized. By implementing support for the Liblouis table format in Java, Dotify users can enjoy support for all the languages developed in Liblouis over the years while remaining technically coherent and highly portable.

### Why not use the existing implementation? ###

Dotify can be integrated with environments that use a multitude of technologies, both on the application level as well on the operating system level. Adding additional technologies to a project is inherently problematic and will eventually cause maintenance issues to some degree. 

Writing an additional implementation for the Liblouis translation tables strengthens the format and highlights potential problematic areas. This will give implementors a better basis for adding, improving and maintaining the tables and braille readers will get better braille with fewer errors.

### Does this mean porting the entire Liblouis code to Java? ###

No, not at all. In fact, none of the Liblouis code will be ported, since we'll be working of the specification. This means that:
 1. The program logic will be different
 1. It will implement the translation interfaces in Dotify
 1. It may be that only opcodes used by certain tables are implemented
 1. It will not support reverse translation

We should take a pragmatic approach and focus on implementing what our users need the most. Opcodes that aren't supported should be clearly announced when loading a table. At first, the Java implementation might be less capable, but also more efficient and easier to maintain. As the specification evolve, so will the Java implementation.