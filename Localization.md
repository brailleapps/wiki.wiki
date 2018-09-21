# Localization

## What to localize?
There are several places where localization is required to fully support a locale. Localization is needed for:
* user interactions
* braille translations
* other product translations (the product produced by Dotify contains language specific features, for example hyphenations)

## How much localization is required?
Localization for a particular locale may in fact involve adding support for several locales. For the user interface, it is often sufficient to only add support for one locale, but the product that you are planing to produce may require additional locales besides the one you use for the user interface. The braille translation for a particular locale might also have one or more contraction variants. While these are not part of the locale definition as such, these variants are specific to the locale and must therefore be implemented as well, in order to fully support a specific locale.

## Current localization support

|Area|En|Sv&#x2020;|No|De|Da|Fi|
|---|---|---|---|---|---|---|
|Dotify Studio user interface|&#x2713;|&#x2713;|&#x2713;|-|-|-|
|Braille translations|-|&#x2713;|-|-|-|-|
|Hyphenation&#x2021;|&#x2713;|&#x2713;|&#x2713;|&#x2713;|&#x2713;|-|
|Product texts|&#x2713;|&#x2713;|&#x2713;|&#x2713;|&#x2713;|-|
|Written numbers|&#x2713;|&#x2713;|&#x2713;|-|-|&#x2713;|

&#x2020; Some localization items require the `sv-SE` locale and does not support the `sv` locale. This is a known issue, see https://github.com/brailleapps/issues/issues/22.

&#x2021; Hyphenation for around 50 additional locales are supported, but not listed here because they were imported in a bulk from another source (i.e. noone is caring for them).

## Localization entry points
### Dotify Studio user interface
In dotify-studio: [application/l10n](https://github.com/brailleapps/dotify-studio/tree/master/src/application/l10n) and [application/ui/impl/export](https://github.com/brailleapps/dotify-studio/tree/master/src/application/ui/impl/export)

### Braille translations
To add support for braille translation, implement the [translator API](http://brailleapps.github.io/dotify.api/latest/javadoc/index.html?org/daisy/dotify/api/translator/package-summary.html). For reference implementations, see 
[org/daisy/dotify/translator/impl](https://github.com/brailleapps/dotify.translator.impl/tree/master/src/org/daisy/dotify/translator/impl).

### Hyphenation
In dotify.hyphenator.impl: [org/daisy/dotify/hyphenator/impl/hyphenation-catalog.xml](https://github.com/brailleapps/dotify.hyphenator.impl/blob/master/src/org/daisy/dotify/hyphenator/impl/hyphenation-catalog.xml) and [org/daisy/dotify/hyphenator/impl/resource-files](https://github.com/brailleapps/dotify.hyphenator.impl/tree/master/src/org/daisy/dotify/hyphenator/impl/resource-files)

### Product texts
In dotify.task.impl: [org/daisy/dotify/tasks/impl/input/xml/resource-files](https://github.com/brailleapps/dotify.task.impl/blob/master/src/org/daisy/dotify/tasks/impl/input/xml/resource-files)

### Written numbers
To add support for written numbers, implement the [text API](http://brailleapps.github.io/dotify.api/latest/javadoc/index.html?org/daisy/dotify/api/text/package-summary.html). For reference implementations, see
[org/daisy/dotify/text/impl](https://github.com/brailleapps/dotify.text.impl/tree/master/src/org/daisy/dotify/text/impl). 

## Areas without localization support
Areas that lack support for localization, but could possibly benefit from it include:
* The Dotify CLI user interface (see https://github.com/brailleapps/dotify-cli/issues/15)
* Task parameters and descriptions (see https://github.com/brailleapps/streamline-api/issues/13)
* Error messages (see https://github.com/brailleapps/issues/issues/25)

## Monitor changes
If you want to be notified when localization updates are needed, you can monitor specific files using this tool (not tested):
https://app.github-file-watcher.com/