## Introduction
The weather station's only power source is a solar panel and battery storage.  Carefully managing this limited power supply is important, especially with relatively high power-consumption components such as the long-range radio.

## Power consumption
This is a list of the approximate power consumption of various devices:

| Component | Usage | Power | Purpose |
| - | - | - | - |
| Flood light | Only on demand at night | 12 Watts | Security |
| Ubiquiti radio | Daytime | 5-8 Watts | Network connection to base station |
| IP Camera | When energy is available | 4-5 Watts per camera, IR LEDs on | Security and webcams |
| Ethernet switch | When cameras in use | 3.1 Watts (2.1 Watts + 1 Watt extra from Ubiquiti) | Provide cameras access to the network |
| Ethernet shield | Daytime | 1 Watt (150mA@5V + 30% DC-DC converter) | Arduino-network bridge |
| Arduino | All the time (sometimes sleeping) | 0.1 Watts (<14mA@5V + 30% DC-DC converter) | Central processor |
| Balance of system | ? | <0.5 Watts? | Sensors, etc |

## Strategy
* All network-associated devices should be turned off for the night (and in between updates during the day?)
* All non-essential devices should be turned off when the battery goes below XXX

TODO: elaborate