## Implementations
Implementations can be shared in a variety of ways. In the case of Dotify components, the easiest and most efficient way is of course to use the Java API's. Other techniques have to be utilized for sharing between technical platforms.

- [Converters](#converters)
- [Formatter](#formatter)
- [Translation](#translation)
- [Hyphenation](#hyphenation)
- [Embossing](#embossing)

### Converters
It is possible to share the component that is responsible for interpreting the source format. A good example of this is the Braille CSS to OBFL code in the Daisy Pipeline 2.

### Formatter
The formatter can be shared between different systems. Again, the Daisy Pipeline 2 includes the Dotify formatter, but doesn't necessarily use all the other components.

### Translation
The translation component might be the most interesting component to interchange.

Our aim is to create an interface flexible enough to be able to benefit from existing translations in Dotify (and the other way around). 

### Hyphenation
A hyphenation component could of course be shared between different systems. They don't even have to be braille systems.

### Embossing
Even if you have a completely different system for producing braille, you could still benefit from the embossing support in [braille-utils.impl](https://github.com/brailleapps/braille-utils.impl).

## Files
A file that complies with a given specification can be shared between systems, even if they share none of the code. Sharing files is therefore often a good way to begin a joint effort.

- [OBFL](#obfl)
- [PEF](#pef)
- [Translation rules](#translation-rules)
- [Translation tests](#translation-tests)
- [Hyphenation patterns](#hyphenation-patterns)
- [Localization data](#localization-data)

### OBFL
As described in [[Dotify History|History#dotify]], we have adopted an approach similar to XSL-FO for print formatting, using a specific language for Braille formatting rather than an xml+stylesheet approach. This has the advantage of being very flexible and streamlined to the task at hand. The possible downside is that it is perhaps more difficult to understand for non-developers than xml+stylesheet. However, an xml+stylesheet approach can always be appended to a formatting language implementation as a pre-processing step, if needed.

The format is called "Open Braille Formatting Language" (OBFL). For more information, see the [Github project for OBFL](http://github.com/braillespecs/obfl)

### PEF
The PEF-format is a well defined format that can reliably be used for transferring braille between systems.

### Translation rules
Sharing translation rules is a great way of enhancing value in any braille system, as long as there is a reliable specification on which to base the files on.

### Translation tests
Sharing translation tests could be a way to ensure that a translation meets some common level of quality, even if the translation rules themselves cannot be shared.

### Hyphenation patterns
As is the case with translation rules, sharing the hyphenation definitions can greatly enhance any system dealing with hyphenations. Since hyphenation patterns are quite simple, this shouldn't be much of a problem.

### Localization data
Language translations are created again and again, sometimes even within the same software! If these could be shared easily, it could reduce the amount of work needed to support different languages. One challenge is that translations could be context dependent.