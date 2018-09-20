# History

## Braille Utils
After the PEF-format had been created in 2007, it became evident that embosser manufacturers couldn't commit to implementing support for the format directly in their embossers for the forseable future. Therefore, support for the PEF-format was implemented in the Daisy Pipeline. The first purpose was to support embossing of PEF-files and converting them to text. Over time other tasks were added to aid the production process. Converting from text to PEF was added to support conversion of existing braille files. The addition of validation made the process more reliable. The split and merge functionality enabled producers who were using software that couldn't handle multiple volumes at once to continue working with that software. Eventually, these features were moved from the Daisy Pipeline and collected in a separate project called Braille Utils with its own CLI. The code moved to Google code in late 2010 and again to Github in the spring of 2015. 

## Dotify
The story began in 2006 with the _Braille In Daisy_ project. In that project, we attempted to include Braille in the Daisy Consortium family of formats. During a meeting in Stockholm in December 2006, ideas for a new Braille translator system based on XSL-FO was presented by SBS representatives. We all felt that the idea was worth investigating.

Time went by, and when the moment came to develop these ideas, the _Braille In Daisy_ project had unfortunately come to a halt. The work was continued by the Swedish Library of Talking Books and Braille alone. As the first prototype evolved, many issues with XSL-FO surfaced. The concept was holding up, but stretching XSL-FO to the task felt more than a little strained. For example, the output of Apache FOP was far from ideal for text only rendering, and contained many measurements and units that could not be ignored yet provided little benefit for the intended product. Hence, XSL-FO was abandoned, but the vision for the design stayed with us as we developed a new formatting language for text only media, and later specifically for Braille.

For the sake of collaboration, the code for Dotify was kept in the Daisy Pipeline repository as a so called _transformer_. However, we later realized that the code had grown far beyond the scope of a simple transformer, and moved the code to Google code in early 2011 (shortly after the system was dubbed **Dotify**). In the spring of 2015, the code was moved again - this time to GitHub.

The legacy of the days as a Daisy Pipeline transformer were for a long time evident in the use of the org.daisy.util package, but it too were replaced when integration with Daisy Pipeline 2 started in 2015.

In February 2017, the Braille Utils CLI were merged into the Dotify CLI.