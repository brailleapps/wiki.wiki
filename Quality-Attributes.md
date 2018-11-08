_This section summarizes quality attributes (also referred to as non-functional requirements)._

Audience: Technical people in the software development team.

***

Quality attributes (also referred to as "non-functional requirements") are important, because they have the greatest influence on the software architecture.

A quality attribute scenario should have the following parts:
- Source of stimulus. This is some entity (a human, a computer system, or any other actuator) that generated the stimulus.
- Stimulus. The stimulus is a condition that needs to be considered when it arrives at a system.
- Environment. The stimulus occurs within certain conditions. The system may be in an overload condition or may be running when the stimulus occurs, or some other condition may be true.
- Artifact. Some artifact is stimulated. This may be the whole system or some pieces of it.
- Response. The response is the activity undertaken after the arrival of the stimulus.
- Response measure. When the response occurs, it should be measurable in some fashion so that the requirement can be tested.

From http://www.ece.ubc.ca/~matei/EECE417/BASS/ch04lev1sec3.html

## Usability
- Support localization
- APIs that might be exposed to users should been designed to provide:
  - sufficient user oriented information, such as name, description and accepted values
  - relevant options, given the user's context and environment

### Accessibility
| Source | Stimulus | Artifact | Environment | Response | Response measure |
|--|--|--|--|--|--|
| A user | uses | the system | with screen reader or braille display | to perform tasks | successfully |

## Reliability
An error free output is important, because the result may not be manually checked. Therefore, improve reliability by discarding any incorrect output and informing the user. Examples of situations where the output should be discarded include:
- Characters that cannot be translated to braille
- Text that is truncated
- File format errors

This improves the amount of feedback from users and, with time, the reliability of the system.

In addition, to prevent faults, implementations should:
- use immutable objects when suitable
- be thread safe

## Performance
| Source | Stimulus | Artifact | Environment | Response | Response measure |
|--|--|--|--|--|--|
| A user | starts a job | in the system | under normal operations | each step of the job is completed | within 500 ms |
| A user | starts a job | in the system | under normal operations | the job is completed | within 10 seconds |

Also use shared resources efficiently (for example memory).

## Modifiability
Braille translation and formatting requirements are diverse. Knowing all the requirements beforehand is impossible. Therefore, a high degree of modifiability is key.

| Source | Stimulus | Artifact | Environment | Response | Response measure |
|--|--|--|--|--|--|
| A developer | adds a locale | to the user interface, to localized product texts or to the hyphenation algorithm | at compile time | by adding and testing the files needed | in less than 15 minutes |
| A developer | adds a locale | to braille translator or to written numbers | at compile time | by adding the required discovery mechanism to an existing implementation | in less than 15 minutes |
| A system manager | adds a plugin | to the system | at configuration time | by adding the artifact to the plugins folder | in less than 30 seconds |

Plugins:
 - embosser
 - paper
 - table
 - export action
 - preview provider
 - configuration template
 - braille translator
 - hyphenator
 - written numbers implementation
 - etc

### Tactics for modifiablity

- Maintain semantic coherence
- Generalize functionality. The more general a functionality is, the more likely that requested changes can be made by adjusting the input rather than by modifying the functionality. 
- Support runtime registration
- Restrict communication paths
- Use information hiding
- Use an intermediary, such as a factory.

## Portability
The system should be runnable on Windows, Linux and MacOS.
