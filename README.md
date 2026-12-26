# Status

**Experimental. Do not replicate.**

# Sunrise clock-hardware

These are the schematic and PCB files of the Sunrise clock.

The clock tries to wake the user gently. Digital LEDs (SK6812) simulate a sunrise while an I2S mono amplifier plays soothing sounds through a crappy speaker.

A user with dry eye syndrome can have trouble reading the time on 1 display. That is why there are 3 displays, which each show a few characters in a large font. There is no touch screen: large-ish tactile buttons let the user change settings without looking.

What the sunrise clock could look like:

![](Sunrise%20clock-3d.png)


This project uses my [Kicad library](https://github.com/atoomnetmarc/ATOOMNETKICAD).

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
