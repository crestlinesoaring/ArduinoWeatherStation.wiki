27. Dec 2017   
Several methods are used to conserve power.   
The Ubiquiti link to the LZ and Ethernet shield are truned on only when needed for transmissions.   
The mega itself is modded to reduce general consumption.
During nights, the Mega is put into deep hybernation (this will change when interrupts work).
A few other software and hardware solutions were implemented to save even more power.  
These 24/7 savings are crutial to maintain a week of (lowest reporting mode) operation during solar panel failure or extremely bad/dark weather.  

Note: Percentages are in regards to the item's initial (100%) power.  
M=Mega2560, Eth=Ethernet shield, Pboot= Power reboot, CC= Charge Controller.  
_italic means already implemented_  

**A)** _Low-Power library. The "power down sleep mode (i.e. 8 second cycles)" saves over 80% of M's general usage._  
   
**B)** _Using a $23 fan. The quality Papst fan runs much more efficient and saves 50%._  
  
**C)** DC/DC reducer/controller for Fan speed control is not practical, the losses of regular DC/DC converters eat the savings. Driving the fan via PWM is still an option.   
_A simple 180Ohm resistor reduces current from 28mA (@13V) to 22mA (@8.5V). Faster speed not possible per se._  
_60% saved_  
_Even more savings (ca.66%) possible by turning fan off, but that needs external circuitry, M could also make it faster when needed (high temp or high rH)._  
Fan might need to turn faster to counter effects of humidity.   
  
**D)** _Keeping the USB bridge reset. (must make it easy to allow USB upload)_  
_Unfortunately, even when reset, the USB bridge consumes quite some mAs!_    
  
**Da)** _Unpower the USB bridge + 2 LEDs by cutting just three tracks._  
_Those 3 disconnected tracks can be hooked up to a header pin._  
_Inserting a simple jumper powers the USB bridge when needed (power via USB was not feasible)._  
_The TX0 serial pin from M to the USB bridge (TX0:PE1) **must always be made LOW** or set to input._   
_Savings: ca 15mA (100%)_  

**Db)** _A software Power_down of the 16U2 USB bridge was implemented Jan 2018 so that if no USB cable is attached or no data was transferred for 30 seconds, the 16U2 goes into deep sleep mode.   
The 2 LEDs which the 16U2 USB bridge drives are passivated by software also._  

  
**E)** _Set unused Analog pins as digital and LOW, and unused Digital pins as OUTPUT and LOW. There are plenty_  
  
**F)** _Disable M's unused peripherals (ADC, SPI, UARTS, (WD)Timers, i2c)_  
  
**G)** _Killing M and Eth's many LEDs (practically)._  
_Knock off Eth Shields: cutting two traces (at via and RJ45 Jack)._  
_In order to repower LEDs when needed, a header pin can be inserted into the via._  
_A DuPont jumper wire connects them to 3.3V._   
_Mega: cut trace to Power LED._   
_LED Savings: ca 2mA for M, 8mA for Eth, but might not be worth it for Eth, see below_  
  
**H)** Even kill the CC LEDs? Not worth it, low power LEDs consume just 1mA.   
   
**I)** _Disconnect M's on-board 5V DC/DC linear regulator, does save a few mA (7mA to 11mA)_  
Disconnect M's on-board 3,3V DC/DC linear regulator, does save a few mA (1mA to 2.5mA)   
  
**J)** Reduce clock speed to 8MHz (will timing change??)  
  
**K)** Reduce general supply voltage to 3.3V. Instead of 5V DC/DC use an efficient, isolated 3,3V DC/DC converter to power everything directly and most efficiently.  
  
**L)** extend hourly Pboots to longer cycles, or change circuit to prevent default "on" state of U and Eth during hourly Pboots, at least during night (via input from solar panel?). Made possible with capacitors as monoflops, tested, ok, not implemented yet.    

**M)** _Reduce the shunt resistors of the INAs from 50 to 8.333 milliohm. Range is now 4.8A._ Worked really well!    

**N)** Remove addressing pullup or pulldown resistors (f.i. INA219 A0) and consolidate i2c pullups. _Removed "power" LEDs from all boards (relay, RTC, BME(?) etc)._   
    
[https://forum.arduino.cc/index.php?topic=442565.0 ](https://forum.arduino.cc/index.php?topic=442565.0 )   
[https://www.gammon.com.au/forum/?id=11497](https://www.gammon.com.au/forum/?id=11497)  
  
**As of 27. Dec 2017 A)-G) and I)&M) were implemented with Brain2 resulting in just 30mA (+20mA fan) in sleep mode.**  
  
Unpowering the USB bridge (22mA) and killing the Eth LEDs (10mA for just a few seconds) are mechanically challenging (cutting traces) and expose the cut traces and thus might not be recommended for final production.  
Those Eth LEDs will be only powered for a few seconds anyhow, but would consume much if due to some error Eth would stay on.  
Since Jan 2018 the USB bridge is hibernated by using a changed firmware, a much more functionable and elegant approach than HW scratching.   
_Fully implemented, no HW scratching needed thanks to Nico's amazing hoodloader2!_
https://github.com/NicoHood/HoodLoader2  

With all timers off, a power draw of roughly 1 mA was achieved for the ATMega2560 and 16U2 USB bridge.  
The RTC's alarm output can wake the M (hooked up to Pin2 already).  

## Some measures can also help boosting power:  
Consider solar panel adjustment twice or 4 times a year, especially in winter, to maximize solar exposure.  
Remove Plexiglass from solar panel. Exposes panel directly to low flying bushes etc. No significant scratches or damages were observed in Dec 2017.   
Raise panel so sun can hit it earlier and later. Panel might be seen and not hidden anymore.   
Use 12V 9AH Battery. Same footprint but much more (must be good brand) expensive.  
Turn fan on only when high Humidity or high Temperature (must not rely on BME280).  
Use mirrors to deflect sunrise/set onto panel.  Might be seen and not hidden anymore.   
Use AP power down mode if feasible and available [not available unfortunately].  
Use lower power APs (LoRa?).  


