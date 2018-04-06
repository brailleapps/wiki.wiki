# Components
All components listed below are Java API's with factories where implementations can be discovered using SPI and/or OSGi.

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

# Workflows #
We have tried to identify possible points of implementation interchange by looking at the overall process involved when creating a Braille document.

## Classic work-flow
In a classic braille work-flow, documents are created, edited and embossed in a Braille editor. This work-flow is fine for personal use, but it is inefficient for large scale production where several products might be created from the same source.

![https://docs.google.com/drawings/d/1OujUaDDdmyntxvpitcBL_Fel98ARItqZGmjH_76OnE8/pub?w=1284&h=511&nonsense=image.png](https://docs.google.com/drawings/d/1OujUaDDdmyntxvpitcBL_Fel98ARItqZGmjH_76OnE8/pub?w=1284&h=511&nonsense=image.png)

## Modular work-flow
In a modular work-flow, each module is focused on a specific task. Dotify is designed with this work-flow in mind. However, Dotify does not extend to all these components, and that is part of the point: _it shouldn't!_

![https://docs.google.com/drawings/d/1oXfr8_f0lKkomut69qySAMKKkf35cofmwXPWBH9PZSA/pub?w=1670&h=528&nonsense=image.png](https://docs.google.com/drawings/d/1oXfr8_f0lKkomut69qySAMKKkf35cofmwXPWBH9PZSA/pub?w=1670&h=528&nonsense=image.png)

### Scope of Dotify
The scope of Dotify includes the following top level components:
  1. [Source Format Interpreter](Source-format-interpreter)
  1. [Formatter](Formatter)
  1. [Translator](Translator)
  1. Hyphenator

The image below shows the relevant components in isolation.

![https://docs.google.com/drawings/d/1HduCLj3bXulcgdDwWaHuAM4Pfx0SM4V91JtZ9xXq2HQ/pub?w=1014&h=468&dummy=.jpg](https://docs.google.com/drawings/d/1HduCLj3bXulcgdDwWaHuAM4Pfx0SM4V91JtZ9xXq2HQ/pub?w=1014&h=468&dummy=.jpg)

#### Post processing within scope
The post processing step for PEF-files includes validating the output produced and optionally performing an additional conversion into an ASCII-braille file.

![https://docs.google.com/drawings/d/1ScJRJP701i2Gpe5XsJ4HqEpuU6EUs8KHx6Vo7NX6kc0/pub?w=713&h=432&dummy=.jpg](https://docs.google.com/drawings/d/1ScJRJP701i2Gpe5XsJ4HqEpuU6EUs8KHx6Vo7NX6kc0/pub?w=713&h=432&dummy=.jpg)

#### OBFL
[OBFL](https://github.com/braillespecs/obfl/wiki/Summary) also plays an important role in Dotify as it acts as a reference implementation for OBFL, but they are otherwise independent. Describing OBFL here helps avoid duplication when describing the other components.