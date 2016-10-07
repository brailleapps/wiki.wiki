#Creating a dynamic task assembly#

Adding a dynamic task assembly system to Dotify would greatly improve its flexibility and usefulness. The idea is that the assembly system would dynamically find and join individual parts into a whole process without any explicitly joining at compile time.

#Design#
This is a preliminary list of design considerations. 

##Assumption 0##
There are five main types of activities that should be supported:
- Identify `?>`
- Verify `!>`
- Fix `~>`
- Enhance `+>`
- Convert `->`

Note: Converting is the only type supported today, based on the properties available in the process of finding suitable parts.

Caveats: There might be additional types not listed above. E.g. a no-op task which only produces a side effect, such as copying the intermediary result or uploading files to a server.

##Assumption 1##
The file extension is sufficient to identify a file type.

Caveats: Even under this assumption, there is still one case that needs solving. Many xml-formats have the same extension (xml), but it would be useful if one could provide an implementation for a specific xml-format in a separate bundle.

##Assumption 2##
The item to identify is always a single file.

Caveats: The item may be a fileset, with or without a known manifest or master file. The item might be a URL.

##Assumption 3##
A set of properties can be used to select between several parts that operate with identical input and output formats. These properties must be separate from user provided arguments, as they serve a different purpose.

##Assumption 4##
User provided arguments can be used to toggle optional steps (e.g. validating an intermediary result) or to qualify or disqualify a specific part for evaluation.

##Assumption 5##
A validation of a source should be an optional hardwired part following the identification phase. A validation of the end result should be implied (should always be attempted). 

##Assumption 6##
A suitable process is as follows:
- Identifying phase [one or more parts that identify the material to the greatest detail possible]
- Validate the input (optional, default is off)
- Transforming phase [a mix of validation, transformation, enhancing]
- Validate the output (optional, default is on)

Caveats: Some identification processes requires detailed processing, pretty much identical to the actual transformation that is to be done if successful. The same can be said about validation. In many cases it would be wasteful to perform the same operations several times. Perhaps a part can include several of these types in one.

## Enhance ##
Properties of the enhance type:
- Inclusion of an enhance part in a path is always optional
- Inclusion of an enhance part is qualified for inclusion by input format _and_ specific keys and/or key-value combinations
- Enhancements are included in an arbitrary order
- Enhancements cannot be required by other parts
- Enhancements cannot make any assumptions about the state of the input except for its identity and validity
- An enhance part should be designed so that chaining the part any number of times directly after each other yields the same result as including the part only once.

#Evaluation Rules#
This section outlines a preliminary set of evaluation rules.

##Rule 1##
A path may only revisit a part if it's a read-only part.

##Rule 2 - Terminating ##
A path that is successfully completed ends the process.

##Rule 3##
A shorter path is preferred over a longer one, except in the identification phase.

###Example###
A shorter path might yield an inferior result in the identification phase. 

```file ?> xml !> xml -> obfl``` 

would be shorter than
 
```file ?> xml ?> dtbook !> dtbook -> obfl```

but would not be as good as the latter.

In this example, ?> indicates identifying, !> indicates verifying and -> indicates converting.

##Rule 4 - Failing ##
- If a part of type verify, enhance or convert fails, the process fails.
- If a part of type identify or fix fails, other viable parts may be tried with the same input.