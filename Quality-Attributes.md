Quality attributes (also referred to as "non-functional requirements") are important, because they have the greatest influence on the software architecture.

## Usability
- Support localization
- APIs that might be exposed to users should been designed to provide:
  - sufficient user oriented information, such as name, description and accepted values
  - relevant options, given the user's context and environment

### Accessibility
The applications should be usable with screen readers and braille displays.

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
In an interactive desktop environment, the time per step in the streamline engine should not exceed 500 ms.
In a server environment, the time per step in the streamline engine should not exceed 10 seconds.

Also use shared resources efficiently (for example memory).

## Modifiability
Braille translation and formatting requirements are diverse. Knowing all the requirements beforehand is impossible. Therefore, it is important to design for modifiability, for example:

- Maintain semantic coherence
- Generalize functionality. The more general a functionality is, the more likely that requested changes can be made by adjusting the input rather than by modifying the functionality. 
- Support runtime registration
- Restrict communication paths
- Use information hiding
- Use an intermediary, such as a factory.

## Portability
The system should be runnable on Windows, Linux and MacOS.
