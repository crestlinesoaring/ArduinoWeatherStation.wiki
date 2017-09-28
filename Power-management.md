## Introduction
The weather station's only power source is a solar panel and battery storage.  Carefully managing this limited power supply is important, especially with relatively high power-consumption components such as the long-range radio.

## Power consumption
This is a list of the approximate power consumption of various devices:

| Component | Usage | Power | Purpose |
| - | - | - | - |
| Flood light | Only on demand at night | 12 Watts | Security |
| Ubiquiti radio | 30 seconds before transmission | 5-8 Watts | Network connection to base station |
| IP Camera | When energy is available | 4-5 Watts per camera, IR LEDs on | Security and webcams |
| Ethernet switch | When cameras in use | 3.1 Watts (2.1 Watts + 1 Watt extra from Ubiquiti) | Provide cameras access to the network |
| Ethernet shield | 5 seconds before transmission | 1 Watt (150mA@5V + 30% DC-DC converter) | Arduino-network bridge |
| Arduino | All the time (sometimes sleeping) | 0.1 Watts (<14mA@5V + 30% DC-DC converter) | Central processor |
| Balance of system | All the time | <0.5 Watts? | Sensors, Charge Controller, DC/DC converter, Fan etc |
| Optical displays | ? | <2 Watts? | Speed Display, strobes, etc |

## Strategy
* All Cameras should be turned off for the night (and during low power during the day)
* All non-essential devices should be turned off when the battery goes below 11.5V
* Never used on board peripherals (USB) should be turned off.
* 30 seconds prior to each transmission, the Ubiquiti radio must be turned on, the Ethernet card 5 seconds before each transmission. Both can be turned of right after transmission.

P0) Hibernation. When battery goes below 11.5V
No data is collected, M ("M"= Mega) goes into the lowest possible power mode (that was a "Halt" in the past AVRs). We don't need any of it's internal timers running, as we do have an RTC which has power efficient (wake up) timers. The output of that timer can either reset or trigger an interrupt to wake up the M.
M turns on after each power reboot (each hour right now) to reevaluate conditions. 
Sends once a "P0" warning.

P1) lowest power, intended to give minimal data reading during a bad panel or dirt on the panel and such.
Like P0, but it wakes up to interrupts from the (reed relay of the) Anemometer and does it's work and goes back to P0. Before the next power reboot, it sends all accumulted data.
Sends once a "P1" warning.

P2) low power mode, like P1, but sends data more often, maybe each 10 minutes or so.
RTC timer set to wake up each 10 minutes.
Sends once a "P2" warning.

P3) Power Saver, Like P2, with addition of camera 3&4 snapshots each 5 minutes and maybe even shorter data transmissions (also 5 minutes?)
Sends once a "P3" warning.

P4) Like P3, with life data streaming but cameras (1-4) still snapshot only.

P5) daytime general full power operation. All cameras are on and can stream. Data is sent each minute.

P6) night time general, data is collected each minute and stored, each hour all stored data is sent.

  
  
  
There are four conditions with the powering of U and Eth and their recoveries/power ups.

1) under our control (power management/ power savings)
The "turn on U, wait 25 seconds, then turn on Eth, wait 5 seconds" is only for when we are in direct control of the U and Eth. It is used to turn the network on to submit the hourly reports at nights, or during power shortage, and later for the minute by minute uploads during days also  (it saves over 65% power / heat!)
This is not for after resets or power cycles.


2) Pboot (hourly or 12h or so) , or resets after U and Eth were powered down (night) .
Because a boot is involved, which waits 10 seconds, when the hourly 16 second power down happens, we can wait a shorter period as you said, 20 seconds wait for the U, and the Eth would be up by then anyhow.
Same applies when we had manually powered down the U and Eth, same 20 seconds wait for the U, and the Eth would be up by then anyhow

3) reset while all was on already (day).
Since the U and Eth are on already, no wait time is needed.

4) Power down mode
If at nights or other "off" times (while we powered off the U and Eth) a reset happens, both will be turned on (by default) for 10 seconds, then the program recognizes they should be off and turns them off again.

When Adriane boots it waits 10 seconds, and needs connectivity in those 10 seconds already & right away.
So the U is left on for now (it takes 30 seconds for the U to be ready).
The Eth becomes ready fast enough to catch the TFTP after a power on, but the TFTP must be really timed right, within a few seconds. I hope that Pi's TFTP can be configured as such. 



TODO: elaborate