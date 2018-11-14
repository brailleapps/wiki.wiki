## Implementations
Implementations can be shared in a variety of ways. In the case of Dotify components, the easiest and most efficient way is of course to use the Java API's. Other techniques have to be utilized for sharing between technical platforms.

<dl>
<dt>Converters</dt>
<dd>It is possible to share the component that is responsible for interpreting the source format. A good example of this is the Braille CSS to OBFL code in the Daisy Pipeline 2.</dd>


<dt>Formatter</dt>
<dd>The formatter can be shared between different systems. Again, the Daisy Pipeline 2 includes the Dotify formatter, but doesn't necessarily use all the other components.</dd>

<dt>Translation</dt>
<dd>The translation component might be the most interesting component to interchange.</dd>

<dd>Our aim is to create an interface flexible enough to be able to benefit from existing translations in Dotify (and the other way around).</dd>

<dt>Hyphenation</dt>
<dd>A hyphenation component could of course be shared between different systems. They don't even have to be braille systems.</dd>

<dt>Embossing</dt>
<dd>Even if you have a completely different system for producing braille, you could still benefit from the embossing support in <a href="https://github.com/brailleapps/braille-utils.impl">braille-utils.impl</a>.</dd>
</dl>

## Files
A file that complies with a specification can be shared between systems, even if they share none of the code. Sharing files is therefore often a good way to begin a joint effort.

<dl>
<dt>OBFL</dt>
<dd>The OBFL-format is a well defined format that can be used to specify the braille formatting in one system and produce it in a different one.</dd>

<dt>PEF</dt>
<dd>The PEF-format is a well defined format that can reliably be used for transferring braille between systems.</dd>

<dt>Translation rules</dt>
<dd>Sharing translation rules is a great way of enhancing value in any braille system, as long as there is a reliable specification on which to base the files on.</dd>

<dt>Translation tests</dt>
<dd>Sharing translation tests could be a way to ensure that a translation meets some common level of quality, even if the translation rules themselves cannot be shared.</dd>

<dt>Hyphenation patterns</dt>
<dd>As is the case with translation rules, sharing the hyphenation definitions can greatly enhance any system dealing with hyphenations. Since hyphenation patterns are quite simple, this shouldn't be much of a problem.</dd>

<dt>Localization data</dt>
<dd>Language translations are created again and again, sometimes even within the same software! If these could be shared easily, it could reduce the amount of work needed to support different languages. One challenge is that translations could be context dependent.</dd>
</dl>