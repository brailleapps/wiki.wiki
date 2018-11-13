# Components

![https://docs.google.com/drawings/d/e/2PACX-1vTZW1T0PYQhcw9WXoo1NaV1M1iEahEXVydhadKi-Eprg7c8JFhs2oB_GUUyhgbKlEegWlKfuf7p1Hi_/pub?w=1000&h=838&dummy=.jpg](https://docs.google.com/drawings/d/e/2PACX-1vTZW1T0PYQhcw9WXoo1NaV1M1iEahEXVydhadKi-Eprg7c8JFhs2oB_GUUyhgbKlEegWlKfuf7p1Hi_/pub?w=1000&h=838&dummy=.jpg)

Figure: Summary of important Dotify components.

## Streamline Engine
The Streamline Engine is responsible for converting between a source format and a target format. It finds a route from the source format to the target format using as many intermediary converters as necessary. For more information about the Streamline architecture, see the [Streamline wiki](https://github.com/brailleapps/streamline-api/wiki).

### Functionality and features
A large number of source formats can be funneled into a smaller number of formats for which converters to OBFL are available. Using this pattern, an efficient implementation process is created where additional source formats can be added without knowledge of OBFL and perhaps even using existing converters. For example, the [dotify.markdown](https://github.com/brailleapps/dotify.markdown) implementation provides a conversion from markdown to braille with very little effort (when added to Dotify).

## Tasks
A task converts between a source format and a target format. If the source and target formats are the same, it's called an _enhancer_. In the Dotify system, the converter between OBFL and PEF is the most important one, since that's where the layout is rendered.

### Functionality and features
Typically, the input and output are both single files, but file sets are also supported. In this case, a point of entry into the file set must be supplied, called a manifest file.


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

## Embosser
This component is responsible for communication with embossers.

### Functionality and features
  * Enables communication with any embosser through a common interface.

## Paper
This component is responsible for providing paper formats to be used with an embosser to:
 - verify space requirements
 - calculate margins

### Functionality and features
 - Provides a catalog of paper formats

## Table
This component is responsible for the mapping of braille patterns to characters transmitted to an embosser, with the intent to produce the same braille patterns on paper. The reverse is also possible, mapping characters to braille patterns.

This component is similar to the translator component, but it has a different purpose and different features.

### Functionality and features
  - Provides a mapping between braille patterns and the characters used by the embossers to represent the same braille patterns