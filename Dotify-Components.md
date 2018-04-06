# Components

All components are Java API's with factories where implementations can be discovered using SPI or OSGi.

![https://docs.google.com/drawings/d/1HduCLj3bXulcgdDwWaHuAM4Pfx0SM4V91JtZ9xXq2HQ/pub?w=1014&h=468&dummy=.jpg](https://docs.google.com/drawings/d/1HduCLj3bXulcgdDwWaHuAM4Pfx0SM4V91JtZ9xXq2HQ/pub?w=1014&h=468&dummy=.jpg)

## Source format interpreter
Source format interpreters acts as interpreter between a source format and OBFL, so that the formatter can understand how to perform the layout.

### Limitations
A single file is required as input and as output.

## Formatter
The formatting component aims to produce formatted braille using the OBFL-file as its input.

There are several places where translation has to be done while formatting. Therefore, the translation and hyphenation components are designed to be accessed from within the formatter.

### Functionality and features
  * Design enables support for complex braille rules
  * Design enables support for different output formats

## Translator
This component is responsible for:
  * braille translation, including
    * line breaking
    * braille style marker processing
  * hyphenation

The component is responsible for hyphenating and line breaking because doing so allows for special translation use cases that require knowledge about line breaking and hyphenation. For details, see [org.daisy.dotify.api.translator](http://brailleapps.github.io/dotify.api/latest/javadoc/?org/daisy/dotify/api/translator/package-summary.html) package.

### Functionality and features
  * Design allows support for a variety of co-existing implementations besides Java, e.g. based on
    * JavaScript
    * Liblouis tables
  * Translation component design allows support for complex/specialized translation rules, e.g.
    * Complex capitalization rules
    * use cases that are dependent on hyphenation/line breaking, such as number continuation sign and hyphenation point dependent translation
  * Marker processing component design allows support for:
    * complex contents and structure dependent braille markers
    * application filters (apply braille marker based on some criteria of the structure or contents)

## Hyphenator
This component is responsible for hyphenating text. See the [project description](https://github.com/brailleapps/dotify.hyphenator.impl#dotifyhyphenatorimpl) of the default implementation for more information.

### Functionality and features
  * The hyphenation component design allows support for non-standard hyphenation