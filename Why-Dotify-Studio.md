# Why Dotify Studio? #
Dotify Studio isn't the only nor the first GUI for the dotify and braille-utils APIs. For example, both the original Daisy Pipeline and the new Daisy Pipeline support most of the APIs. So why is Dotify Studio needed?

Dotify Studio is a desktop application that offers a seamless and interactive experience of almost all the dotify
and braille-utils APIs. No other application does this.

__What about Pipeline?__

Both versions of Pipeline uses static files to join conversion units into a complete conversion chain.
This means that changes or additions to dotify or braille-utils components may not show up in the GUI
unless extra care is taken when updating these. In Dotify Studio, most changes appear by simply updating
or adding the jar-file in question.

Neither of the Pipeline versions offer complete, up-to-date versions of the dotify and braille-utils 
components simply because updating them is a difficult and time-consuming process with substantial 
risk of regression. Dotify Studio doesn't have this problem, because it is specifically designed for
the dotify and braille-utils components.

## Features ##
 - Works as a "regular" desktop application
 - Can find features dynamically at runtime without the need for compile time configuration
 - Reduces the use of obscure technology

## Open Source ##
Dotify Studio is intended as an Open Source project, for example:
 - support for localization
 - specialized features are added dynamically through a commonly useful interface