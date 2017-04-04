# Introduction #
The Braille in Daisy Pipeline 2 project is completed. A new system, in part based on Dotify, is now available in the Daisy Pipeline 2. During the course of the project, several new features have been implemented and many parts of the system have been changed. Some of the goals set for Dotify in the spring of 2015 have been fulfilled, others have yet to be realized.

Things below that have been crossed out or marked with a progress indicator are changes made since the project ended.

# Things to improve #
- Validation
- Error messages
- Tables
- Epub/html
- XML data
- Volume breaking
- Task options

## Validation ##
In the DP2 environment, the input and output files are not validated, making the process of detecting errors in the input or in the conversion slower. See [dotify.task-api#7](https://github.com/brailleapps/dotify.task-api/issues/7) for way to implement this.

## Error messages ##
Error messages in the DP2 environment are not as good as they could be.

## Tables ##
Tables have been implemented, but could be improved. Speed could be improved by limiting the options tried. Also, there are some changes needed to the layout and the code should be cleaned up. See 
[#159](https://github.com/brailleapps/dotify/issues/159),
[#166](https://github.com/brailleapps/dotify/issues/166),
[#167](https://github.com/brailleapps/dotify/issues/167),
[#168](https://github.com/brailleapps/dotify/issues/168),
[#169](https://github.com/brailleapps/dotify/issues/169),
[#170](https://github.com/brailleapps/dotify/issues/170),
<del>[#177](https://github.com/brailleapps/dotify/issues/177),</del>[DONE]
[#186](https://github.com/brailleapps/dotify/issues/186).

## Epub/html ##
<del>Only the very fundamentals of epub/html support exists.</del> The layout of epub is inferior to that of DTBook. See <del>[#197](https://github.com/brailleapps/dotify/issues/197),</del> [DONE] [#8](https://github.com/brailleapps/dotify.task.impl/issues/8).

Only valid XHTML can be used.

## XML data ##
There are some restrictions in the handling of XML data that, while not urgent, can cause some problems in the long run, and should be resolved. Also, the code should be cleaned up. See
[#170](https://github.com/brailleapps/dotify/issues/170),
[#179](https://github.com/brailleapps/dotify/issues/179),
[#181](https://github.com/brailleapps/dotify/issues/181).

## Volume breaking ##
The volume breaking improvements planned within the project are not finished. Moving of block content off a sheet and onto the next one if a break occurs has not been implemented. See
[#6](https://github.com/brailleapps/dotify/issues/6),
[#61](https://github.com/brailleapps/dotify/issues/61),
[#93](https://github.com/brailleapps/dotify/issues/93),
[#104](https://github.com/brailleapps/dotify/issues/104),
[#180](https://github.com/brailleapps/dotify/issues/180),
<del>[#212](https://github.com/brailleapps/dotify/issues/212), </del>[DONE]
<del>[#2](https://github.com/brailleapps/dotify.formatter.impl/issues/2)</del>[DONE].

## Task options ##
<del>Task options with appropriate descriptions should be available to users, so that functionality that already exist can be used. See
[#81](https://github.com/brailleapps/dotify/issues/81).</del> [Done]

# Work  not started #
- Contracted braille (Swedish)
- Support for a braille translation format (e.g. [Liblouis table format](https://github.com/snaekobbi/liblouis-table-spec))
- Support for additional languages
- <del>Task assembly</del>
- Non-standard hyphenation
- Braille CSS
- Editing
- Java 9

## Contracted braille ##
Support for contracted braille was part of the original plan, but is still not started.

## Support for a braille translation format ##
Support for a braille translation format would make it easier to add new languages and is a missing piece in the suite of specifications.

## Support for additional languages ##
Supporting more languages would make it a better production tool.

## Task assembly ##
<del>Assembling the task system should be done automatically, based on the specification of each individual task. [DONE] See 
[#123](https://github.com/brailleapps/dotify/issues/123), 
[#153](https://github.com/brailleapps/dotify/issues/153),
[#2](https://github.com/brailleapps/dotify.task-api/issues/2)
and
the [Task API wiki](https://github.com/brailleapps/dotify.task-api/wiki).</del>

## Non-standard hyphenation ##
Support for non-standard hyphenation is already supported in some parts of the system, but it is not yet supported by the hyphenation library texhyphj nor by OBFL.

## Braille CSS ##
The support for Braille CSS that was developed in the project should also be made available in standalone Dotify.

## Editing ##
Adding support for an interactive braille editor is within reach, but requires a significant amount of work. [PLANNED]

## Java 9 ##
Java 9 will be highly relevant to the brailleapps projects, as Java 9 introduces a technology complementary to SPI and OSGi, possibly superseding one or both of the current technologies.

# Future ideas #
- Standalone GUI for Dotify
- CSS support
- Mathematics

## Standalone GUI for Dotify ##
A standalone GUI for Dotify based on the same technology as Easy Embossing Utility, but with less focus on embossing and more focus on supporting the full range of tools in Dotify/Braille Utils. The preview functionality should remain an important part of the new application. [STARTED]

## CSS support ##
A braille friendly interpretation of standard CSS instructions would enable users to easily convert any xml based document.

## Mathematics ##
Support for mathematics would complete the Dotify feature set.