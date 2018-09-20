## Dotify Studio
Development of a GUI for embossing PEF-files begun in 2007, simultaneously with the development of the PEF-format. The following design considerations were important at the time:
 1. It had to be accessible using screen reader. The GUI framework at the time, Swing, was not considered to be accessible. We suspect that this was primarily due to lack of proper support in screen readers, which in turn may have been caused by the unpopularity of Swing as an applications framework and the fact that most Swing applications wasn't developed or tested for accessibility. It was not due to flaws in the design of Swing itself, which supports accessibility. See https://docs.oracle.com/javase/tutorial/uiswing/misc/access.html
 1. It should be a single executable file that one could run without an installation process. This file would contain the application as well as the book. The idea was that this would allow people to use the PEF-format without actually having to see the PEF-files or worry about how to open them.

These requirements were met by an embedded mini server with the user's default web browser as UI (installing Java was admittedly still needed). The default browser could be expected to be supported by the user's screen readers as long as the HTML was reasonably well structured. Because the application needed to be very small, a custom web server was built to bridge the java application and the HTML-based user interface.

This application was called Easy Embossing Utility.

Easy Embossing Utility soon evolved to contain a preview of the book and around that time the installation free requirement was abandoned.

Over time, additional features were added, including the possibility to switch the open book from within the application, as well as the possibility to search for books based on metadata.

As more feature were added, it became increasingly difficult to maintain and develop. An effort was made to formalize the production of HTML in GUI components. While the development were promising, the amount of work needed to develop and maintain a custom GUI framework seemed disproportionate to the amount of work spent on features of the application. In addition to this, an interest in a more advanced GUI was growing: A GUI which could support not only the braille-utils APIs, but the dotify APIs as well.

For these reasons, in the spring of 2017 the Easy Embossing Utility application was wrapped in a new application which used Java FX for graphics framework. This application was called Dotify Studio. One by one, the features of the old application has moved to the new framework. In time replacing all, or most, of the old code.