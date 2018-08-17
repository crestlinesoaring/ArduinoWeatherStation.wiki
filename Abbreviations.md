M = Arduino Mega2560   
Eth = Arduino Ethernet Shield   (least expensive version w/o onboard reset chip)
G = Glueboard, a custom made adapter board stacked between M and Eth. Holds Pboot circuitry and DC/DC converter etc   
U= Ubiquiti long range radio link for internet communications   
CC= Battery Charge Controller   
BB = Brain Box, the lower, accessible enclosure, containing the battery, electronics and some mechanical components.   
CB = Camera Box, the higher enclosure, containing electronics for the 3 cameras and external sensors and Ethernet switch for the cameras.   
AJX= Andy Jackson Airpark   
HG= Hang glider   
PG = Paraglider   
LZ = Landing Zone   
CS = Crestline   
CSS= Crestline Soaring (Club) Web Server   
MWX = Marshall Weather Station   
MarshPi = Raspberry Pi dedicated to the MWX, located at LZ   
Pboot = Power reboot, i.e. power down everything, wait a few seconds, re-power it   
WD = Watchdog Timer, causes (soft) reboots by timeouts, if program hangs or crashes.   
RTC= Real Time Clock, a small and accurate time keeping board.   
SQW = Square Wave, a programmable pin from the RTC   
BME = small sensor board, reads temperature, humidity. One is inside the sealed BB, the second is for external readings.   
C = Celsius (readout from BME)   
F = archaic temperature readout must be converted from BME's actual C   
INA = small sensor board, reads Voltage and Current (A). One is for the Solar Panel, the other at the battery.   
i2c = a communication bus, used to talk to sensor boards.
Rel1..Rel4 = one of four Relais of the Relais board    


