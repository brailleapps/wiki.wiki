#Creating a dynamic task assembly#

Adding a dynamic task assembly system to Dotify would greatly improve its flexibility and usefulness. The idea is that the assembly system would dynamically find and join individual parts into a whole process without any explicitly joining at compile time.

#Design#
This is a preliminary list of design considerations. 

##Task Types##
Converting and enhancing are the only types supported today, but there are several main types of activities that should be supported:
- Identify `?>`
- Verify `!>`
- Fix `~>`
- Tap `^>`
- Enhance `+>`
- Convert `->`

There might be additional types not listed above. 

### Identify ###
####Assumption 1####
The file extension is sufficient to identify a file type.

Caveats: Even under this assumption, there is still one case that needs solving. Many xml-formats have the same extension (xml), but it would be useful if one could provide an implementation for a specific xml-format in a separate bundle.

####Assumption 2####
The item to identify is always a single file.

Caveats: The item may be a fileset, with or without a known manifest or master file. The item might be a URL.

### Convert ###
Properties of the convert type:
- Inclusion of a converter in a path is determined by its usefulness in reaching the target format
- Converters are included in the order required by input and target format
- Converters can assume that the input is correctly identified and validated
- Converters should return a valid result of the specified format

### Enhance ###
Properties of the enhance type:
- Inclusion of an enhancer in a path is always optional
- An enhancer is qualified for inclusion by input format _and_ specific keys and/or key-value combinations supplied by the user
- Enhancements are included in an arbitrary order
- Enhancements cannot be required by other parts
- Enhancements cannot make any assumptions about the state of the input except for its identity and validity
- An enhancer should be designed so that chaining the part any number of times directly after each other yields the same result as including the part only once.

###Tap###
Tap is a read-only task which produces a side effect, such as copying the intermediary result or uploading files to a server.

Properties of the tap type:
- Inclusion of a tap in a path is always optional
- A tap is qualified for inclusion by input format _and_ specific keys and/or key-value combinations supplied by the user

Caveats: The location of the tap could be important (that is to say, before or after enhancements), but could perhaps be configurable (first/last).

##Phases##
The basic process should be as follows:
- Identifying phase [one or more parts that identify the material to the greatest detail possible]
- Source validation
- Transforming phase [a combination of enhancers (E) and converters (C) matching `(E*C)+E*`]
- Result validation

**Phases overview**
![Phases overview](https://docs.google.com/drawings/d/1Pt8HNio4ej2GulDxaIYWQ72mzSRY_C49MbcIsv4IXDQ/pub?w=976&h=263)
_The above image outlines the task system's phases. Note that the only error condition depicted here is when a fix has already been attempted, but the input format is still invalid. Obviously, many other error conditions exist, but these are not included here, because they are on a lower level and irrelevant to the purpose of this image._

In the above process, validation is explicitly included before the source has been altered by the system and at the very end where a result is delivered to the user. Source validation is relevant to the user, as it can be used to avoid potential problems before they enter the system. Result validation is relevant to the user, who might want to know that the result is flawed. In addition to this, validation can also be performed between each of the transformation steps. This can however be time consuming and of limited value to the user.

Caveats: Some identification processes requires detailed processing, pretty much identical to the actual transformation that is to be done if successful. The same can be said about validation. In many cases it would be wasteful to perform the same operations several times. Perhaps a part can include several of these types in one.

##Assumption 1##
A set of properties can be used to select between several parts that operate with identical input and output formats. These properties must be separate from user provided arguments, as they serve a different purpose.

###Example###
Assuming, for example, that a DTBook file is identified simply as xml due to the file's extension. In this case, properties provided in the identification phase could be used to describe the difference between xml in general and DTBook:

```
rootElement=dtbook
rootNamespace=http://www.daisy.org/z3986/2005/dtbook/
```  

This information could consequently be required by any task operating only on DTBook xml.

##Assumption 2##
User provided arguments can be used to toggle optional steps (e.g. validating an intermediary result) or to qualify or disqualify a specific part for evaluation.

#Evaluation Rules#
This section outlines a preliminary set of evaluation rules.

##Rule 1 - Revisiting##
A path may only revisit validation parts.

##Rule 2 - Terminating ##
A path that is successfully completed ends the process.

##Rule 3a - Path length, Identification phase##
In the identification phase, the means of identification should be exhausted.

###Example###
A shorter path might yield an inferior result in the identification phase. 

```file ?> xml !> xml -> obfl``` 

would be shorter than
 
```file ?> xml ?> dtbook !> dtbook -> obfl```

but would not be as good as the latter.

In this example, ?> indicates identifying, !> indicates verifying and -> indicates converting.

##Rule 3b - Path length, Transformation phase##
In the transformation phase, a shorter path is preferred over a longer one.

##Rule 4 - Failing ##
- If a part of type verify, enhance or convert fails, the process fails.
- If a part of type identify or fix fails, other viable parts may be tried with the same input.