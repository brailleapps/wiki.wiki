Daisy Pipeline 2 supports most of the Dotify API. So why is Dotify Studio needed? Compared to Daisy Pipeline 2, Dotify Studio has a number of advantages:
 - It offers features beyond the scope of the Pipeline framework and UI, such as
   - a more interactive experience when creating braille from source documents
   - better support for embossing
   - support for file editing and previewing
 - Better localization support
 - Developers don't need to learn XProc

In addition, Dotify Studio can find features dynamically at runtime without the need for compile time configuration.

Both the original Daisy Pipeline and Daisy Pipeline 2 uses static files to join conversion units into a complete conversion chain. This means that changes or additions to Dotify components may not show up in the Daisy Pipeline 2 UI unless extra care is taken when updating these. In Dotify Studio, most changes appear by simply updating or adding the jar-file in question.
