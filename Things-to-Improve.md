# From the Daisy Pipeline 2 project #
## Validation [STARTED] ##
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
[#186](https://github.com/brailleapps/dotify/issues/186).

## Epub/html ##
The layout of epub is inferior to that of DTBook. See [#8](https://github.com/brailleapps/dotify.task.impl/issues/8).

Only valid XHTML can be used.

## XML data ##
There are some restrictions in the handling of XML data that, while not urgent, can cause some problems in the long run, and should be resolved. Also, the code should be cleaned up. See
[#170](https://github.com/brailleapps/dotify/issues/170),
[#179](https://github.com/brailleapps/dotify/issues/179),
[#181](https://github.com/brailleapps/dotify/issues/181).

## Volume breaking ##
The volume breaking improvements planned within the project are not finished. Moving of block content off a sheet and onto the next one if a break occurs has not been implemented. See
[#6](https://github.com/brailleapps/dotify/issues/6),
<del>[#61](https://github.com/brailleapps/dotify/issues/61)</del>,
<del>[#93](https://github.com/brailleapps/dotify/issues/93)</del>,
[#104](https://github.com/brailleapps/dotify/issues/104),
<del>[#180](https://github.com/brailleapps/dotify/issues/180)</del>.

## Contracted braille ##
Support for Swedish contracted braille was part of the original plan, but is still not started.

# Other #
## Dotify Studio ##
Dotify Studio is the most ambitions implementation of the brailleapps apis yet, but so far it doesn't support the full range of tools found in Dotify/Braille Utils. See
[#33](https://github.com/brailleapps/dotify-studio/issues/33), 
[#36](https://github.com/brailleapps/dotify-studio/issues/36).