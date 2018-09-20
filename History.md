## 2006
The story begins in 2006 with the _Braille In Daisy_ project. In that project, we attempted to include Braille in the Daisy Consortium family of formats.

Work on the PEF-format begins.

During a meeting in Stockholm in December 2006, ideas for a new Braille translator system based on XSL-FO was presented by SBS representatives. We all felt that the idea was worth investigating.

## 2007 : Braille Utils
After the PEF-format had been created in 2007, it became evident that embosser manufacturers couldn't commit to implementing support for the format directly in their embossers for the forseable future. Therefore, support for the PEF-format was implemented in the Daisy Pipeline. The first purpose was to support embossing of PEF-files and converting them to text. Over time other tasks were added to aid the production process:
- Converting from text to PEF was added to support conversion of existing braille files.
- The addition of validation made the process more reliable.
- The split and merge functionality enabled producers who were using software that couldn't handle multiple volumes at once to continue working with that software.

Eventually, these features were moved from the Daisy Pipeline and collected in a separate project called Braille Utils with its own CLI.

## 2007 : Easy Embossing Utility
Development of a GUI for embossing PEF-files begun in 2007, simultaneously with the development of the PEF-format. The following design considerations were important at the time:
 1. It had to be accessible using screen reader. The GUI framework at the time, Swing, was not considered to be accessible. We suspect that this was primarily due to lack of proper support in screen readers, which in turn may have been caused by the unpopularity of Swing as an applications framework and the fact that most Swing applications wasn't developed or tested for accessibility. It was not due to flaws in the design of Swing itself, which supports accessibility. See https://docs.oracle.com/javase/tutorial/uiswing/misc/access.html
 1. It should be a single executable file that one could run without an installation process. This file would contain the application as well as the book. The idea was that this would allow people to use the PEF-format without actually having to see the PEF-files or worry about how to open them.

These requirements were met by an embedded mini server with the user's default web browser as UI (installing Java was admittedly still needed). The default browser could be expected to be supported by the user's screen readers as long as the HTML was reasonably well structured. Because the application needed to be very small, a custom web server was built to bridge the java application and the HTML-based user interface.

This application was called Easy Embossing Utility.

Easy Embossing Utility soon evolved to contain a preview of the book and around that time the installation free requirement was abandoned.

## 2009
When the moment came to develop the ideas from the _Braille In Daisy_ project, it had unfortunately come to a halt. The work was continued by the Swedish Library of Talking Books and Braille alone. This system would be called **Dotify**, but not until 2011.

As the first prototype evolved, many issues with XSL-FO surfaced. The concept was holding up, but stretching XSL-FO to the task felt more than a little strained. For example, the output of Apache FOP was far from ideal for text only rendering, and contained many measurements and units that could not be ignored yet provided little benefit for the intended product. Hence, XSL-FO was abandoned, but the vision for the design stayed with us as we developed a new formatting language for text only media, and later specifically for Braille: **OBFL**.

## 2010 : Easy Embossing Utility
Additional features were added, including the possibility to switch the open book from within the application, as well as the possibility to search for books based on metadata.

## 2010 : Braille Utils
The code moved to Google Code in late 2010.

## 2011 : Dotify
For the sake of collaboration, the code for Dotify was kept in the Daisy Pipeline repository as a so called _transformer_. However, we realized that the code had grown far beyond the scope of a simple transformer, and moved the code to Google Code in early 2011 - shortly after the system was named Dotify.

## 2015
All code moved from Google Code to Github, as Google announced that they would shut Google Code down.

## 2015 : Dotify
The legacy of the days as a Daisy Pipeline transformer were for a long time evident in the use of the org.daisy.util package, but it too were replaced when integration with Daisy Pipeline 2 started in 2015.

## 2017 : Braille Utils
In February 2017, the Braille Utils CLI was merged into the Dotify CLI.

## 2017 : Dotify Studio
As more feature were added to Easy Embossing Utility, it became increasingly difficult to maintain and develop. An effort was made to formalize the production of HTML in GUI components. While the development were promising, the amount of work needed to develop and maintain a custom GUI framework seemed disproportionate to the amount of work spent on features of the application. In addition to this, an interest in a more advanced GUI was growing: A GUI which could support not only the Braille Utils API, but the Dotify API as well.

For these reasons, in the spring of 2017 the Easy Embossing Utility application was wrapped in a new application which used Java FX for graphics framework. This application was called Dotify Studio. One by one, the features of the old application has moved to the new framework. In time replacing all, or most, of the old code.

## 2018 : Braille Utils
In September 2018, the Braille Utils API were merged into the Dotify API.