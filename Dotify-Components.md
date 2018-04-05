# Components

## Hyphenator
Java API with factory. Implementations can register using SPI and/or OSGi. See the [project description](https://github.com/brailleapps/dotify.hyphenator.impl#dotifyhyphenatorimpl) of the default implementation for more information.

# Workflows #
We have tried to identify possible points of implementation interchange by looking at the overall process involved when creating a Braille document.

## Classic work-flow
In a classic braille work-flow, documents are created, edited and embossed in a Braille editor. This work-flow is fine for personal use, but it is inefficient for large scale production where several products might be created from the same source.

![https://docs.google.com/drawings/d/1OujUaDDdmyntxvpitcBL_Fel98ARItqZGmjH_76OnE8/pub?w=1284&h=511&nonsense=image.png](https://docs.google.com/drawings/d/1OujUaDDdmyntxvpitcBL_Fel98ARItqZGmjH_76OnE8/pub?w=1284&h=511&nonsense=image.png)

## Modular work-flow
In a modular work-flow, each module is focused on a specific task. Dotify is designed with this work-flow in mind. However, Dotify does not extend to all these components, and that is part of the point: _it shouldn't!_

![https://docs.google.com/drawings/d/1oXfr8_f0lKkomut69qySAMKKkf35cofmwXPWBH9PZSA/pub?w=1670&h=528&nonsense=image.png](https://docs.google.com/drawings/d/1oXfr8_f0lKkomut69qySAMKKkf35cofmwXPWBH9PZSA/pub?w=1670&h=528&nonsense=image.png)

### Scope of Dotify
The scope of Dotify includes the following top level components:
  1. [Source Format Interpreter](Source-format-interpreter)
  1. [Formatter](Formatter)
  1. [Translator](Translator)
  1. Hyphenator

The image below shows the relevant components in isolation.

![https://docs.google.com/drawings/d/1HduCLj3bXulcgdDwWaHuAM4Pfx0SM4V91JtZ9xXq2HQ/pub?w=1014&h=468&dummy=.jpg](https://docs.google.com/drawings/d/1HduCLj3bXulcgdDwWaHuAM4Pfx0SM4V91JtZ9xXq2HQ/pub?w=1014&h=468&dummy=.jpg)

#### Post processing within scope
The post processing step for PEF-files includes validating the output produced and optionally performing an additional conversion into an ASCII-braille file.

![https://docs.google.com/drawings/d/1ScJRJP701i2Gpe5XsJ4HqEpuU6EUs8KHx6Vo7NX6kc0/pub?w=713&h=432&dummy=.jpg](https://docs.google.com/drawings/d/1ScJRJP701i2Gpe5XsJ4HqEpuU6EUs8KHx6Vo7NX6kc0/pub?w=713&h=432&dummy=.jpg)

#### OBFL
[OBFL](https://github.com/braillespecs/obfl/wiki/Summary) also plays an important role in Dotify as it acts as a reference implementation for OBFL, but they are otherwise independent. Describing OBFL here helps avoid duplication when describing the other components.