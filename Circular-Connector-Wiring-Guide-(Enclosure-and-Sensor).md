The following guide depicts the wiring format for circular connectors used on enclosure and sensor cable side.

## General
The following table describes a 4-pin mapping of a circular connector, for a 3-pin just follow up to pin #3.
| Pin # | Description | Wire-Colour |
| --- | :---: | :---: |
| 1 | V+ | Red |
| 2 | V-/GND | Black |
| 3 | Data | White* |
| 4 | Misc/Heater | * |

\* Wire colour is a guideline, please use consistent wire combinations

## I2C
| Pin # | Description | Wire-Colour |
| --- | :---: | :---: |
| 1 | V+ | Red |
| 2 | V-/GND | Black |
| 3 | SCL | White* |
| 4 | SDA | Green* |

\* Wire colour is a guideline, please use consistent wire combinations

## Enclosure Connector Wiring NOTES
#### Metal Connectors
When using metal connectors for SDI-12 sensors, it has been noted that when there is no sensors connected, a pull down resistor is required to prevent logger from detected false sensors. Recommended 47k Ohm per sensor channel.
