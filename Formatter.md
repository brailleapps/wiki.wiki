# Formatter #
## Description ##
The formatting step aims to produce formatted braille using the OBFL-file as its input.

## Functionality and features ##
  * Design enables support for complex braille rules
  * Design enables support for different output formats

## Design ##
There are several places where translation has to be done while formatting. Therefore, the translation and hyphenation components are designed to be accessed from within the formatter.