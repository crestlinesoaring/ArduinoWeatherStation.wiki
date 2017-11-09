20. Oct 2017   
After the already implemented power savings (turning on Ubiquiti and Ethernet shield only when transmitting), a few other software and hardware solutions can be implemented to save even more power.  
These 24/7 savings are crutial to maintain a week of (lowest reporting mode) operation during solar panel failure or extremely bad/dark weather.  
Note: Percentages are in regards to their item's initial (100%) power.  
M=Mega2560, Eth=Ethernet shield, Pboot= Power reboot.  
_italic means already implemented_  

**A)** _Low-Power library. The "power down sleep mode (i.e. 8 second cycles)" saves over 80%._  
   
**B)** Using a $23 fan (now$8). The quality Papst fan runs much more efficient and saves 50%.  
  
**C)** Even more savings (ca.66%) by letting it run slower (needs external circuitry, but could be controlled by M (faster when high temp or high rH).  
  
**D)** _Keeping the USB bridge reset. (must make it easy to allow USB upload)_  
_Unfortunately, even when reset, the USB bridge consumes quite some mAs!_    
  
**Da)** _However, the USB bridge plus it's two LEDs can be easily unpowered by cutting just three tracks._  
_In order to reconnect them when needed, those three disconnected tracks are hooked up to a header._  
_Now a simple jumper can be inserted to power the USB bridge when needed (power via USB??)._  
_The two serial pins from M to the USB bridge (RX0:PE0,TX0:PE1) must always be made LOW._
not checked what happens if serial data is sent with unpowered USB bridge?  
_Savings: ca 15mA (100%)_  
  
**E)** _Set unused Analog pins as digital and LOW, and unused Digital pins as OUTPUT and LOW. There are plenty_  
  
**F)** _Disable M's unused peripherals (ADC, SPI, UARTS, (WD)Timers, i2c)_  
_Note: PRR only applies in active (non-sleep) and idle modes. In other modes, those modules are already turned off._   
  
**G)** _Killing M and Eth's many LEDs (practically)._  
_Knock off Eth Shield: cutting two traces (at via and RJ45 Jack)._  
_In order to repower LEDs when needed, a header pin can be inserted into the via._  
_A DuPont jumper wire connects them to 3.3V._   
_Mega: cut trace to Power LED._   
_Savings: ca 10mA, might not be worth it_  
  
**H)** Even kill the CC LEDs?  

**I)** _Disconnect M's on-board regulator, seems to save a few mA_  
  
**J)** Reduce clock speed to 8MHz (will timing change??)  
  
**K)** Reduce general supply voltage to 3.3V. Use an efficient, isolated 3,3V DC/DC converter to supply everything.  
  
**L)** extend hourly Pboots, or change circuit to prevent default "on" state of U and Eth during hourly Pboots, at least during night (via input from solar panel).  
    
[https://forum.arduino.cc/index.php?topic=442565.0 ](https://forum.arduino.cc/index.php?topic=442565.0 )   
[https://www.gammon.com.au/forum/?id=11497](https://www.gammon.com.au/forum/?id=11497)  
  
**As of 27. Oct A),C)-G) and I) were implemented in an experimental environment resulting in just 2mA in sleep mode.**  
  
Unpowering the USB bridge (5mA) and killing the Eth LEDs (10mA for just a few seconds) are mechanically challenging (cutting traces) and expose the cut traces and thus might not be recommended for production.  
Eth LEDs will be only powered for 5 seconds anyhow.  
The USB bridge can eventually be hibernated by changing its firmware, a much more functionable and elegant approach than HW scratching.   
https://github.com/NicoHood/HoodLoader2  

With all timers off, a power of a few uA can be achieved. The RTC's alarm output can wake the M.

## Some measures can also help boosting power:  
Consider solar panel adjustment twice or 4 times a year, especially in winter, to maximize solar exposure.  
Remove Plexiglass from solar panel. Exposes panel directly to low flying bushes etc.  
Raise panel so sun can hit it earlier and later. Panel might be seen and not hidden anymore.   
Reduce the shunt resistors of the INAs from 50 to 10 (or 5) milliohm. Lowers range.     


