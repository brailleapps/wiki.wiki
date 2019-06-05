This document contains and overview of future plans and current progress. Strike through text is used to indicate recent changes, most often when something has been completed.

# ~Support for additional languages~ #
~Supporting more languages would make it a better production tool.~

~__This feature is critical for wide adoption.__~

Note: Implemented in version 1.0.0.

## Support for a braille translation format ##
Support for a braille translation format would make it easier to add new languages and is a missing piece in the suite of specifications, e.g. [Liblouis table format](https://github.com/snaekobbi/liblouis-table-spec).

__This feature is important for wide adoption.__

# ~Support for non XML-compliant HTML~ #
~Most HTML-documents are not XML-compliant. This is to be expected, as most versions of HTML aren't based on XML. However, Dotify requires XML-compliant HTML (i.e. XHTML) which is most common in XML-based work flows.~

__~This feature is important for wide adoption.~__

Note: Implemented in version 1.0.0.

# CSS support #
A braille friendly interpretation of standard CSS instructions would enable users to easily convert any xml based 
document.

__This feature is useful for wide adoption.__

## Braille CSS ##
Support for Braille CSS that was developed in the [Braille in Daisy Pipeline 2 project](https://github.com/snaekobbi) should also be made available in standalone Dotify.

__This feature is important for braille producers.__

# Editing #
Adding support for a fully interactive braille editor is within reach, but requires a significant amount of work. Meanwhile, Dotify Studio offers interactivity in some aspects.

__This feature is useful for braille producers.__

# Java Modules #
Java modules is highly relevant to the brailleapps projects, as Java modules introduces a technology complementary to  OSGi, possibly superseding it. Also, Java modules introduces the possibility of building runtimes with reduced footprint.

See also [[Java Modules Plan|Java-modules-plan]].

__This feature is important for maintenance and for embedded systems.__

# Mathematics #
Support for mathematics would complete the Dotify feature set.

__This feature is useful for braille producers.__

# Non-standard hyphenation #
Support for non-standard hyphenation is already supported in some parts of the system, but it is not yet supported by the hyphenation library texhyphj nor by OBFL.

__This feature is useful for braille producers.__