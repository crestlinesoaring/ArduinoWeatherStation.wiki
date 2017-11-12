## Introduction
The weather station's power source is a solar panel and a battery.  Carefully managing this limited power is important, especially with relatively high power-consumption components such as the long-range radio.

## Power consumption
This is a list of the approximate power consumption of various devices:

| Component | Usage | Power (Watts) | Purpose |
| - | - | - | - |
| Flood light | Only on demand at night | 12 W | Security |
| Ubiquiti radio | 80 seconds prior to transmission | 5-8 W | Network connection to base station |
| IP Camera | When energy is available | 4-5 W per camera, IR LEDs on | Security and webcams |
| Ethernet switch | When cameras in use | 3.1 W (2.1W+1W extra for Ubiquiti's second Eth port) | Provide cameras access to the network |
| Ethernet shield | 5 seconds before transmission | 1 W (150mA@5V+losses) | Arduino<->network |
| Arduino | All the time (sometimes sleeping) | 0.3 W (<44mA@5V+losses) | Central processor |
| Balance of system | All the time | <0.5 W | Fan, Charge Controller, DC/DC converter, Sensors etc |
| Speed displays | When energy is available | 12 W | Speed Display, strobes, etc |

## "PowerCon" stages  
A series of power stages will dictate the allowance of power spending.
These are the stages which control the functionality (cameras off/snapshot/streaming) and transmission frequency of the MWX based on available power. The stages can be used to control an informational text superimposed onto the MWX CSS weather chart ("10m updates", "hourly updates") if needed. 

| P mode | power level | overlay text | description| Notes |
| - | - | - | - | - |
| 0 | no power | string sent once | Hibernation. When battery goes below 11.5V no data is collected, M ("M"= Mega) goes into the lowest possible power mode (Power Down w. all timers disabled). We don't need any of it's internal timers running, as we do have an RTC which has power efficient (Alarm) timers. The output of that timer can either reset the M or trigger an interrupt to wake up the M. |    - |  

M turns on after each power reboot (each hour right now) to reevaluate conditions.  
Changes "PX" to "P0" in the minute string, sends that string once.  

P1) lowest power, intended to give minimal data reading during a bad panel or dirt on the panel and such.  
Like P0, but it wakes up to interrupts from the reed relay of the Anemometer and does it's work and goes back to P0. Depending on power sends all accumulated data after the next Pboot.  
Changes "PX" to "P1" in the minute string.  

P2) low power mode, like P1, but sends data more often, maybe each 30 minutes or so.  
RTC timer set to wake up each 30 minutes.  
Changes "PX" to "P2" in the minute string.  

P3) Power Saver, Like P2, with addition of camera 3&4 snapshots each 20 minutes and data transmissions ea 20 minutes  
Changes "PX" to "P3" in the minute string.  

P4) Like P3, with life data streaming of cameras 4&5 and cameras 1&2 snapshot only.  
Changes "PX" to "P4" in the minute string.  

P5) daytime general full power operation. All cameras are on and can stream. Data is sent each minute (5?).  
Changes "PX" to "P5" in the minute string.  

P6) night time general, data is collected each minute and stored.  
With the first transmission at sunrise, all accumulated data is sent.  
Changes "PX" to "P6" in the minute string.  

P7) service mode, before the MWX is updated or lowered for maintenance.  
Changes "PX" to "P7" in the minute string. String can be sent from laptop.  

P8) experimental mode, to collect special data or for tuning and adjustment procedures.  
Changes "PX" to "P8" in the minute string. String can be sent from laptop.  

The "PX" in the minute string is used by the CSS webserver to superimpose a message onto the MWX chart if needed.  
That message notifies users about the MWX data update frequency or if it is in some service mode and/or down.
(extra sheet for superimposed strings: ask Ken?)  

    
There are several conditions with the powering of U [Ubiquiti] and Eth [Ethernet Shield] and their recoveries/power ups.  

1) under our control (power management/ power savings/ remote reset)  
The "turn on U, wait 75 seconds, then turn on Eth, wait 5 seconds" timing is used when we are in direct control of the U and Eth (i.e. not after reboots or resets). U and Eth are turned on to submit accumulated WX data, be it in (standard) 5 minute intervalls or up to hourly when low power conditions exist. It is also used first thing early mornings to send all WX data gathered during night.
Remote updates are possible in these situations.  

2) Pboot (hourly or 12h or 24h), or (WD) resets while U and Eth were powered down (night).  
After a reboot/reset U and Eth are powered up by default.  
Adriane waits 10 seconds, so wait time for U and Eth to come online can be reduced by those 10 seconds if transmission is needed afterwards.  
There is too little time for the U (80 seconds) to come online during Adrianes' 10 second loop, so no remote updates are possible when U and Eth were powered down (night).  

3) reset while U and Eth were on already (f.i. during data updates).  
If a reset happens while the U and Eth were on already, no wait time for sending data is needed.  
Remote updates are possible in these situations.  
Adriane waits 10 seconds to catch the TFTP after a reset/reboot, and Lance found a way to let the MarshPi TFTP loop for a while.  

4) Power down mode  
If at nights or other "off" times (while the U and Eth are powered off) a reset happens, both U and Eth will be turned on (by default) for 10 seconds, then the program recognizes they should be off and turns them off again.  
This happens every hour after a Pboot.  




TODO: elaborate  


| "P" mode | Power Level       | CSS update       | CSS overlay text  | Description                                                                                                                                                                 | Notes                                                    |
|----------|-------------------|------------------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------|
|          |                   |                  |                   |                                                                                                                                                                             |                                                          |
| 0        | no power          | once             | no power          | Hibernation if battery goes below 11.5V. No data is collected. RTC or Pboot restart M to reevaluate conditions.                                                             | Critical situation, Damages if not repaired within a day |
| 1        | lowest power      | each Pboot       | hourly updates    | Minimal data reading during a bad panel or dirt on the panel and such. Hibernation but wakes up to Anemometer reed interrupts, does it's work and goes back to hibernation. | Critical situation, must be immediately cared for.       |
| 2        | low power         | 30 minutes       | 30 minutes        | Like P1 + sends data more often maybe each 30 minutes or so                                                                                                                 | RTC timer set to wake up each 30 minutes.                |
| 3        | Power Saver       | 10 minutes       | 10 minutes        | Like P2 + camera 3&4 snapshots each 30 minutes and data transmissions ea 10 minutes                                                                                         |                                                          |
| 4        | medium power      | 5 minutes        | 5 minutes         | Like P3 + Data is sent each 5 minutes with life video streaming of cameras 4&5 and cameras 1&2 snapshot only.                                                               |                                                          |
| 5        | full power        | 5 minutes        | 5 minutes         | Daytime full power operation. All cameras stream. Speed display on                                                                                                          |                                                          |
| 6        | night time        | update @ sunrise | update @ sunrise  | Over night data is collected each minute and stored. With the first transmission at sunrise all accumulated data is sent.                                                   |                                                          |
| 7        | service mode      | service          | service until ??? | message sent out before the MWX is updated or lowered for maintenance                                                                                                       | String can be sent from laptop.                          |
| 8        | experimental mode | experimental     | experimental      | to collect special data or for tuning and adjustment procedures                                                                                                             | String can be sent from laptop.                          |
