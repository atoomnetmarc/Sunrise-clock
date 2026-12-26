# Status

**Experimental. Do not replicate.**

# Checklist V1.0 PCB

Worky (after workaround)?

:ballot_box_with_check: SD card auto disconnect when programming via USB\
:ballot_box_with_check: SD card, 1-bit SDIO\
:ballot_box_with_check: SD card, HSPI\
:ballot_box_with_check: RTC battery voltage follower opamp\
:ballot_box_with_check: 3.3V I2C\
:ballot_box_with_check: 5V I2C\
:ballot_box_with_check: INA219 current/power measuring\
:ballot_box_with_check: AT24C512C EEPROM\
:ballot_box_with_check: DS3231MZ mems RTC\
:ballot_box_with_check: BME280 sensor\
:ballot_box_with_check: MCP23017 I/O expander\
:ballot_box_with_check: LDR\
:ballot_box_with_check: LCD displays\
:ballot_box_with_check: Neopixel\
:ballot_box_with_check: Polyfuse F1\
:ballot_box_with_check: GPO2\
:ballot_box_with_check: I2S audio amplifier left channel (mono)\
:black_square_button: I2S audio amplifier right channel

# Errata

## V1.1

- Not built yet.

## V1.0

- VREF2 of U6 is incorrectly connected to +5V. It should be connected to EN. Workaround: disconnect the trace to VREF2 (pin7), then connect EN (pin8) and VREF2 together.
- BME280 module A5 is a 5V one. I changed it for a 3.3V one. Workaround: disconnect VCC from 5V and connect it to 3.3V.
- The ESP32 output is too low for the VIH (minimum high-level input voltage) of U8, a 74AHC125D on 5V. Workaround: change U8 from 74AHC125D to 74AHCT125D.
- The INTA output voltage of the MCP23017 exceeds the input voltage of the ESP32. Workaround: add a 4K7/10K resistor divider.
- When you power the ESP32 by USB, the entire board gets power, including the LED strip. The LED strip can pull more than USB can provide. Workaround: move D1 from parallel to ground and 5V to in series with 5V.
- External IO current measuring does not work with loads under 200mA and does not work great above that. Workaround: fit an INA219 module between the 5V input of J1 and the rest of the board.


[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
