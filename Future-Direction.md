# Introduction #
This document contains and overview of future plans and current progress. Strike through text is used to indicate recent changes, most often when something has been completed.

# Work  not started #
- Contracted braille (Swedish)
- Support for a braille translation format (e.g. [Liblouis table format](https://github.com/snaekobbi/liblouis-table-spec))
- Support for additional languages
- Non-standard hyphenation
- Braille CSS
- Editing
- Java 9

## Contracted braille ##
Support for contracted braille was part of the original plan, but is still not started.

## Support for a braille translation format ##
Support for a braille translation format would make it easier to add new languages and is a missing piece in the suite of specifications.

## Support for additional languages ##
Supporting more languages would make it a better production tool.

## Non-standard hyphenation ##
Support for non-standard hyphenation is already supported in some parts of the system, but it is not yet supported by the hyphenation library texhyphj nor by OBFL.

## Braille CSS ##
The support for Braille CSS that was developed in the project should also be made available in standalone Dotify.

## Editing ##
Adding support for an interactive braille editor is within reach, but requires a significant amount of work. [PLANNED]

## Java 9 ##
Java 9 will be highly relevant to the brailleapps projects, as Java 9 introduces a technology complementary to SPI and OSGi, possibly superseding one or both of the current technologies.

# Future ideas #
- Standalone GUI for Dotify
- CSS support
- Mathematics

## Standalone GUI for Dotify ##
A standalone GUI for Dotify based on the same technology as Easy Embossing Utility, but with less focus on embossing and more focus on supporting the full range of tools in Dotify/Braille Utils. The preview functionality should remain an important part of the new application. [STARTED]

## CSS support ##
A braille friendly interpretation of standard CSS instructions would enable users to easily convert any xml based document.

## Mathematics ##
Support for mathematics would complete the Dotify feature set.