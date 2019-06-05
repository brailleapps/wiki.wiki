## What to localize?
There are several places where localization is required to fully support a locale. Localization is needed for:
* user interactions
* braille translations
* other product translations (the product produced by Dotify contains language specific features, for example hyphenations)

## How much localization is required?
Localization for a particular locale may in fact involve adding support for several locales. For the user interface, it is often sufficient to only add support for one locale, but the product that you are planing to produce may require additional locales besides the one you use for the user interface. The braille translation for a particular locale might also have one or more contraction variants. While these are not part of the locale definition as such, these variants are specific to the locale and must therefore be implemented as well, in order to fully support a specific locale.

## Current localization support

_Note that some languages may not show up in a user interface, even if they are listed below._

|Language|User interface|Braille|Hyphenation|Product texts|Written numbers|
|---|---|---|---|---|---|
|Afrikaans| |&#x2713;|&#x2713;| | |
|Arabic| |&#x2713;| | | |
|Armenian| | |&#x2713;| | |
|Assamese| |&#x2713;|&#x2713;| | |
|Awadhi| |&#x2713;| | | |
|Basque| | |&#x2713;| | |
|Bengali| |&#x2713;|&#x2713;| | |
|Braj| |&#x2713;| | | |
|Bulgarian| | |&#x2713;| | |
|Catalan| |&#x2713;|&#x2713;| | |
|Cherokee| |&#x2713;| | | |
|Chinese (Latin)| | |&#x2713;| | |
|Croatian| |&#x2713;|&#x2713;| | |
|Czech| |&#x2713;|&#x2713;| | |
|Danish| |&#x2713;|&#x2713;|&#x2713;| |
|Dutch| |&#x2713;|&#x2713;| | |
|Dutch (Belgium)| |&#x2713;| | | |
|English|&#x2713;|&#x2713;|&#x2713;|&#x2713;|&#x2713;|
|English (United Kingdom)| |&#x2713;|&#x2713;| | |
|English (United States)| |&#x2713;|&#x2713;|&#x2713;| |
|Esperanto| |&#x2713;|&#x2713;| | |
|Esperanto (xsistemo)| |&#x2713;| | | |
|Estonian| | |&#x2713;| | |
|Finnish| |&#x2713;|&#x2713;|&#x2713;|&#x2713;|
|Finnish (Finland)| | |&#x2713;|&#x2713;|&#x2713;|
|French| |&#x2713;|&#x2713;| | |
|French (France)| | |&#x2713;| | |
|Gallegan| | |&#x2713;| | |
|Geez| |&#x2713;| | | |
|German| |&#x2713;|&#x2713;|&#x2713;| |
|German (Germany)| | |&#x2713;|&#x2713;| |
|Greek| |&#x2713;| | | |
|Gujarati| |&#x2713;|&#x2713;| | |
|Hawaiian| |&#x2713;| | | |
|Hindi| |&#x2713;|&#x2713;| | |
|Hungarian| |&#x2713;|&#x2713;| | |
|Icelandic| | |&#x2713;| | |
|Indonesian| | |&#x2713;| | |
|Interlingua| | |&#x2713;| | |
|Inuktitut| |&#x2713;| | | |
|Irish| |&#x2713;|&#x2713;| | |
|Italian| | |&#x2713;| | |
|Kannada| |&#x2713;|&#x2713;| | |
|Khasi| |&#x2713;| | | |
|Korean| |&#x2713;| | | |
|Lao| | |&#x2713;| | |
|Latin| | |&#x2713;| | |
|Latvian| |&#x2713;|&#x2713;| | |
|Lithuanian| |&#x2713;|&#x2713;| | |
|Malayalam| |&#x2713;|&#x2713;| | |
|Manipuri| |&#x2713;| | | |
|Maori| |&#x2713;| | | |
|Marathi| |&#x2713;|&#x2713;| | |
|Mongolian| |&#x2713;| | | |
|Nepali| |&#x2713;| | | |
|Norwegian|&#x2713;|&#x2713;|&#x2713;|&#x2713;|&#x2713;|
|Norwegian (Norway)| | |&#x2713;|&#x2713;|&#x2713;|
|Norwegian Bokmål| | |&#x2713;| |&#x2713;|
|Norwegian Nynorsk| | |&#x2713;| |&#x2713;|
|Oriya| |&#x2713;|&#x2713;| | |
|Panjabi| |&#x2713;|&#x2713;| | |
|Persian| |&#x2713;| | | |
|Polish| |&#x2713;|&#x2713;| | |
|Portuguese| |&#x2713;|&#x2713;| | |
|Romanian| | |&#x2713;| | |
|Russian| |&#x2713;|&#x2713;| | |
|Sanskrit| |&#x2713;|&#x2713;| | |
|Serbian| |&#x2713;| | | |
|Serbian (Latin)| | |&#x2713;| | |
|Sindhi| |&#x2713;| | | |
|Slovak| |&#x2713;| | | |
|Slovenian| |&#x2713;|&#x2713;| | |
|Spanish| |&#x2713;|&#x2713;| | |
|Swedish|&#x2713;|&#x2713;|&#x2713;|&#x2713;|&#x2713;|
|Swedish (Sweden)|&#x2713;|&#x2713;|&#x2713;|&#x2713;|&#x2713;|
|Tamil| |&#x2713;|&#x2713;| | |
|Telugu| |&#x2713;|&#x2713;| | |
|Turkish| |&#x2713;|&#x2713;| | |
|Turkmen| | |&#x2713;| | |
|Ukrainian| | |&#x2713;| | |
|Urdu| |&#x2713;| | | |
|Vietnamese| |&#x2713;| | | |
|Welsh| |&#x2713;|&#x2713;| | |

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