# Design #

## Main technologies ##
 * Java 8 (or later)
 * XSLT 2.0 (or later)
* [PEF](https://github.com/braillespecs/pef)
* [OBFL](https://github.com/braillespecs/obfl)

## Additional technologies ##
Java SPI, StAX, OSGi, Schematron, Relax NG, [Streamline Engine](https://github.com/brailleapps/streamline-engine)

Building and testing: JUnit, Gradle, Git

## Design Goals ##
### Reliable ###
As Dotify is intended for high-volume, automated use, reliability and an error free output should be key aspects in any design choice. For example, loss of text or debug messages in the braille output are of course unacceptable.

### Modular ###
One design goal of Dotify is to establish a more [[modular approach|Dotify-Components]] to Braille translation and formatting.

### Server friendly ###
As multi core hardware is becoming commonplace it is desired to aim for thread safe implementations and use shared resources efficiently. In addition, the lifespan of objects should be carefully considered in order to avoid problems when running for an extended period of time.

### Correct braille ###
Anyone can make a braille system that gets 80% of a braille translation right.
That's why one important design goal for Dotify is allowing braille to be as complex as it is. There will always be a limit to what can be implemented, but it shouldn't be by design.