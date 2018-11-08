_This section describes what the system is all about, how it fits into the environment and who is using it._

Audience: Technical and non-technical people, inside and outside of the immediate software development team.


***

Dotify is an open source software system that can be used to create, emboss and manage braille files. It converts source documents into formatted braille. It also supports embossing and managing braille in PEF-format, for example converting to and from "braille" text formats.

_Dotify_ consists of two applications, _Dotify Studio_ and _Dotify CLI_. They have the same functionality, with a few exceptions. When distinction is necessary, their full names are used.

## Why use Dotify?
- Dotify is perhaps the world's most advanced braille production system, it is easy to use and easy for developers to extend.
- Dotify has been designed for high-volume, automated use from the very beginning, prioritizing reliability, speed and error free output.
- Dotify is a pure Java system which makes it suitable for various platforms and environments such as workstations, servers and devices. It runs on Linux, Mac and Windows without any platform specific configuration.
- The PEF-format (for embossing) and the OBFL-format (for formatting) are specified and maintained separately. This  separation ensures that errors and problems can be identified, discussed and resolved more efficiently. It also encourages other uses for these formats.
- Dotify uses a modular design where components can be added, replaced or integrated into other solutions individually.

## Dotify Studio System Context
Dotify Studio is a standalone JavaFX desktop application. It doesn't interact with any other systems. Three roles use the application: braille transcriber, copy operator and end user.

![https://docs.google.com/drawings/d/e/2PACX-1vR6VqSQ7WPgx2SUhiokLjkhei3GCLyeLDQX1Gsy3vYYqWjiDwVCbEX13W-7vk7L2LY87y-EJGyxAKpi/pub?w=800&h=590&dummy=.jpg](https://docs.google.com/drawings/d/e/2PACX-1vR6VqSQ7WPgx2SUhiokLjkhei3GCLyeLDQX1Gsy3vYYqWjiDwVCbEX13W-7vk7L2LY87y-EJGyxAKpi/pub?w=800&h=590&dummy=.jpg)

Figure: Dotify Studio system context

## Dotify CLI System Context
Dotify Studio is a standalone command line interface. It doesn't interact with any other systems. Three roles use the application: braille transcriber, copy operator and end user.

![https://docs.google.com/drawings/d/e/2PACX-1vTbK0bsiu6TZBapeTQUdPT32agSHbWuY-5gYGusdu4_hM0rUA__TTpj3tqSe2_FoQQmWIP9Fm2-EBjQ/pub?w=800&h=590&dummy=.jpg](https://docs.google.com/drawings/d/e/2PACX-1vTbK0bsiu6TZBapeTQUdPT32agSHbWuY-5gYGusdu4_hM0rUA__TTpj3tqSe2_FoQQmWIP9Fm2-EBjQ/pub?w=800&h=590&dummy=.jpg)

Figure: Dotify CLI system context